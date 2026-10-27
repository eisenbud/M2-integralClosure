# IntegralClosure2 — package review

**Snapshot:** Version 1.12, dated 5 Aug 2026; repository HEAD b0e59800e11b090c82a270d1e36715c51eb13654; IntegralClosure2.m2 unchanged during review · **Executed:** yes (Macaulay2 1.26.06. Ran all 48 registered tests: 40 passed and 8 failed (6, 16, 21, 39, 40, 43, 44, 47). Tests 6, 39, 44 report division by zero; 16 and 21 fail presentation assertions; 40, 43, 47 fail at an undefined see command. Ran additional minimal reproductions for F01-F08 and F10, plus boundary cases. Strategy omission in F06 is established by the complete active-code trace, with successful fresh-ring runs as a supplementary check.)  
**Passes completed:** Required R1, R2, R3, R4, R5; Important I1, I2, I3, I4, I5; Optional none  
**Skipped:** I6 (Optional for this package size (739 active implementation lines reported by the scanner); no independent-agent pass performed.); O1-O4 (No separate scalability, style, or independent algorithm audit; small explicit mathematical oracles used for the reported defects.)

**Findings:** 2 critical · 7 major · 2 moderate · 0 minor

## Summary

The package has useful explicit conductor and ideal-closure regression oracles, and its ordinary cusp and polynomial-ring paths work on several checked examples. Two reproduced failures return misleading mathematical results: partial normalization contaminates the completed-result cache, and icFracP can use a zero divisor as denominator on a documented reduced input. Tower normalization, option handling, random coefficient normalization, and the OverZZ hooks also break public contracts. Fix the silent-answer defects first, then restore the failing tests and strengthen the prime-characteristic assertions.

## Findings

### Critical

#### F01. A partial normalization is cached and subsequently returned as the full integral closure

**Severity:** 1 Critical · **Certainty:** definite · **Kind:** correctness  
**Where:** `IntegralClosure2.m2:260-263`, `IntegralClosure2.m2:391-401`

`IntegralClosure2.m2:260-263`

```m2
integralClosure Ring := Ring => opts -> (R) -> (
     -- R: Ring, a reduced affine ring. TODO: can we handle integral closures over ZZ as well?
     --   answer: if we choose J in the non-normal ideal some other way?
     if R.?icMap then return target R.icMap;
```

`IntegralClosure2.m2:396-401`

```m2
    if opts.Keep =!= {} then (
        -- Here we want to fix icMap, icFractions.
        -- XXX working on this.
        );
     R.icMap = F;
     target R.icMap
```

**Also at:** `IntegralClosure2.m2:392`; `IntegralClosure2.m2:741`; `IntegralClosure2.m2:744-751`; `IntegralClosure2.m2:1794-1815`

**What happens.** The loop stops when Limit is reached, but stores its current map in R.icMap without recording whether normalization finished. Every later integralClosure(R) returns that cached target before examining options. icMap and conductor(R) also use the same partial extension.

**Why it matters.** An unrestricted normalization can silently return a nonnormal ring, depending on an earlier limited call. The conductor can likewise refer to the partial extension rather than the normalization.

**Confirm / fix.** Executed: for QQ[x,y]/(y^2-x^5), Limit=>1 returns a nonnormal ring; the subsequent unlimited call returns precisely that object and isNormal remains false. A fresh unlimited computation is normal. Distinguish partial and completed caches, and resume or recompute before satisfying an unrestricted request.

```m2
needsPackage "IntegralClosure2"
R = QQ[x,y]/(y^2-x^5);
B = integralClosure(R, Limit => 1);
assert not isNormal B;
C = integralClosure R;
print (B === C, isNormal C) -- observed (true, false)
```

#### F02. icFracP selects a zero divisor as its denominator on supported reduced rings

**Severity:** 1 Critical · **Certainty:** definite · **Kind:** correctness  
**Where:** `IntegralClosure2.m2:790-797`, `IntegralClosure2.m2:817-819`

`IntegralClosure2.m2:790-797`

```m2
	       n := 1;
	       det1 := ideal(0_R);
	       while det1 == ideal(0_R) do (
		    det1 = minors(c, J, Limit => n);
		    n = n+1
		    );
	       D = det1_0;
	       D = (mingens(ideal(D)))_(0,0);
```

`IntegralClosure2.m2:817-819`

```m2
     U = mingens U;
     if numColumns U == 0 then {1_R}
     else apply(numColumns U, i-> U_(0,i)/D)
```

**Also at:** `IntegralClosure2.m2:2471-2495`

**What happens.** The automatic denominator search tests that a Jacobian minor is nonzero, but never tests that it is a nonzerodivisor. On ZZ/3[x,y]/(x*y), the chosen minor is y and its annihilator is (x). The ensuing computation returns {1}.

**Why it matters.** This input is reduced, equidimensional, and separably generated, as required by the icFracP documentation. Its normalization is the product of the two polynomial rings on the components, strictly larger than R. Returning {1} incorrectly says that R already generates its normalization as an R-module.

**Confirm / fix.** Executed with Verbosity=>1: the chosen conductor element is y and the answer is {1}; isNormal R is false. Select and verify a nonzerodivisor in the conductor, potentially a combination of minors. Also verify that conversion to fractions preserves elements of total quotient rings with several components, since the final division needs that support.

```m2
needsPackage "IntegralClosure2"
R = ZZ/3[x,y]/(x*y);
print isNormal R -- false
print icFracP(R, Verbosity => 1) -- conductor element y; {1}
print (ideal(0_R):y) -- ideal x
```

### Major

#### F03. Tower-ring normalization reads an icFractions cache entry that is no longer produced

**Severity:** 2 Major · **Certainty:** definite · **Kind:** api-contract  
**Where:** `IntegralClosure2.m2:250-257`

```m2
    newdegs := drop(degrees ambient fC, - #gensA);
    aC := A (monoid[newvars, Degrees => newdegs, Join => false]);
    L := trim sub(ideal fC, aC);
    C := aC/L;
    B.icFractions = fB.icFractions;
    fCtoC := map(C, fC, gens(C, CoefficientRing => coefficientRing fC));
    B.icMap = fCtoC * fB.icMap * fromB;
    C
```

**Also at:** `IntegralClosure2.m2:274-275`; `IntegralClosure2.m2:759-765`; `IntegralClosure2.m2:1667-1730`

**What happens.** After normalizing the flattened ring fB, the two-ring overload copies fB.icFractions. The current ring normalization stores icDenominator and icMap, while icFractions computes fractions on demand and does not install this entry. The one-ring overload delegates tower rings to this failing path.

**Why it matters.** A basic cusp presented over QQ[u] cannot be normalized, and the documented coefficient-ring presentation workflow fails before installing its map.

**Confirm / fix.** Executed: A=QQ[u]; T=A[v]/(v^2-u^3); integralClosure T fails at line 254 with key not found: icFractions. Remove the obsolete cache assumption and transport the denominator and map through flattening correctly; test both overloads and icFractions on the returned presentation.

```m2
needsPackage "IntegralClosure2"
A = QQ[u];
T = A[v]/(v^2-u^3);
integralClosure T
```

#### F04. Loading the OverZZ hooks breaks radical on the zero and unit ideals

**Severity:** 2 Major · **Certainty:** definite · **Kind:** state-side-effects  
**Where:** `IntegralClosure2.m2:128-134`, `IntegralClosure2.m2:89-94`

`IntegralClosure2.m2:128-134`

```m2
addHook((minimalPrimes, Ideal), decomposeOverZZ, Strategy => OverZZ);

radicalOverZZ = (opts, I) -> (
    ret := decomposeOverZZ(opts, I);
    if ret === null then return null; -- this should happen quickly.
    intersect ret)
addHook((radical, Ideal), radicalOverZZ, Strategy => OverZZ);
```

`IntegralClosure2.m2:89-94`

```m2
    Ilift := ideal for f in IQQ_* list (
        g := (terms f)/leadCoefficient//gcd;
        liftBack(1/g * f)
        );
    badprimes := badPrimes Ilift;
    saturate(Ilift, product badprimes)
```

**Also at:** `IntegralClosure2.m2:102-126`

**What happens.** The package installs its OverZZ implementations as hooks on the shared minimalPrimes and radical functions. For the unit ideal, decomposeOverZZ returns an empty list and radicalOverZZ calls intersect without an ambient ring or any arguments. For the zero ideal, contractOverZZ tries to divide a zero generator by its zero content.

**Why it matters.** The change affects ordinary radical calls elsewhere in the session, without explicitly selecting OverZZ. Elementary valid inputs raise exceptions after the package is loaded.

**Confirm / fix.** Executed: radical ideal 1_S over S=ZZ[x] returns ideal 1 before loading IntegralClosure2; on a fresh ideal after loading, it fails at line 133. radical ideal 0_S fails with division by zero at line 91. Preserve the ambient ring in empty cases and handle zero generators before content division. Test the hooks through radical and minimalPrimes, not only direct helpers.

```m2
needsPackage "MinimalPrimes"
S = ZZ[x];
print radical ideal 1_S -- ideal 1
needsPackage "IntegralClosure2"
S = ZZ[x];
radical ideal 1_S -- error: intersect ()
-- In a separate run after loading:
-- radical ideal 0_S -- error: division by zero
```

#### F05. Keep is ignored even when the caller explicitly requests an empty list

**Severity:** 2 Major · **Certainty:** definite · **Kind:** api-contract  
**Where:** `IntegralClosure2.m2:284-288`, `IntegralClosure2.m2:484-487`

`IntegralClosure2.m2:284-288`

```m2
     allgens := generators(T, CoefficientRing => kk);
     --keepvars := opts.Keep; -- TODO MES: bug? these will not be in the correct ring, bring them over?
     keepvars := null;
       -- TODO MES: check that opts.Keep contains a list of variables in the ring R?
     if keepvars === null then keepvars = allgens;
```

`IntegralClosure2.m2:484-487`

```m2
     if verbosity >= 2 then << "      minpres:   " << flush;
     R1tempAmbient := ambient R1temp;
     keepindices := apply(keepvars, x -> index substitute(x, R1tempAmbient));
     t1 = timing(R1 := minimalPresentation(R1temp, Exclude => keepindices));
```

**Also at:** `IntegralClosure2.m2:396-399`; `IntegralClosure2.m2:1738-1765`; `IntegralClosure2.m2:3261-3270`

**What happens.** The code discards opts.Keep, initializes keepvars to null, and immediately replaces it with all original generators. minimalPresentation therefore excludes every original variable regardless of the requested subset. The later opts.Keep branch has no implementation.

**Why it matters.** The documented presentation control does not work. In particular, Keep=>{} on the cusp retains three generators instead of presenting its normalization as a polynomial ring in one generator.

**Confirm / fix.** Executed on QQ[x,y]/(y^2-x^3): the result still has w_(0,0),x,y. Registered tests 16 and 21 fail their presentation assertions. Honor the requested list after translating it through flattening, and update icMap/icFractions consistently when eliminating original variables.

```m2
needsPackage "IntegralClosure2"
R = QQ[x,y]/(y^2-x^3);
B = integralClosure(R, Keep => {});
print numgens B -- 3, expected 1
```

#### F06. Four advertised normalization strategies are accepted but have no effect

**Severity:** 2 Major · **Certainty:** definite · **Kind:** api-contract  
**Where:** `IntegralClosure2.m2:266-270`, `IntegralClosure2.m2:435-440`, `IntegralClosure2.m2:454`

`IntegralClosure2.m2:266-270`

```m2
     strategies := if instance(opts.Strategy, Symbol) then {opts.Strategy} else opts.Strategy;
     strategyList := {AllCodimensions, RadicalCodim1, Radical, 
             StartWithOneMinor, SimplifyFractions, Vasconcelos};
     if not isSubset(strategies, strategyList) then
       error("expected Strategy option to be either an element of, or a list containing some of, "|toString strategyList);
```

`IntegralClosure2.m2:435-440`

```m2
integralClosure1 = (R0, J, denom, nsteps, varname, keepvars, strategies, verbosity) -> (
     codim1only := not member(AllCodimensions, strategies);

     if ring J =!= R0 then error "expected ideal in given ring";
     --J = trim J; -- this seems bad sometimes...
     radJ := radical J;
```

`IntegralClosure2.m2:454`

```m2
     t1 := timing((He,fe) := endomorphisms(radJ,f));
```

**Also at:** `IntegralClosure2.m2:586-589`; `IntegralClosure2.m2:1858-1882`

**What happens.** Radical, RadicalCodim1, Vasconcelos, and SimplifyFractions pass validation, but the normalization step always computes radical J and endomorphisms(radJ,f). None of these four strategy flags changes the active normalization code. The separate idealizer method does handle Vasconcelos, but integralClosure1 does not call it.

**Why it matters.** Users cannot select the documented alternate radical or endomorphism algorithms, or request fraction simplification. Algorithm selection and performance expectations are silently violated.

**Confirm / fix.** Verified by tracing all active uses of these symbols. Fresh cusp computations with each of the four strategies execute successfully but follow the same implementation. Restore the strategy branches, or reject/remove unsupported flags and their documentation. Tests should verify dispatch to distinct implementations, rather than only comparing answers.

```m2
needsPackage "IntegralClosure2"
for st in {{},{Radical},{RadicalCodim1},{Vasconcelos},{SimplifyFractions}} do (
 R := QQ[x,y]/(y^2-x^5);
 B := integralClosure(R, Strategy => st);
 print(st,numgens B,isNormal B);
);
```

#### F07. A zero random coefficient causes division by zero before the canonical-ideal fallback

**Severity:** 2 Major · **Certainty:** definite · **Kind:** robustness-validation  
**Where:** `IntegralClosure2.m2:1025-1033`, `IntegralClosure2.m2:1183-1187`

`IntegralClosure2.m2:1025-1028`

```m2
	  coeffs := random(source G1, R^{-last flatten degrees G1});
	  lastcoef := lift(last last entries coeffs,ultimate(coefficientRing, R));
          --<<lastcoef<<endl;
          coeffs = (1/lastcoef)*coeffs;
```

`IntegralClosure2.m2:1183-1187`

```m2
     P := ideal S;
     J := parametersInIdeal P;
     if J === null then return canonicalIdeal1 R;
     Jp := J:P;
     trim (f^-1) promote(Jp,S)
```

**Also at:** `IntegralClosure2.m2:1211-1218`; `IntegralClosure2.m2:342-354`; `IntegralClosure2.m2:2844-2856`

**What happens.** parametersInIdeal normalizes a random coefficient vector by its last coefficient without first checking that it is nonzero. Consequently it can raise an exception instead of returning null, so canonicalIdeal never reaches its fallback and makeS2 cannot return control to the normalization fallback.

**Why it matters.** Valid domains over small finite fields can fail depending on the random seed. This affects canonicalIdeal, makeS2, and normalizations that require S2-ification.

**Confirm / fix.** Executed with seed 0 on the rational quartic over ZZ/2: makeS2 fails with division by zero at line 1028. The full test run also reports division by zero in tests 6, 39, and 44. Check the coefficient before inversion; choose a nonzero last coefficient, retry with a bound, or return null so the existing fallback can run.

```m2
needsPackage "IntegralClosure2"
S = ZZ/2[a,b,c,d];
I = monomialCurveIdeal(S,{1,3,4});
setRandomSeed 0
makeS2(S/I)
```

#### F08. testHunekeQuestion returns a String or null instead of its documented Boolean

**Severity:** 2 Major · **Certainty:** definite · **Kind:** api-contract  
**Where:** `IntegralClosure2.m2:942-948`, `IntegralClosure2.m2:949-953`

`IntegralClosure2.m2:942-948`

```m2
testHunekeQuestion RingElement := Boolean => f -> (
    R := ring f;
    mm := ideal vars R;
    j := ideal jacobian f;
    if f % (j+mm*f) == 0 then (
	<< "power series is crypto-quasi-homogeneous"<<flush<<endl;
	return "yes");
```

`IntegralClosure2.m2:949-953`

```m2
    <<"power series is not crypto-quasi-homogeneous"<<flush<<endl;
    j' := ideal apply(numgens R, i -> R_i*j_i);
    J' := integralClosure j';
    if f % (mm*f+ mm*integralClosure j) == 0 then return "yes";
    )
```

**Also at:** `IntegralClosure2.m2:2413-2425`

**What happens.** The early success branch returns "yes", the later success branch also returns "yes", and the remaining branch falls through to null. The installed return annotation and documentation both say Boolean, but the annotation does not enforce that contract at runtime.

**Why it matters.** Callers cannot use the result as a Boolean predicate, and the non-success branch has no explicit false value.

**Confirm / fix.** Executed on x^2+y^3 over QQ[x,y]: class of the result is String and instance(result,Boolean) is false. Return true/false consistently, or explicitly redesign and document a richer status result.

```m2
needsPackage "IntegralClosure2"
S = QQ[x,y];
h = testHunekeQuestion(x^2+y^3);
print(class h, instance(h,Boolean)) -- (String, false)
```

#### F09. The prime-characteristic regression examples do not assert their conductor or normalization answers

**Severity:** 2 Major · **Certainty:** definite · **Kind:** tests  
**Where:** `IntegralClosure2.m2:3523-3528`, `IntegralClosure2.m2:3560-3564`

`IntegralClosure2.m2:3523-3528`

```m2
  R = make2'1 2
  R' = integralClosure R
  icFractions R
  use R
  conductor R == ideal(x,y)
  icFracP R
```

`IntegralClosure2.m2:3560-3564`

```m2
  R' === R
  icFractions R
  use R
  conductor R == ideal(u,v)
  icFracP R -- one new fraction.
```

**Also at:** `IntegralClosure2.m2:3530-3535`; `IntegralClosure2.m2:3566-3585`; `IntegralClosure2.m2:3592-3634`

**What happens.** Important conductor expectations are bare equality expressions, while icFracP results are computed and discarded. Several entire registered blocks contain no assertions. A false equality or an incorrect fraction list does not make those tests fail.

**Why it matters.** The tests can pass despite wrong mathematical answers on the main positive-characteristic API. They do not detect the zero-divisor denominator failure in F02, and the apparent comparisons between normalization methods are not enforced.

**Confirm / fix.** The full check run completed these blocks without validating the displayed equalities. Wrap conductor comparisons in assert and compare the generated fractional modules against independently known answers. Include a reduced reducible example and verify nonzerodivisors before constructing fractions.

### Moderate

#### F10. Normalization prints denominator diagnostics with Verbosity set to zero

**Severity:** 3 Moderate · **Certainty:** definite · **Kind:** state-side-effects  
**Where:** `IntegralClosure2.m2:443-450`

```m2
     f := if denom === null then findSmallGen radJ else denom; -- we assume that f is a non-zero divisor!!

     << "denominator used for Hom is: " << toString f << endl;
     -- Compute Hom_R0(radJ,radJ), using f as the common denominator.

     
     
     if verbosity >= 3 then <<"      small gen of radJ: " << f << endl << endl;
```

**Also at:** `IntegralClosure2.m2:1825-1828`

**What happens.** The denominator message is unconditional, preceding the later verbosity-guarded diagnostics.

**Why it matters.** Default library calls emit unsolicited output on each applicable normalization iteration, contrary to the documented promise that Verbosity=>0 keeps quiet.

**Confirm / fix.** Observed in every cusp reproduction, with no Verbosity option supplied. Put this message behind the appropriate verbosity threshold.

```m2
needsPackage "IntegralClosure2"
R = QQ[x,y]/(y^2-x^3);
integralClosure(R, Verbosity => 0)
```

#### F11. Two TEST blocks after end are never registered

**Severity:** 3 Moderate · **Certainty:** definite · **Kind:** tests  
**Where:** `IntegralClosure2.m2:4111`, `IntegralClosure2.m2:4171-4178`, `IntegralClosure2.m2:4182-4189`

`IntegralClosure2.m2:4111`

```m2
end-------------------------------------------------------------------------
```

`IntegralClosure2.m2:4171-4178`

```m2
TEST ///
  -- MES TODO: put assertions in here
  S = QQ[y,x,MonomialOrder=>Lex]
  F = poly"y5-y2+x3+x4"
  factor discriminant(F,y)
  R=S/F
  R' = integralClosure R
  icFractions R
```

`IntegralClosure2.m2:4182-4189`

```m2
TEST ///
  -- of idealizer
  -- MES TODO: add assertions
  S = QQ[y,x,MonomialOrder=>Lex]
  F = poly"y4-y2+x3+x4"
  factor discriminant(F,y)
  R=S/F
  L = trim radical ideal(x_R)
```

**Also at:** `IntegralClosure2.m2:4190-4200`

**What happens.** Macaulay2 stops loading the file at end on line 4111, leaving the TEST blocks at lines 4171 and 4182 outside the installed package. Both also lack assertions.

**Why it matters.** The additional curve and idealizer examples provide no regression coverage, despite being written as TEST blocks.

**Confirm / fix.** The scanner and the registered test run confirm that only tests before end are included. Move intended regression cases above end, update the obsolete two-result idealizer call, and add mathematical assertions.

## Boundary sweep

Central functions traced through degenerate inputs. `ok` means traced and handled.

| Function | Case | Outcome | Note |
|---|---|---|---|
| `integralClosure(Ring)` | Polynomial ring in one variable; no variables; zero-dimensional field quotient | ok | Executed QQ[x], QQ[], QQ[x]/(x^2+1); each returns the same normal ring. |
| `integralClosure(Ring)` | Own normalized output fed back in | ok | Executed cusp normalization followed by normalization of its output; identity result. |
| `integralClosure(Ring)` | Finite Limit followed by unrestricted call | see F01 |  |
| `integralClosure(Ring)` | Keep => {}; restricted strategy selections | see F05 | Strategy omissions are also F06. |
| `integralClosure(Ring,Ring)` | Tower cusp over QQ[u] | see F03 |  |
| `integralClosure(Ring)` | Nonreduced or reducible input | n/a | The ring-normalization docs require a domain and instruct callers to decompose first; icFracP has a broader domain. |
| `integralClosure(Ideal)` | Unit ideal; zeroth power of a nonzero ideal | ok | Executed over QQ[x]; both return the unit ideal. |
| `integralClosure(Ideal)` | Zero ideal | n/a | The documented auxiliary/first generator must be a nonzerodivisor; zero ideal does not meet that stated precondition. |
| `integralClosure(Ideal)` | Nontrivial ideal in a nonnormal cusp | ok | Registered tests 32 and 33 passed the expected ideal(y,x^2) check. |
| `icMap / icFractions` | Polynomial and zero-dimensional normal rings | ok | Executed; fractions list is empty. RingMap production is exercised through normalization and conductor. |
| `icMap / icFractions` | After partial normalization | see F01 |  |
| `icFractions` | Arbitrary finite maps with reordered or eliminated original variables | unclear | Implementation assumes specific block order and trailing source variables. No complete arbitrary-map contract is documented; not executed exhaustively. |
| `icFractions` | User-supplied denominator outside radical of conductor | n/a | Violates the implementation precondition; termination was not tested for invalid denominator data. |
| `conductor` | Identity normalization of a polynomial ring | ok | Executed; returns unit ideal in the source ring. |
| `conductor` | After partial normalization | see F01 | Traced: conductor Ring delegates through cached icMap. |
| `makeS2` | Polynomial ring in one variable | ok | Executed; returns an identity-target map. |
| `makeS2` | Small-characteristic domain and seed 0 | see F07 |  |
| `isNormal` | Zero-dimensional separable field quotient; polynomial ring | ok | Executed via boundary checks and normalization checks; normal cases accepted. |
| `isNormal` | Reduced reducible crossing | ok | Executed ZZ/3[x,y]/(x*y); returns false. |
| `isNormal` | Non-equidimensional input | n/a | Explicitly excluded by its documentation. |
| `icFracP` | Characteristic-2 cusp with supplied conductor element | ok | Executed; returns {y/x,1}, the expected module generators. |
| `icFracP` | Reduced equidimensional reducible ring | see F02 |  |
| `icFracP` | GF(4) cusp and translated cusp | ok | Executed with denominator x; both return {y/x,1}. This does not certify general extension-field behavior. |
| `icFracP` | Imperfect coefficient field | unclear | Frobenius handling was not independently established over the full documented coefficient-field domain. |
| `ringFromFractions / idealizer` | Empty row of numerators; unit ideal | ok | Executed. Empty-numerator construction gives a well-defined map with zero kernel and one-variable target; unit idealizer returns identity target. |
| `radical / OverZZ hooks` | Zero and unit ideals | see F04 |  |
| `radical / OverZZ hooks` | Ideal (2x) in ZZ[x] | ok | Executed; returns (2x). |

## Strengths worth preserving

- **Explicit conductor and ideal-closure oracles** — Expected ideals are asserted, providing stronger checks than generator counts alone. (`IntegralClosure2.m2:3244-3251`, `IntegralClosure2.m2:3439-3450`, `IntegralClosure2.m2:3458-3463`)
- **Grading and map invariants are covered** — Tests exercise multigraded rings, well-defined maps, and normality of output. (`IntegralClosure2.m2:3009-3021`, `IntegralClosure2.m2:3030-3039`)
- **Ideal overloads forward their options and validate the auxiliary element** — The public wrappers consistently forward their option table, and the implementation checks membership and nonzerodivisor status before computing the Rees algebra. (`IntegralClosure2.m2:912-927`)
- **Harbourne examples check powers against explicit ideals** — The auxiliary TEST provides fixed expected ideals through the fifth power. (`IntegralClosure2/HarbourneExamples.m2:575-579`)

## Coverage and limitations

- Read all active implementation in IntegralClosure2.m2, the documentation of the public methods/options, all registered tests in that file, and the loaded HarbourneExamples.m2 test. Reviewed the two TEST blocks after end for registration. Other post-end scratch code and nine unloaded auxiliary .m2 files were not audited as package behavior.
- Inspected PushForward return semantics, MinimalPrimes hook dispatch, and the sibling IntegralClosure isNormal implementation at the relevant dependency seams. Dependencies were not audited in full. The isNormal override matches the sibling implementation; no separate regression is claimed for that override.
- No documentation installation or rendering was run. The mathematical algorithms were not formally proved; passing tests and boundary cases establish only the stated observations. Arbitrary ring-map layouts, imperfect coefficient fields, and quotient-ring support for the new ZZ helpers remain incompletely verified.
- No package source or existing test file was edited. Only this review and its machine-readable source were added.

## Suggested next steps

1. Separate partial normalization state from completed normalization caches and add the y^2-x^5 limited-then-unlimited regression.
2. Require a nonzerodivisor for icFracP and verify total-quotient-ring output on reducible examples.
3. Repair the tower overload and the zero/unit OverZZ cases; test behavior before and after loading the package.
4. Honor Keep and advertised Strategy options, and make random parameter normalization safe before invoking fallbacks.
5. Return Boolean values from testHunekeQuestion; gate diagnostic output; remove undefined see calls from registered tests, restore the stranded tests, and assert prime-characteristic expected answers.
