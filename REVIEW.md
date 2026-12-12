# Review of The Millennium Prize Problems

Scope: all seven chapters, all five appendices, the master file, and the existing 191-page PDF. Review performed against standard mathematical references and the Clay Mathematics Institute problem descriptions. No source files were modified.

## Overall verdict

The book is structurally substantial and compiles successfully, but it is not yet reliable as an undergraduate mathematics textbook. The main risk is not LaTeX syntax; it is that several central statements, proof sketches, and advanced exercises are mathematically false, materially incomplete, or presented with stronger claims than the cited results justify. The chapters also contain a large number of uncited modern claims and some source-level defects that should be corrected before distribution.

## Critical mathematical issues

1. **Invalid proof that S^2 is simply connected** — `chapters/ch01_poincare.tex:80-99`.
   The assertion that a continuous image of a one-dimensional interval cannot cover a two-dimensional manifold is false: Peano curves are continuous surjections from an interval onto a square, and analogous surjections exist onto S^2. Therefore the choice of a point outside an arbitrary loop is not justified by the argument given. Replace this example with a standard proof using van Kampen, a CW decomposition, or a correctly stated general-position argument for maps of S^1 into a 2-manifold.

2. **Wrong pressure Poisson equation sign** — `chapters/ch04_navierstokes.tex:187-192`.
   From `v_t+(v·∇)v=-∇p+νΔv+f` and `div v=0`, the displayed equation should be `-Δp = div((v·∇)v) - div f` when `f` is a force-per-unit-mass term. The manuscript displays a plus sign. Fix this together with the inconsistent body-force normalization at `:151-180`: `f` is first defined as a force density, but the equation after division by ρ uses it as an acceleration.

3. **Incorrect Galerkin proof attribution** — `chapters/ch04_navierstokes.tex:470-475`.
   The finite-dimensional Galerkin system is solved by the Picard–Lindelöf theorem (or finite-dimensional ODE existence theory), not the Cauchy–Kowalevski theorem. This is a concrete mathematical error in the stated construction of Leray solutions.

4. **False circuit-complexity exercise** — `appendices/appendix_problems.tex:159-160`.
   PARITY does not require exponential-size general Boolean circuits; it has polynomial-size, indeed linear-size, circuits. The exponential lower bound is for restricted classes such as AC^0. Rewrite the problem to specify AC^0, and correct the associated barrier discussion.

5. **False classification claim for 3-manifolds** — `appendices/appendix_problems.tex:136-138`.
   “Any 3-manifold with fundamental group Z is homeomorphic to S^2×S^1” is false without substantial hypotheses. Connected sums with a simply connected nontrivial homology 3-sphere already give counterexamples; noncompact examples add further problems. State appropriate hypotheses or remove the exercise.

6. **Weak BSD does not imply finiteness of Sha** — `chapters/ch07_birch.tex:23-25, 603`.
   The manuscript says that weak BSD implies finiteness of the Tate–Shafarevich group. The rank statement (weak BSD) does not by itself establish finiteness of Sha. The full leading-term BSD formula is normally formulated with finiteness of Sha as part of the conjectural package. Rewrite the logical implications carefully.

7. **Same j-invariant incorrectly identified with an isogeny class** — `chapters/ch07_birch.tex:50-57`.
   Over an algebraically closed field, the j-invariant classifies elliptic curves up to isomorphism. Over a general field, equal j-invariant gives twists, not automatically the same isogeny class. Replace the final sentence with the correct statement about twists and field-of-definition issues.

8. **Mass-gap motivation conflates pure Yang–Mills with QCD** — `chapters/ch05_yangmills.tex:18-24`.
   The Millennium problem concerns pure, non-abelian Yang–Mills theory. The pion is a QCD hadron and a pseudo-Goldstone boson arising in a theory with quarks; it is not the lightest excitation of pure Yang–Mills and does not directly establish the pure-Yang–Mills mass gap. Use glueballs for the pure theory and explicitly distinguish QCD phenomenology from the Clay problem.

## Major accuracy and scope issues by chapter

### Chapter 1 — Poincare

- `:32-36`: the definition permits boundary points, but the later “closed manifold” discussion should explicitly distinguish compact-without-boundary from compact manifolds with boundary.
- `:80-99`: invalid S^2 proof described above.
- `:189-191`: the Hurewicz theorem is oversimplified. State the first nonzero homotopy degree and the required connectivity hypotheses precisely; as written it is not a standalone theorem statement suitable for students.
- `:341-343`: the discussion of the Whitney trick, Freedman, and dimensions 3/4 is too compressed and risks conflating the smooth/topological Poincare problems. Add a clear distinction between the 3-dimensional theorem and the topological/smooth 4-dimensional questions.
- `:549`: “classifies all 3-manifolds” should be qualified as geometrization after prime decomposition and JSJ decomposition, not read as a single elementary classification theorem.
- Completeness: the chapter gives a good high-level narrative but does not provide enough precise topology or geometric-analysis detail to support its claim that it develops the background needed to understand Perelman’s proof. It should label most of the Ricci-flow discussion explicitly as a survey, not a derivation.

### Chapter 2 — Riemann hypothesis

- `:91`: the expansion for `Li(x)` is an asymptotic expansion, not a convergent series. Add the qualification.
- `:105`: the sentence has a duplicated/broken clause: “This was the first indication ... `\cite{edwards}`. between the zeros ...”. Repair the prose.
- `:105` and throughout: use `\operatorname{Re}(s)` consistently rather than the visually awkward `\mathbb{R}e(s)`.
- `:9`: “best possible error term” is too strong without specifying the precise explicit-formula equivalence and limitations. RH implies the standard `O(sqrt(x) log x)`-type bound, but does not settle every notion of “best possible” prime-distribution error.
- `:18`: the citation attached to Perelman’s declined prize points to Perelman’s papers, not the Clay prize decision. Add a Clay citation or remove the citation from that clause.
- `:884-897`: the discussion of the Weil conjectures uses inadequate/unclear attribution (“Harder and Katz”) for the stated result. Distinguish the curve case, subsequent developments, and Deligne’s proof with authoritative citations.
- `:956-977`: the explanation of the de Bruijn–Newman upper bound is incorrect: `\Lambda \le 1/2` does not follow merely from the existence of a Hardy zero. Cite the actual de Bruijn/Newman argument and separate it from Rodgers–Tao’s lower-bound result.
- `appendices/appendix_problems.tex:38-40`: the zero-free line and zero-count exercises are research-level results, not ordinary review exercises. Label them as advanced and provide references/hints appropriate to their depth.
- Completeness: the chapter has broad coverage but several deep claims (zero-density estimates, random-matrix statistics, explicit formulas, computational verification) need primary or survey citations and sharper hypotheses.

### Chapter 3 — P vs NP

- `:25`: duplicated prose: “In 2000, around the same time. In 2000...”.
- `:90-96`: the extended Church–Turing thesis is presented too categorically. Quantum computation challenges the strong classical simulation claim, but factoring being in quantum polynomial time and lacking a known classical polynomial algorithm does not prove a violation. Distinguish the original and extended theses and state the quantum-computation caveat accurately.
- `:23`: P != NP would rule out polynomial-time algorithms for NP-complete problems, not prove that every such problem requires exponential time. Quasipolynomial and intermediate-time possibilities should be acknowledged; claims about “no amount of computing power” and applications such as protein prediction and cryptographic breaking are overbroad.
- `:733-750`: natural proofs are barriers for certain circuit lower-bound arguments under cryptographic assumptions, not a blanket statement about all proofs of P != NP. Narrow the wording and define the circuit model.
- `:914-924`: the zero-knowledge and PCP summaries omit important model, completeness/soundness, and proof-length qualifications. They are acceptable as signposts only if explicitly labelled as informal summaries.
- `:869-883`: conditional derandomization results do not establish or “largely confirm” `BPP=P`; the equality remains open unconditionally.
- `:753-775`: expressions such as `P^A[A]` and `NP^A[A]` are undefined as written. Define algebraic oracle extensions or present the Aaronson–Wigderson barrier only as an informal summary.
- `appendices/appendix_problems.tex:53-55`: factoring is not known to be outside P; it is in NP ∩ coNP (under the usual decision formulation) and is not known NP-complete unless a major collapse occurs. Rewrite “believed to be outside P” as a conjectural statement and distinguish factoring from decision versions.

### Chapter 4 — Navier–Stokes

- `:151-180`: force density versus force-per-unit-mass normalization is inconsistent; this also causes the pressure-equation sign error above.
- `:446`: the weak formulation includes a pressure term while restricting to divergence-free test functions, so that term vanishes. Either use general test functions and state the pressure space correctly or omit pressure from the divergence-free weak formulation.
- `:467`: the Leray theorem needs the precise domain, initial-data class, pressure interpretation, and Leray–Hopf regularity conventions. The current statement is a useful outline but too loose for a theorem box.
- `:587-600`: the stated Kato–Fujita theorem is false as written because it claims unique local mild well-posedness in `H^s(R^3)` for every `s >= 0`, including `s=0`. State the correct regularity or critical-space hypotheses and reconcile the 1964/1969 date discrepancy.
- `:602-615`: the blow-up criterion is overstated for arbitrary `s >= 0`; formulate it in the strong-solution class used to define the maximal time.
- `:473`: Cauchy–Kowalevski should be Picard–Lindelöf.
- `:487-510`: the “Millennium Prize” formulations should be tied directly to the Clay statement and should specify the exact admissible data/decay and uniqueness formulation. The manuscript’s all-derivatives/all-polynomial-decay condition is stronger and not presented as an intentional choice.
- `:767-780`: the Biot–Savart singularity discussion incorrectly describes the 3D kernel/pointwise behavior as `|v| ~ |ω|/r`; the kernel is of order `1/|x-y|^2` and cancellation/singular-integral estimates are essential.
- `:818`: the energy/enstrophy claims for 2D should state domain and regularity assumptions; a global `L^\infty` vorticity bound does not follow from the displayed enstrophy inequality alone without additional estimates.
- `:927-936`: Buckmaster–Vicol’s nonuniqueness results require careful distinction among weak-solution classes and energy admissibility. Do not imply that all Leray–Hopf solutions are known to be nonunique.
- Completeness: this is a strong survey chapter, but its theorem statements need a substantial functional-analytic cleanup before being used pedagogically.

### Chapter 5 — Yang–Mills

- `:18-24`: pure Yang–Mills versus QCD/pion conflation described above.
- `:35-38`: Maxwell equations omit conventions (metric/signature and coupling normalization); acceptable for intuition, but the chapter later treats formulas as exact. State conventions.
- `:82-90, 175-192`: covariant-derivative and curvature sign conventions are not declared consistently. The component formula depends on whether generators are Hermitian or skew-Hermitian; make one convention explicit and use it throughout.
- `:262-274`: the Yang–Mills action normalization is inconsistent with `Tr(T^aT^b)=1/2 delta^{ab}`. Choose either `-1/2 Tr(F_{mu nu}F^{mu nu})` or `-1/4 F^a_{mu nu}F^{a mu nu}` and derive the component form consistently.
- `:500-519`: non-abelian renormalization should be described using BRST/Slavnov–Taylor identities rather than ordinary Ward identities. Gauge-fixing and ghost sectors do not simply “introduce no new divergences”; they participate in the counterterm and renormalization structure.
- `:639-658`: the glueball discussion should separate lattice predictions from a rigorous spectral construction and should avoid treating the predicted spectrum as an established theorem.
- `:706-729`: the Osterwalder–Schrader axioms are misstated: Euclidean Schwinger functions do not vanish for spacelike-separated groups, reflection positivity needs the correct reflected test-function formulation, and invariance is duplicated. Rewrite this section from a standard constructive-QFT source.
- `:829-849`: the strong-coupling lattice formula and the conclusion `Delta=a sqrt(sigma)` are dimensionally/conceptually wrong and do not establish a continuum mass gap. The continuum limit is the unresolved issue.
- `:863-880, 1018-1021`: the displayed Seiberg–Witten curve is not the standard pure `N=2`, `SU(2)` curve, making the associated exercise invalid. Also explain that monopole condensation/confinement requires suitable soft breaking to `N=1`.
- `:451-462`: ghosts are auxiliary Grassmann fields in a gauge-fixed formalism; saying they violate the spin–statistics theorem is misleading because they do not represent physical states.
- `:807`: the stated two-dimensional mass-gap formula needs checking of normalization, representation dependence, and whether it is a mass, Casimir eigenvalue, or finite-volume energy. It is not stated with enough conventions to be reliable.
- `:813-827`: claims that three-dimensional Yang–Mills has been “completed” with a mass gap need precise citations and qualification; do not present this as a direct solved analogue without specifying the model and constructive framework.
- `:873-880`: monopole condensation and confinement belong to the softly broken `N=2` to `N=1` Seiberg–Witten story, not generically to unbroken `N=2`; distinguish the low-energy abelian theory and the breaking mechanism.
- Completeness: the chapter is accessible as physics motivation, but it does not define a rigorous QFT framework sufficiently to support the exact problem statement. It should explicitly mark path integrals, Feynman rules, and spectral claims as formal/heuristic unless a constructive framework is supplied.

### Chapter 6 — Hodge

- `:20-26`: “for curves and surfaces it holds trivially” is misleading. For surfaces the relevant codimension-one case is a theorem (Lefschetz `(1,1)`), not a triviality; explain the degree/codimension argument.
- `:66-70`: the several-complex-variable definition of holomorphicity is compressed and the notation for `∂/∂\bar z` should be checked; give the standard smoothness assumptions.
- `:113-120`: the smoothness condition for a projective hypersurface should be stated projectively (no common zero of all partial derivatives on the hypersurface); “gradient vanishes only at the origin” is an affine-cone formulation and needs explanation.
- `:196-209`: the K3 discussion needs reliable primary references. The Hodge conjecture for K3 surfaces follows from the `(1,1)` theorem plus the low-dimensional structure; the attribution to Siu and named collaborators is not adequately supported and may misrepresent the standard result.
- `:215-219`: the statement that the Hodge conjecture is known for the quintic threefold needs a precise argument and citation. “By other arguments” is not sufficient in a textbook, especially for higher-codimension classes.
- `:552-564`: the proposed construction of the cycle class using a smooth closed form supported near an arbitrary subvariety is not valid in general, especially for singular or positive-codimension varieties. Replace it with the standard Poincare-dual/current construction or cite the precise theorem being used.
- `:828` and related discussion should distinguish a generic K3 surface, a projective K3 surface, and a K3 of maximal Picard number. The claim that the Neron–Severi rank equals 20 is only true for the maximal-Picard-number case, not arbitrary K3 surfaces.
- `:921-930`: important historical and theorem claims are left in a Further Reading list without inline citations. Add citations for Hodge, Lefschetz `(1,1)`, Atiyah–Hirzebruch, K3 results, and partial results.
- Completeness: the chapter gives a broad introduction but the central conjecture and cycle-class map need a more careful treatment of rational coefficients, codimension, singular versus smooth varieties, and the precise scope of known cases.

### Chapter 7 — Birch and Swinnerton-Dyer

- `:1`: `\cite{birch}` in the chapter title produces the observed hyperref PDF-string warning. Remove citations from headings or use an optional short title without the citation.
- `:50-57`: j-invariant/isogeny claim is false as described above.
- `:71-78`: the general Weierstrass invariant formula should be checked carefully. With the standard conventions, `b_8=a_1^2a_6+4a_2a_6-a_1a_3a_4+a_2a_3^2-a_4^2`; the manuscript has incorrect coefficients. State conventions and correct the formula.
- `:108-114`: the real-topology description should say `E(R)` is either one circle or two circles; the notation `S^1 × Z/2Z` is fine abstractly but the accompanying “compact oval and unbounded branch” language is geometrically imprecise for the projective real curve.
- `:191-195`: associativity is stated correctly but the chapter should either provide a real reference/proof sketch or clearly label it as a theorem being imported.
- `:568`: the Frey-curve/modularity explanation is too compressed and can mislead readers about exactly which modularity and level-lowering statements are used in the FLT argument.
- `:603` and the introduction: weak BSD, full BSD, and finiteness of Sha are logically conflated; correct as described above.
- `appendices/appendix_problems.tex:118`: the 2-isogeny exercise should include the target curve and the exact descent map. The sketch in `:233` is not enough to verify the stated quotient and can mislead students.
- Completeness: this is the strongest arithmetic chapter structurally, but its exact BSD leading-term formula and the roles of the regulator, Tamagawa factors, torsion, periods, and Sha need to be stated together and supported by a standard reference.

## Appendices and global structure

- `appendices/appendix_problems.tex:18`: the surface classification exercise omits non-orientable surfaces while the preceding chapter states both orientable and non-orientable classifications. Add the missing case or restrict the problem explicitly.
- `appendices/appendix_problems.tex:62`: deriving incompressible Navier–Stokes from compressible Euler by simply setting `rho=const` is not a valid “incompressibility limit”; it requires a low-Mach/asymptotic argument and changes the constitutive/viscous model. Rewrite the exercise.
- `chapters/ch04_navierstokes.tex:1018-1020`: an `L^2` enstrophy bound alone does not imply an `L^infty` vorticity bound. The exercise must invoke the vorticity maximum principle or an appropriate bootstrapping argument.
- `appendices/appendix_problems.tex:103`: “every class in H^2 ... is Hodge” is false as written; only rational `(1,1)` classes are Hodge classes.
- `appendices/appendix_problems.tex:114`: for an elliptic curve over Q, the functional equation includes conductor and completed L-function normalization; writing only `L(E,s)` and `L(E,2-s)` is incomplete.
- `appendices/appendix_problems.tex:170-174`: the Caffarelli–Kohn–Nirenberg conclusion should use parabolic Hausdorff dimension/measure, not an unqualified ordinary one-dimensional Hausdorff measure statement.
- `millennium_prizes.tex:226`: `Yang--Mills \&\& mass gap` prints two ampersands; it should be `Yang--Mills \& mass gap`.
- Bibliography coverage is insufficient for the breadth of the claims. Important missing or underused sources include Caffarelli–Kohn–Nirenberg, Beale–Kato–Majda, Buckmaster–Vicol, Gross–Zagier, Kolyvagin, Atiyah–Hirzebruch, Lefschetz `(1,1)`, Balaban/constructive Yang–Mills, BRST/Slavnov–Taylor renormalization, and modern complexity-barrier surveys.
- The master file has no undefined cross-references, and the book compiles, but the build still reports five overfull boxes and a hyperref warning. The existing PDF is 191 pages with all seven chapters and five appendices included.

## Additional findings from the detailed Hodge/BSD pass

- `chapters/ch06_hodge.tex:633-637`: the Lefschetz `(1,1)` theorem is misstated. `Pic(X)` maps to integral `(1,1)` classes with `Pic^0(X)` in the kernel; the relevant identification uses the Néron–Severi group `NS(X)=Pic(X)/Pic^0(X)`.
- `chapters/ch06_hodge.tex:662-666`: the cycle-class map does not generally induce an injection after quotienting cycles by algebraic equivalence. The Hodge conjecture concerns surjectivity onto rational Hodge classes.
- `chapters/ch06_hodge.tex:751-759`: Hard Lefschetz does not prove the Hodge conjecture in middle degree or other “special degrees”; primitive middle-degree classes require separate arguments.
- `chapters/ch06_hodge.tex:800-803`: a Kähler complex torus need not be algebraic. An abelian variety is a projective/algebraic complex torus with a polarization.
- `chapters/ch06_hodge.tex:823-829`: the K3 discussion confuses `h^{1,1}=20` with the rational Hodge subspace, whose dimension is the Picard number `rho(X)`, generally 1 for a generic K3.
- `chapters/ch07_birch.tex:49-57`: the displayed j-invariant equality is algebraically wrong in addition to the same-j/isogeny error. For the stated discriminant convention, use `j=6912a^3/(4a^3+27b^2)`.
- `chapters/ch07_birch.tex:250-264`: the claim that every degree-zero divisor on an elliptic curve is principal is false; the correct statement is `Pic^0(E) ~= E`.
- `chapters/ch07_birch.tex:328-346`: naïve height does not vanish only at the identity; `(0,0)` on `y^2=x^3-x` has naïve height zero. Use the canonical height for the appropriate vanishing statement.
- `chapters/ch07_birch.tex:389-395`: rank computation is not known to be Turing-undecidable. State only that no unconditional algorithm is currently known for all elliptic curves.
- `chapters/ch07_birch.tex:716-748`: the Euler product is not absolutely convergent at `s=1`; the BSD product heuristic requires careful limiting, normalization, and bad-prime treatment.
- `chapters/ch07_birch.tex:774-811`: the Gross–Zagier formula needs Heegner hypotheses and normalization constants; “BSD is known for analytic rank <= 1” must distinguish rank results/Sha finiteness from the complete leading-term formula.
- `chapters/ch07_birch.tex:825-846`: Bhargava–Shankar average-rank and Sha claims are too broad without precise theorem hypotheses.
- `chapters/ch07_birch.tex:654-690`: the period definition and general Tamagawa-number formula are not correct as stated; use the invariant differential/real-period definition and Néron-model component groups.
- `appendices/appendix_problems.tex:256-262`: the displayed exact sequence involving `Sha` is not a standard valid exact sequence. Replace it with the standard Selmer–Mordell–Weil–Sha sequence.
- `appendices/appendix_notation.tex:39-46`: Betti numbers require specified coefficients, e.g. `b_k=dim_Q H_k(X;Q)`.
- `appendices/appendix_prerequisites.tex:20-22`: a map from an n-dimensional domain to an m-dimensional codomain has an `m x n` matrix, not necessarily `n x n`.
- `appendices/appendix_biographies.tex:14-16`: the attribution of Riemannian geometry to Riemann’s doctoral dissertation is historically inaccurate; the key source is his 1854 habilitation lecture.
- The Hodge and BSD chapters are not complete at the claimed undergraduate level: they introduce currents, Chow groups, Néron–Severi groups, Selmer groups, Néron models, Heegner points, and Euler systems without enough scaffolding. Most exercises in these areas need to be relabeled as orientation-level or advanced reading problems.

## Additional findings from the detailed Chapters 1–3 pass

- `chapters/ch01_poincare.tex:329-343`: the higher-dimensional Poincaré discussion conflates topological and smooth categories. Smale’s result is topological for `n >= 5`; exotic smooth spheres exist, and the smooth 4-dimensional problem remains open.
- `chapters/ch01_poincare.tex:361-385`: Ricci flow does not make an arbitrary 3-manifold round; after singularities and surgery it yields geometric decomposition, with round convergence only in special cases.
- `chapters/ch01_poincare.tex:493-501`: “only finitely many surgeries” requires a compact-time-interval qualification; the spherical-space-form conclusion is not valid for arbitrary closed 3-manifolds.
- `chapters/ch01_poincare.tex:547-624`: geometrization needs prime/JSJ decomposition terminology, orientability hypotheses, and “structural decomposition” rather than “complete classification.”
- `chapters/ch02_riemann.tex:337-353`: the function called `xi` is actually the completed zeta function `Lambda`; standard `xi` includes the factor `s(s-1)/2` and is entire.
- `chapters/ch02_riemann.tex:363-399`: the theta-integral normalization, analytic-continuation formula, and convergence claim are incorrect or insufficiently specified.
- `chapters/ch02_riemann.tex:416-424`: the explanation of trivial zeros incorrectly attributes poles at negative even integers to `Gamma(1-s)`.
- `chapters/ch02_riemann.tex:584-623`: the displayed relation between `pi(x)` and `psi(x)` mishandles prime powers, and the nonvanishing proof on `Re(s)=1` is invalid. The stated PNT error term also requires a quantitative zero-free region.
- `chapters/ch02_riemann.tex:699-721`: the Riemann–Siegel formula and the pair-correlation definition are incorrect/mixed with consecutive-gap statistics.
- `chapters/ch02_riemann.tex:866-880`: GRH for Dedekind zeta functions of totally real fields is not known in general.
- `chapters/ch03_pvsnp.tex:314-352`: verification runtimes use incomplete input-size parameters; use formula length and graph encoding size.
- `chapters/ch03_pvsnp.tex:452-481`: the Cook–Levin sketch claims parsimony without establishing it; satisfiability equivalence is the appropriate claim.
- `chapters/ch03_pvsnp.tex:657-680`: `P != NP` does not imply exponential lower bounds, and the implication involving one-way functions is reversed: one-way functions imply `P != NP`, not known conversely.
- `chapters/ch03_pvsnp.tex:702-723`: the “tautology oracle” relativization proof is invalid and should be replaced by a qualified Baker–Gill–Solovay summary.
- `chapters/ch03_pvsnp.tex:948-978`: Karp–Lipton is stated as an equivalence rather than the one-way implication; the complexity-landscape proposition also contradicts the discussion of `BPP=P`.
- Chapters 1–3 have very sparse inline citation coverage: zero citations in Poincare, five in Riemann, and three in P vs NP. The named theorems, historical claims, numerical records, barrier results, and current-status claims need citations attached to the prose.
- The Poincare chapter defines “simply connected” twice, and the Riemann/P vs NP chapters present research-level proof sketches and exercises without adequate hypotheses, difficulty labels, or solutions.

## Recommended repair order

1. Fix the false/incorrect mathematics: Poincare loop proof, Navier–Stokes signs/normalization/Galerkin theorem, PARITY exercise, 3-manifold exercise, BSD logic and j-invariant, Hodge exercise.
2. Correct the Yang–Mills/QCD distinctions and the formal-versus-rigorous status of the QFT discussion.
3. Rewrite theorem and exercise statements with exact hypotheses and scope.
4. Add primary/survey citations for all modern results and replace unsupported named attributions.
5. Clean source-level defects: duplicate sentence, ampersand, heading citation, notation consistency, and overfull boxes.
6. Rebuild and perform a second mathematical review after corrections; the current compilation success should not be treated as a correctness certificate.
