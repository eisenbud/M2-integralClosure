# IntegralClosure2 — documentation follow-up — package review

**Snapshot:** Version 1.12; IntegralClosure2.m2 at repository HEAD b0e59800e11b090c82a270d1e36715c51eb13654; reviewed after the general package audit · **Executed:** yes (Built HTML documentation and reran all 20 documentation example groups in a temporary InstallPrefix using M2 1.26.06 and IgnoreExampleErrors=>true to collect failures: 19 groups completed, integralClosure(Ring,Ring) failed. Inspected generated HTML text for canonicalIdeal, idealizer, and icFractions. Ran focused examples for the ringFromFractions module hypothesis, Huneke predicate, imperfect-field isNormal, idealizer Usage, makeS2 null, icFracP Boolean Verbosity, expression-valued fractions, the S2 definition, and the ideal-overload Limit effect. Package source was not changed.)  
**Passes completed:** Required R1, R2, R3, R4, R5; Important I1, I2, I3, I5; Optional O3  
**Skipped:** I4 (No new external-tool audit; scope narrowed to documentation.); I6 (No independent-agent review in this documentation follow-up.)

**Findings:** 0 critical · 10 major · 4 moderate · 0 minor

## Summary

The documentation needs mathematical and API-contract corrections before copyediting. The strongest new findings are an insufficient module-spanning hypothesis for ringFromFractions, the wrong quasi-homogeneity predicate, an imprecise S2 characterization, and missing coefficient-field restrictions on isNormal. Return types, optional arguments, missing public pages, and cache/partial-result behavior also need reconciliation. Most executable example groups run, but that does not test Usage lines or the mathematical claims in prose.

## Findings

### Major

#### D01. State module-spanning hypotheses for ringFromFractions, not just algebra generation

**Severity:** 2 Major · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:2339-2347`, `IntegralClosure2.m2:2354-2357`, `IntegralClosure2.m2:679-683`

`IntegralClosure2.m2:2339-2346`

```m2
    H:Matrix
      a one row matrix over a ring $R$
    f:RingElement
    Variable => Symbol
      name of symbol used for new variables
    Index => ZZ
      the starting index for new variables
    Verbosity => ZZ
```

`IntegralClosure2.m2:2354-2357`

```m2
     Serious restriction: It is assumed that this ring R[1/f H] is an endomorphism ring
     of an ideal in $R$.  This means that the Groebner basis, in a product order,
     will have lead terms all quadratic monomials in the new variables,
     together with other elements which are degree 0 or 1 in the new variables.
```

`IntegralClosure2.m2:679-683`

```m2
    tails := (symmetricPower(2,H) // f) // Hf;
    --3/4/26: if Hom(I,I) = R[a/f,1] then a^2/f^2 = c(a/f)+d, so a^2 = caf+df^2;
    --so (symmetricPower(2,H) // f)  = ca+df, and ca+df //Hf = (c,d).
    tails = RtoB tails;
    quads := matrix(B, entries (symmetricPower(2,varsB) - XX * tails));
```

**Also at:** `IntegralClosure2.m2:638-650`

**What happens.** The page says that R[H/f] must be an endomorphism ring. That is insufficient for the implementation: the R-module spanned by 1 and the supplied fractions must already be closed under multiplication. The quadratic-relation calculation silently assumes this stronger condition. The page also omits that f must be a nonzerodivisor and that the presentation must be flattened.

**Why it matters.** For R=QQ[x,y]/(y^3-x^4), the fraction y/x generates its normalization QQ[t] as an algebra, and that normalization is the endomorphism ring of the conductor (x^2,xy,y^2). But ringFromFractions(matrix{{y}},x) returns relations including w^2=0; evaluation at the claimed fractions is not well-defined.

**Confirm / fix.** Write explicitly: R is a flattened affine ring over a field; f is a nonzerodivisor in R; H has one row over R; and R+sum_i R(H_i/f) is the intended finite extension ring. Equivalently, require H_i H_j to lie in f*(f,H_1,...,H_n). Give an example contrasting algebra generators with module generators. Execution confirmed failure with H={y},f=x and success with H={xy,y^2},f=x^2. Add validation as an implementation follow-up rather than treating documentation alone as sufficient protection.

```m2
needsPackage "IntegralClosure2"
R = QQ[x,y]/(y^3-x^4);
K = frac R;
images = {promote(R_1,K)/promote(R_0,K),promote(R_0,K),promote(R_1,K)};
F = ringFromFractions(matrix{{R_1}},R_0);
print isWellDefined map(K,target F,images) -- false
```

#### D02. Correct the Huneke page’s quasi-homogeneity membership test

**Severity:** 2 Major · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:2430-2436`, `IntegralClosure2.m2:942-948`

`IntegralClosure2.m2:2430-2436`

```m2
     Theorem (Saito): If R is a formal power series ring over a field of char 0, 
     and f \in R is a power series with an isolated singularity,
     then f\in j(f), the Jacobian ideal iff f becomes
     quasi-homogeneous after a change of variables. 
     
     This can be tested over an affine ring by testing f % (j(f)+ideal vars S).
     If the result is 0 we call f crypto-quasi-homogeneous.
```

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

**Also at:** `IntegralClosure2.m2:2422-2425`; `IntegralClosure2.m2:2455-2460`

**What happens.** The prose proposes testing f modulo j(f)+m, where m is the ideal of variables (and uses an undefined name S). For every f with zero constant term, membership in m makes this test automatically succeed. The implementation instead tests f modulo j(f)+m*f.

**Why it matters.** Following the documented mathematical recipe declares the page’s explicitly non-quasi-homogeneous plane-curve example to be quasi-homogeneous.

**Confirm / fix.** Replace the recipe with explicit definitions R=ring f, m=ideal vars R, J=ideal jacobian f, followed by f % (J+m*f)==0. Explain the localization/completion at the origin and the characteristic-zero/isolated-singularity hypotheses. Also resolve the existing String/null versus Boolean return-contract defect from the first review. Execution on the page’s polynomial gave true for the printed recipe and false for the implemented one.

```m2
needsPackage "IntegralClosure2"
R = QQ[x,y];
f = y^4-2*x^3*y^2-4*x^5*y+x^6-x^7;
J = ideal jacobian f; m = ideal vars R;
print(f % (J+m)==0, f % (J+m*f)==0) -- (true,false)
```

#### D03. Replace the stated S2 characterization with the local depth condition

**Severity:** 2 Major · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:2385-2390`

```m2
   Text
     A ring $S$ satisfies Serre's S2 condition if every codimension 1 ideal
     contains a nonzerodivisor and every principal ideal generated by a nonzerodivisor
     is equidimensional of codimension one.  If $R$ is an affine reduced ring, 
     then there is a unique smallest extension $R\subset S\subset {\rm frac}(R)$ satisfying S2, 
     and $S$ is finite as an $R$-module.
```

**What happens.** The page uses equidimensionality of principal quotients where the depth criterion needs exclusion of embedded associated primes. Equidimensionality of minimal components alone does not exclude those primes.

**Why it matters.** Readers can apply the stated test to a reduced equidimensional ring that fails S2. For two affine planes meeting at the origin, the ring has dimension 2 and depth 1; a regular hyperplane section has two equal-dimensional minimal components plus an embedded origin.

**Confirm / fix.** Use the unambiguous definition depth R_p >= min(2,dim R_p) for every prime p. If retaining the principal-ideal characterization under appropriate hypotheses, say unmixed and explain the distinction from equidimensional. Executed the two-plane example: dimension 2, depth 1; a+c is a nonzerodivisor, and its quotient has two height-one minimal primes plus an embedded maximal prime.

```m2
needsPackage "IntegralClosure2"
S = QQ[a,b,c,d];
R = S/intersect(ideal(a,b),ideal(c,d));
f = R_0+R_2;
print(dim R,dim S-pdim(S^1/ideal R));
print(ideal(0_R):f==0);
print associatedPrimes ideal f;
print minimalPrimes ideal f
```

#### D04. Qualify isNormal’s Jacobian criterion by its coefficient-field hypotheses

**Severity:** 2 Major · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:1567-1578`, `IntegralClosure2.m2:725-728`

`IntegralClosure2.m2:1567-1574`

```m2
  Inputs
    R:Ring
      a reduced equidimensional ring
  Outputs
    :Boolean
      whether {\tt R} is normal, that is, whether it satisfies
      Serre's conditions S2 and R1
  Description
```

`IntegralClosure2.m2:725-728`

```m2
	  Jac := minors(n,jacobian R);
	  d := dim Jac;
	  if d < 0 then d = -infinity;
	  dim R - d >=2)
```

**What happens.** The Inputs section allows a reduced equidimensional ring without a base-field restriction, while the code uses the Jacobian criterion to test R1. Over an imperfect field, regularity/normality and smoothness can differ.

**Why it matters.** The normal field F_2(t)[x]/(x^2-t) satisfies the written reduced/equidimensional contract, yet isNormal returns false.

**Confirm / fix.** State a supported sufficient domain, such as affine reduced equidimensional algebras over a perfect field, unless the implementation is extended. Explain that the current Jacobian test does not cover arbitrary imperfect coefficient fields. Add the inseparable field as a documented limitation and regression for any future generalization.

```m2
needsPackage "IntegralClosure2"
k = frac(ZZ/2[t]);
R = k[x]/(x^2-t);
print isNormal R -- false, although R is a field
```

#### D05. Reconcile the contradictory normalization domain and characteristic caveats

**Severity:** 2 Major · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:1540-1545`, `IntegralClosure2.m2:1653-1659`, `IntegralClosure2.m2:1671-1678`

`IntegralClosure2.m2:1540-1545`

```m2
      If the characteristic is positive, yet small compared to the degree, but the
      fraction ring is still separable over a subring, then use
      @TO icFracP@, which is an implementation of an algorithm due to
      Leonard-Pellikaan, and modified by Singh-Swanson (see arXiv:0901.0871).
      However, the interface to this routine is likely to change in future
      releases to more closely match the functions above.
```

`IntegralClosure2.m2:1653-1659`

```m2
    This function requires that the degree of the field extension 
    (over a pure transcendental subfield) be greater 
    than the characteristic of the base field.  If not, use @TO icFracP@.
    This function requires that the ring be finitely generated over a ring.  If not (e.g. 
    if it is f.g. over the integers), then the result is integral, but not necessarily 
    the entire integral closure. Finally, if the ring is not a domain, then
    the answers will often be incorrect, or an obscure error will occur.
```

`IntegralClosure2.m2:1671-1678`

```m2
    compute the integral closure (normalization) of an affine reduced ring over a base ring
  Usage
    R' = integralClosure(R, A)
  Inputs
    R:Ring
      a quotient of a polynomial ring ultimately over a field
    A:Ring
      a base ring of $R$ (one of its coefficient rings)
```

**Also at:** `IntegralClosure2.m2:1634-1641`; `IntegralClosure2.m2:2471-2495`

**What happens.** The overview recommends icFracP when characteristic is small compared with degree, but the ring page says integralClosure requires degree greater than characteristic, pointing toward the same regime. The next sentence says finitely generated over a ring, then excludes integers, themselves a ring. The two-ring headline promises a reduced ring while its linked caveat requires a domain.

**Why it matters.** These contradictory statements prevent a user from selecting a supported algorithm and input domain. Existing implementation failures on reduced reducible icFracP inputs further require a clear current-support statement.

**Confirm / fix.** Replace the paragraphs with one consistent domain table covering integralClosure(R), integralClosure(R,A), isNormal, and icFracP: domain versus reduced/equidimensional input; coefficient field; separability; and whether ZZ is supported. Correct ring to field where intended. Re-derive any degree/characteristic threshold for the current algorithm rather than mechanically reversing the inequality. Mark current limitations honestly while retaining implementation fixes as required work.

#### D06. Correct idealizer’s Usage and distinguish its strategy-dependent target

**Severity:** 2 Major · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:2117-2128`, `IntegralClosure2.m2:2131-2138`, `IntegralClosure2.m2:586-595`

`IntegralClosure2.m2:2117-2124`

```m2
    compute Hom(I,I) as a quotient ring
  Usage
    (F,G) = idealizer(I,f)
  Inputs
    I:Ideal
      whose endomorphism ring we'll compute
    f:RingElement
      a nonzerodivisor in $I$
```

`IntegralClosure2.m2:2131-2138`

```m2
  Outputs
    F:RingMap
      The inclusion map from $R$ into $S = Hom_R(I,I)$
  Description
   Text
     The idealizer of $I$, computed as target F, 
     is the largest subring of the fraction field of ring I in which $I$ is
     still an ideal.  Note that this is NOT the common use of the term
```

`IntegralClosure2.m2:586-593`

```m2
     (H, f) := if member(Vasconcelos, opts.Strategy) then (
                    vasconcelos (J,g))
                 else 
                    endomorphisms (J,g);
     
     if opts.Verbosity >= 5 then << "endomorphism fractions:" << netList prepend(f,flatten entries H) << endl;
     if H == 0 then 
         id_R -- in this case R is isomorphic to Hom(J,J)
```

**Also at:** `IntegralClosure2.m2:574-580`

**What happens.** Usage assigns (F,G), but the method returns a single RingMap F. Variable and Index are listed as positional inputs instead of options. The output description always says Hom(I,I), although Strategy=>{Vasconcelos} computes the other endomorphism ring described in the code.

**Why it matters.** The copied Usage fails, and the strategy’s mathematical output is misidentified.

**Confirm / fix.** Change Usage to F=idealizer(I,f), followed by S=target F; write Variable=>... and Index=>... in Inputs. Explain the default End_R(I), the Vasconcelos target, and how to obtain fractions via a supported icFractions(F,Denominator=>...) call. Executed the two-result assignment and confirmed that it fails.

```m2
needsPackage "IntegralClosure2"
R = QQ[x,y]/(y^3-x^7); I = ideal(x^2,y^2);
(F,G) = idealizer(I,x^2)
```

#### D07. Document makeS2’s null result and probabilistic failure handling

**Severity:** 2 Major · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:2381-2383`, `IntegralClosure2.m2:2405-2408`, `IntegralClosure2.m2:1211-1218`

`IntegralClosure2.m2:2381-2383`

```m2
  Outputs
    F:RingMap
      $R \rightarrow S$, where $S$ is the so-called S2-ification of $R$
```

`IntegralClosure2.m2:2405-2408`

```m2
  Caveat
     Assumes that first element of canonicalIdeal R is a nonzerodivisor; else returns error.
     The return value of this function has changed in M2 version 1.26.05
     from a sequence of two ring maps, to a single ring map.
```

`IntegralClosure2.m2:1211-1218`

```m2
     w := canonicalIdeal R;
     if w === null then return null; -- 3/20/26: when does this happen?
     if ideal(0_R):w_0 == 0 then (
         result := idealizer(w,w_0,Variable=>makeVariable opts);
         return result;
         )
     else (
	  return null;
```

**What happens.** The page declares a RingMap and says a zerodivisor first generator causes an error. The implementation can return null both when finding a canonical ideal fails and when its chosen first generator is a zerodivisor.

**Why it matters.** A caller who follows the example and immediately evaluates target F can fail on valid reduced equidimensional input. Random division-by-zero failures from the first review are a separate implementation defect.

**Confirm / fix.** Declare RingMap or null, explain what null means, and show checking F===null before accessing target F. Document the probabilistic canonical-ideal step, supported hypotheses, and fallback choices. Executed QQ[a,b,c]/(ab,ac,bc) with seed 0 and obtained null.

```m2
needsPackage "IntegralClosure2"
R = QQ[a,b,c]/(a*b,a*c,b*c);
setRandomSeed 0
print(makeS2 R === null) -- true
```

#### D08. Replace the invalid Boolean Verbosity recipe and make D,N correspondence explicit

**Severity:** 2 Major · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:2614-2624`, `IntegralClosure2.m2:2583-2585`

`IntegralClosure2.m2:2614-2621`

```m2
     seeking.  The other two input elements,
     a non-zerodivisor conductor element ", TT "D",
     " and the number of steps ", TT "N", 
     " are the pieces of information obtained from ",
     TT "icFracP(R, Verbosity => true)",
     ".  (See the Singh--Swanson paper, An algorithm for computing
     the integral closure, Remark 1.4.)",
     EXAMPLE {
```

`IntegralClosure2.m2:2583-2585`

```m2
     Headline => "Prints out the conductor element and
           the number of intermediate modules it computed.",
     Usage => "icFracP(R, Verbosity => ZZ)",
```

**Also at:** `IntegralClosure2.m2:2604-2611`; `IntegralClosure2.m2:803-815`

**What happens.** The icPIdeal prose instructs users to call icFracP(R,Verbosity=>true), although Verbosity is numeric and the implementation compares it with 0. The Usage also uses the type name ZZ as though it were an actual option value. Its example then hardcodes D and N without explaining their correspondence to the preceding run.

**Why it matters.** The prose recipe fails when copied. Using a step count from a different denominator does not express the icPIdeal contract described by the page.

**Confirm / fix.** Use Verbosity=>1 throughout. Define D explicitly, call icFracP(R,ConductorElement=>D,Verbosity=>1), and explain how the displayed count supplies a sufficient N for that same D; avoid claiming it is a minimal count until the counter convention is settled. Add types RingElement, RingElement, ZZ and Ideal to icPIdeal’s Inputs/Outputs. Executed the Boolean form over ZZ/3[x]; it raises an error.

```m2
needsPackage "IntegralClosure2"
R = ZZ/3[x];
icFracP(R,Verbosity=>true)
```

#### D09. Make option documentation match current implementation and cache behavior

**Severity:** 2 Major · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:1754-1765`, `IntegralClosure2.m2:1858-1865`, `IntegralClosure2.m2:1806-1815`

`IntegralClosure2.m2:1754-1761`

```m2
     Consider the cuspidal cubic, and three different possibilities for {\tt Keep}.
   Example
     R = QQ[x,y]/ideal(x^3-y^2);
     R' = integralClosure(R, Variable => symbol t)
     trim ideal R'
   Example
     R = QQ[x,y]/ideal(x^3-y^2);
     R' = integralClosure(R, Variable => symbol t, Keep => {x})
```

`IntegralClosure2.m2:1858-1865`

```m2
     {\tt RadicalCodim1} chooses an alternate, often much faster, sometimes much slower,
     algorithm for computing the radical of ideals.  This will often produce a different
     presentation for the integral closure. {\tt Radical} chooses yet another such algorithm.
     
     {\tt AllCodimensions} tells the algorithm to bypass the computation of the
     S2-ification, but in each iteration of the algorithm, use the radical of
     the extended Jacobian ideal from the previous step, instead of using only the
     codimension 1 components of that.  This is useful when for some reason the
```

`IntegralClosure2.m2:1806-1813`

```m2
     The integral closure algorithm proceeds by finding a suitable ideal $J$,
     and then computing $Hom_R(J,J)$, and repeating these steps.  This
     optional argument limits the number of such steps to perform.
     
     The result is an integral extension, but is not necessarily integrally closed.
   Example
     R = QQ[x,y,z]/ideal(x^6-z^6-y^2*z^4-z^3);
     R' = integralClosure(R, Variable => symbol t, Limit => 2)
```

**Also at:** `IntegralClosure2.m2:263`; `IntegralClosure2.m2:284-288`; `IntegralClosure2.m2:1875-1882`; `IntegralClosure2.m2:2534-2538`

**What happens.** Keep and several Strategy choices are described as working but are currently ignored, as verified in the first review. Limit’s page explains partial answers but omits that the current cache makes later unlimited calls reuse them. It also does not explain that subsequent calls with changed options may return a cached result immediately.

**Why it matters.** Users can believe they selected an algorithm, simplified a presentation, or completed a partial normalization when none of those actions occurred.

**Confirm / fix.** Repair the implementation, then document the actual option/default table and cache semantics. Until repaired, label the affected options/paths as known limitations. Add a limited-then-unlimited example with an asserted normality check and examples asserting presentation changes under Keep. Explain the opposite approximation directions: limited integralClosure builds an integral subring, whereas limited icFracP supplies an outer module approximation subject to its denominator hypothesis.

#### D10. Do not describe Limit as unused for ideal normalization

**Severity:** 2 Major · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:2065-2076`, `IntegralClosure2.m2:2100-2103`, `IntegralClosure2.m2:889-895`

`IntegralClosure2.m2:2065-2072`

```m2
    d:ZZ
      optional, default value 1
    Keep => List
      unused
    Limit => ZZ
      unused
    Variable => Symbol
      symbol used for new variables
```

`IntegralClosure2.m2:2100-2103`

```m2
    It is usually much faster to use {\tt integralClosure(J,d)}
    rather than {\tt integralClosure(J^d)}.
    Also, the element {\tt f} (or the first generator of {\tt J}, if {\tt f} is not given)
    must be a nonzero divisor in the ring. This is not checked.
```

`IntegralClosure2.m2:889-895`

```m2
    Reesi := (flattenRing reesAlgebra(I,a,Variable => z))_0;
    Rbar := integralClosure(Reesi, opts, Variable => w);
    psi := map(Rbar,S,DegreeMap =>d->prepend(0,d));
    zIdeal := ideal(map(Rbar,Reesi))((vars Reesi)_{0..numgens I -1});
    zIdealD := module zIdeal^D;
    LD := prepend(D,toList(degreeLength S:null));
    degD := image basisOfDegreeD(LD,Rbar); --all gens of first-degree D.
```

**Also at:** `IntegralClosure2.m2:912-927`

**What happens.** The ideal-overload page labels Limit unused, but the option table is forwarded to normalization of the Rees algebra. It also says the nonzerodivisor condition is not checked, although the implementation checks it. The allowed range of d is not stated. Executed J=(x^4,y^4) in QQ[x,y]: Limit=>1 gives (x^4,y^4,x^3*y^3), whereas the unlimited call gives (x,y)^4.

**Why it matters.** A user can pass a supposedly irrelevant finite limit and actually truncate the computation that is supposed to determine the integral closure of J^d.

**Confirm / fix.** Settle the intended contract first: reject/ignore finite Limit for exact ideal closure, or describe a rigorously defined partial-result mode. Then document it accurately. State d>=0 if that is the supported domain, explain the zeroth-power case, and correct the statement about nonzerodivisor validation. The concrete discrepancy above confirms that this is an observable mathematical-output difference, not just a forwarding concern.

```m2
needsPackage "IntegralClosure2"
S = QQ[x,y]; J = ideal(x^4,y^4);
A = integralClosure(J,Limit=>1);
B = integralClosure J;
print(A,B,A==B) -- different ideals; false
```

### Moderate

#### D11. Rewrite icFractions around its current options, expression output, and additional generators

**Severity:** 3 Moderate · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:2248-2259`, `IntegralClosure2.m2:2266-2269`, `IntegralClosure2.m2:755-758`, `IntegralClosure2.m2:1385-1393`

`IntegralClosure2.m2:2248-2255`

```m2
     If the integral closure of {\tt R} has not yet been computed, 
     that computation is performed first.  No extra computation
     is then involved to find the fractions.
   Example
     R = QQ[x,y,z]/ideal(x^6-z^6-y^2*z^4);
     icFractions R
     R' = integralClosure R
     gens R'
```

`IntegralClosure2.m2:2266-2269`

```m2
     (b)
     If you want to control the computation of the integral closure via optional
     arguments, then make sure you call @TO (integralClosure,Ring)@ first, since
     {\tt icFractions} does not have optional arguments.
```

`IntegralClosure2.m2:755-758`

```m2
icFractions = method(Options => {
        Denominator => null, -- if not null, should be a ring element in the radical of the conductor
        Module => false} -- if true, all module generators, otherwise all ring generators.
    )
```

`IntegralClosure2.m2:1385-1392`

```m2
    gensOverR := if opts#Module then
                     drop(flatten entries ((pushFwd F)_1), 1) -- remove unit element
                 else
                     select(gens R', x -> not inSubring x);
    ourfracs := for g in gensOverR list ( -- if g is already in the subring, this fails!
       if inSubring g then continue;
       j := 0;
       while (g = den'*g; j = j+1; not inSubring g) do ();
```

**Also at:** `IntegralClosure2.m2:1360-1379`

**What happens.** The page says there are no options, despite Denominator and Module; the RingMap overload and option pages are missing. It describes a list of fractions without explaining that the current elements are held expression trees (Divide in the cusp test), and it claims no extra computation is needed although fractions are recovered on demand. The list omits existing ring generators; Module=>true also removes 1.

**Why it matters.** Users cannot discover denominator selection or correctly interpret the returned expressions as ring elements or a complete module-generating set. The rendered Optional inputs section actually contradicts the no-options sentence.

**Confirm / fix.** Add pages for (icFractions,RingMap), [icFractions,Denominator], and [icFractions,Module]. Explain denominator location, nonzerodivisor and radical-of-conductor requirements, and possible powers. Say that default output consists of additional algebra generators and show L/value; Module=>true supplies additional module generators to accompany 1. Show an empty list for a normal ring. Do not promise arbitrary finite RingMaps while the implementation assumes a particular presentation/block layout. Replace the unconditional correspondence to all target generators with the precise filtered-generator convention.

```m2
needsPackage "IntegralClosure2"
R = QQ[x,y]/(y^2-x^3);
L = icFractions R;
print(L/class); -- {Divide}
print(L/value);
print icFractions(R,Module=>true)
```

#### D12. Document the active exports and remove public names with no implementation

**Severity:** 3 Moderate · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:31-38`, `IntegralClosure2.m2:42-49`

`IntegralClosure2.m2:31-38`

```m2
     "badPrimes",
     "contractOverZZ",
     "radicalOverZZ",
     "decomposeOverZZ",
     "OverZZ",
    -- methods
     "integralClosure",
     "icDenominator",
```

`IntegralClosure2.m2:42-49`

```m2
     "makeS2",
     "canonicalIdeal",
     "idealizer", 
     "ringFromFractions",
     "findConductorInSubring",
     "fractionsSpecificDenominator",
     "showFraction",
     "showFractions",
```

**Also at:** `IntegralClosure2.m2:1176-1187`; `IntegralClosure2.m2:1223-1279`; `IntegralClosure2.m2:1281-1286`

**What happens.** The scanner reports twelve exported names without explicit documentation keys. Rendered pages such as canonicalIdeal are only missing-documentation stubs. findConductorInSubring, fractionsSpecificDenominator, and showFraction are exported symbols with no active callable definition; their old implementations are commented out.

**Why it matters.** The index advertises APIs that cannot be used, and users must read implementation comments to understand canonicalIdeal and the new ZZ helpers.

**Confirm / fix.** Prioritize canonicalIdeal, showFractions, badPrimes, contractOverZZ, the OverZZ hook behavior, and icDenominator’s status as a cache key rather than a function. Document domains, return values/null, and small examples. Decide whether decomposeOverZZ/radicalOverZZ are public callbacks or internal hooks. Unexport the three inactive function names unless implementations are restored. Add Denominator documentation through the actual methods that accept it.

#### D13. Use the ring map in the conductor definition and remove obsolete implementation prose

**Severity:** 3 Moderate · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:2286-2298`, `IntegralClosure2.m2:2300-2303`, `IntegralClosure2.m2:2314-2319`

`IntegralClosure2.m2:2286-2293`

```m2
    F:RingMap
      $R \rightarrow S$, a finite map with $R$ an affine reduced ring
    R:Ring
      an affine domain.  In this case, $F : R \rightarrow S$ is the 
      inclusion map of $R$ into the integral closure $S$
  Outputs
    :Ideal
      of $R$ consisting of all $d \in R$ such that $dS \subset F(R)$
```

`IntegralClosure2.m2:2300-2303`

```m2
     about this is that the conductor is the set of universal denominators
     of {\tt S} over {\tt R}, or as the largest ideal of {\tt R}
     which is also an ideal in {\tt S}. An important case is the
     conductor of the map from a ring to its integral closure.
```

`IntegralClosure2.m2:2314-2319`

```m2
   Text
     If the map is not {\tt icFractions(R)}, then @TO pushForward@ is called to compute
     the conductor.
  Caveat
    Currently this function only works if {\tt F} comes from a
    integral closure computation, or is homogeneous
```

**Also at:** `IntegralClosure2.m2:734-741`

**What happens.** For a general map F:R->S, the definition writes dS rather than F(d)S. The common-ideal interpretation silently identifies R with a subring, which requires injectivity. The page also calls icFractions(R) a map and says pushForward is conditionally called, while the implementation calls pushFwd for every RingMap.

**Why it matters.** The general-map definition is ambiguous, and the explanation does not match the current computation.

**Confirm / fix.** Define C={d in R | F(d)S is contained in im F}=ann_R(coker F), with F viewed as an R-module map. Restrict the common-ideal interpretation to injective maps. Replace the obsolete paragraph with a short description of pushFwd or omit the implementation detail. State any remaining supported-map restriction precisely.

#### D14. Treat the documentation build as a checked artifact and fix package-owned broken links

**Severity:** 3 Moderate · **Certainty:** definite · **Kind:** documentation  
**Where:** `IntegralClosure2.m2:1704-1712`, `IntegralClosure2.m2:2232-2241`, `IntegralClosure2.m2:2554-2558`

`IntegralClosure2.m2:1704-1711`

```m2
     A = QQ[x,y]/(x^3-y^2)
     R = reesAlgebra(ideal(x*y,y^2), Variable => z)
     coefficientRing R
     describe R
   Example
     R' = integralClosure(R, R)
     describe R'
     icMap R
```

`IntegralClosure2.m2:2232-2239`

```m2
  Key
    icFractions
    (icFractions, Ring)
  Headline
    fractions integral over an affine domain
  Usage
    icFractions R
  Inputs
```

`IntegralClosure2.m2:2554-2558`

```m2
     "With this extra bit of information, the user can now compute
     integral closures of principal ideals in ", TT "R", " via ",
     TO icPIdeal, ".",
     SeeAlso => {"icPIdeal", "integralClosure", (isNormal, Ring)},
     Caveat => "The interface to this algorithm will likely change eventually"
```

**Also at:** `IntegralClosure2.m2:1-24`

**What happens.** An actual installPackage documentation build evaluated twenty example groups; nineteen completed and the tower-ring group failed at the first normalization call with the missing icFractions cache error. The build also reported the missing icFractions Denominator option page, ambiguous isNormal/OverZZ references, and missing citation metadata. Several other warnings concern cross-package auto-generated option links, so they should not all be attributed to this file.

**Why it matters.** The generated reference contains a truncated example and missing/ambiguous navigation even though most executable examples run.

**Confirm / fix.** Fix the tower implementation and rerun documentation with IgnoreExampleErrors=>false as the acceptance check. Add the package-owned missing nodes and qualify ambiguous links. Supply citation metadata. Keep inherited cross-package warnings separate. Add semantic assertions where examples currently just print results, especially Keep, strategy behavior, and fraction interpretation.

## Boundary sweep

Central functions traced through degenerate inputs. `ok` means traced and handled.

| Function | Case | Outcome | Note |
|---|---|---|---|
| `ringFromFractions` | Algebra generators that do not span the extension as a module | see D01 |  |
| `testHunekeQuestion` | The non-quasi-homogeneous polynomial on its own page | see D02 |  |
| `makeS2` | Reduced equidimensional union of axes; null return | see D07 |  |
| `isNormal` | Zero-dimensional inseparable extension of an imperfect field | see D04 |  |
| `idealizer` | Copy the documented two-output Usage | see D06 |  |
| `icFracP` | Copy the Boolean Verbosity recipe | see D08 |  |
| `icFractions` | Normal polynomial ring | ok | Returns {}; document the additional-generator convention. |
| `icFractions` | Cusp, Module=>true, and expression conversion | see D11 |  |
| `integralClosure` | Tower-ring documentation example | see D14 |  |

## Strengths worth preserving

- **Most example groups execute** — Nineteen of twenty completed in a fresh documentation build. (`IntegralClosure2.m2:1497-1551`)
- **Examples expose several useful workflows** — The overview covers normalization, fractions, ideals, and powers; preserve this breadth while starting with a smaller example. (`IntegralClosure2.m2:1511-1538`)
- **The icFracP page explains its descending approximation** — Keep the algorithmic explanation and make the direction contrast with integralClosure explicit. (`IntegralClosure2.m2:2496-2506`, `IntegralClosure2.m2:2534-2543`)

## Style-guide notes

- Start the overview with QQ[x,y]/(y^2-x^3), explain its normalization QQ[t] with x=t^2,y=t^3, and connect icMap, icFractions, and conductor on that one example. Keep larger examples later.
- Replace the headline-only integralClosure page with a short dispatch guide for Ring, (Ring,Ring), Ideal, and ideal powers; retain automatically generated overload links.
- Use a compact table of option types, defaults, applicable overloads, and effects. Variable accepts String or Symbol; Strategy accepts Symbol or List in integralClosure; Limit defaults to infinity. Put numeric values such as 1 in executable Usage, not the type ZZ.
- Fix StartWithOneminor to StartWithOneMinor (1609,1686), Vasconocelos to Vasconcelos (1880), genericaly to generically (2378), If not give to If not given (2064), and the malformed sentence at 2455. Use consistent S2-ification spelling.
- Convert raw mathematical prose on the Huneke page to proper math markup, define j(f) and m once, and add primary bibliography links for the cited algorithms/theorems after checking the citations. No external theorem-reference verification was performed in this pass.
- Give the short option-symbol pages a meaningful cross-link to the relevant option page and a minimal example where useful; avoid duplicating large computations merely to populate every page.

## Coverage and limitations

- This is a documentation-focused continuation, not a second complete implementation audit. The full implementation, tests, and prior confirmed defects were used as context; no full test-suite rerun was needed because source did not change.
- Read the documentation nodes and their relevant implementation paths; checked the generated text of selected pages. No pixel-level browser or PDF layout audit was performed.
- The mathematical counterexamples are explicit and locally checked. No new general degree/characteristic theorem is asserted; the contradictory normalization threshold needs an algorithm-specific justification. Bibliographic correctness and publication dates were not checked online.
- The documentation build intentionally continued after example errors to reveal the remaining pages. Exit status zero therefore does not mean all examples passed.
- No package code or documentation source was edited. The original general review remains separate; this report adds documentation-specific evidence and proposed changes.

## Suggested next steps

1. Correct the mathematical hypotheses/recipes in D01-D05, using the concrete counterexamples as regression cases.
2. Fix directly copyable Usage and return-contract errors in D06-D08, then reconcile partial results and options in D09-D11 with implementation fixes.
3. Complete the active public reference and remove inactive names, then repair conductor prose and package-owned navigation.
4. Rebuild docs with example errors fatal, inspect output and links, and finish the introductory example and copyediting improvements.
