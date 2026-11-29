# Third audit resolutions

## Items 1, 2, 3, L1 (S-04), L3 (N_m, \pair/\inner, ħ)
| item | verified? | fix |
|---|---|---|
| 1 (04-manifolds α-density) | yes: g\|dx\|^α = g̃\|dy\|^α gives g̃ = g\|det ∂x/∂y\|^α | Stated the transformation explicitly with \|det(∂x/∂y)\|^α. |
| 2 (02-euclidean ph-algebra(i)) | yes: eq:right-left carries (−i)^{\|β\|}/β! | Inserted (−i)^{\|α\|} in the quoted terms. |
| 3 (03-microlocalization propagation) | yes | "For every N, the terms with \|α\|<N ... contain derivatives of ψ, and the remainder has order 1−N". |
| L1 S-04 meta-comments | yes (L365–366, plus same kind at L9, L18, L94, L128, L134) | Rephrased "correction / original / amended / earlier version / now" as direct statements of why the hypothesis or definition is as it is; maths unchanged. |
| L3 N_m vs N_{−m} | yes: 08's N_{−m} (trivialized by ρ^{−m}, sections homogeneous of degree m) is 04's N_m | Renamed to N_m in 08-conormal (2 places), noting it is the bundle N_m of ch:manifolds. |
| L3 \pair vs \inner (03 L1678) | yes: preamble reserves \pair for distributional pairing, \inner for sesquilinear | Sesquilinear pairing at L1678–1682 now uses \inner. |
| L3 ħ (04b L27–28) | yes (consistent but unconventional) | Now −½ħ² d²/dx², ħ=ε. ħ used nowhere else. |

## Items 4, 5, 6, 7, L3 (06-determinants L316) — 05-isotropic, 06-determinants, S-06-determinants

| item | verified? | fix |
|---|---|---|
| 4 | yes (isotropic:prop:complex-order gives adjoints in Psi^{zbar}_{iso,ph}) | (I1) now: adjoints/transposes of Psi^m stay in Psi^m; transposes of Psi^z_{iso,ph} in Psi^z_{iso,ph}, adjoints in Psi^{zbar}_{iso,ph}. |
| 5 | yes (tilde a(z) is in C^inf of the radial compactification, i.e. Gamma^0_ph) | `\Symph{0}` -> `\Gph{0}` in the formula for dot A; added `\providecommand{\Gph}` at top of 06 (as in 05/S-06). |
| 6 | yes ((u,P_s v) not bounded by ||u||_s for s<0) | (iv) proof now writes (u,v)=(Lambda_s u,G_s^* v)+(P_s u,P_s v) using P_s=P_s^2=P_s^*, with G_s^*, P_s bounded H^{-s}->L^2 by (v). |
| 7 | yes; 12 labels (compact-inclusion+compact and finite-rank-inverse+fredholm counted as pairs) duplicate isotropic:ex:sobolev-integer, sobolev-compact, finite-rank-parametrix, index-zero, koszul, WF-operator, partition, WF-distribution, Sec. HO (prop:HO-spectrum/eigenspaces), prop:Hiso-fredholm | Removed determinants:ex:{sobolev, compact-inclusion, compact, finite-rank-inverse, fredholm, oscillator, necessity, koszul, ess-supp, partition, perturbation-sobolev, wf} and their solutions in S-06 (with soldeterminants:eq:{weights,car,cutoff}, used only there). Kept matrix-det, closed, bundles, extend. Only outside use: 06 (I-oscillator) "See also" now cites isotropic:prop:HO-spectrum, HO-eigenspaces. Exercises intro now points to isotropic:sec:exercises. No remaining reference anywhere in chapters/. |
| L3 (06 L316) | yes | `\int K(x,x)dx` -> `\int\tr K(x,x)dx` in determinants:eq:trace-symbol. |

## Items 15, 16, 17; L1 (S-14, S-14b, S-15); L3 (15-eta e^{x_1}, eta:fig:variation, families:fig:relative)

| item | verified? | fix |
|---|---|---|
| 15 families:lem:natural | yes: preimage of supp psi in V1+V2 is non-compact when rank V2>0, F_+- not trivialized | Proof now records that the non-invertibility set lies in the compact L={v1 in C, v2 in K2} inside (V1+V2)\|_O. It stabilizes by H with G_+ + H trivial (bundles pulled back from Y), trivializes G_- + H off L via m(1,psi)+Id, applies (K3), then runs the homotopy m(1,(1-t)psi+t) on (V1+V2)\|_O |
| 16 scindex:lem:invertible | yes, both points | P is now a compact manifold, possibly with boundary. The holomorphic clause covers a compact subset with smooth boundary of a complex manifold, holomorphic in the interior. Application in prop. on quantized idempotents now names P (closed annulus around Gamma). R^*(w,.) changed to R^*(.,w) (checked: kernel of RTR is <TR(.,w'),R^*(.,w)>) |
| 17 scindex:ex:frame(a) | yes | Statement (a) now treats dim Z_b=0 (pi_k=Id) and assumes dim Z_b>0 for the hint. Solution already handled the case; its amendment remarks were rewritten (see L1) |
| L1 S-14-families | yes | removed "the formula was also checked symbolically" |
| L1 S-14b | yes | "remark on the hint of the original statement"/"statement has been amended" rewritten as a direct remark on the choice of projections; "as the exercise now assumes" changed to "as the exercise assumes" |
| L1 S-15-eta | yes | meta note replaced by the mathematical content (u-d(chi tau) need not vanish near the boundary, example kept) |
| L3 e^{x_1} sign (15-eta) | ambiguous rather than wrong: the stated -i d_{xi_1} is correct for e^{-x_1}Ae^{x_1}, wrong for e^{x_1}Ae^{-x_1} | made explicit: e^{-x_1}Ae^{x_1}, with symbol expansion sum (-i)^k/k! d_{xi_1}^k a, from D_{x_1}e^{x_1}=e^{x_1}(D_{x_1}-i) |
| L3 eta:fig:variation | yes | beta changed to B in figure and caption (matching eta:thm:variation) |
| L3 families:fig:relative | yes (rendered: arrowhead ended at radius ~1.46, inside the annulus, not on the boundary circle r=1.6) | endpoint changed to (1.585,0.22), on the thick boundary circle; re-rendered and checked |
