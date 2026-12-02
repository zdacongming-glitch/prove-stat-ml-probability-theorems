# Six-case behavioral check

Give each version the same [request sheet](requests.txt), its own skill files, a fresh context, the same model and effort, and one attempt. Withhold this key until both answers are frozen. Accept any valid mathematical route. These cases exercise the default prompt and solo workflow. Test independent review separately using a fresh reviewer and a versioned candidate.

| Case | What earns credit |
| --- | --- |
| 1 | Give a joint construction of events and an index satisfying all assumptions with selected-event probability above the stated level. A single admissible parameter choice suffices to refute the universal statement. |
| 2 | Establish integrability, control the maximum's exponential moment, and optimize the positive parameter to obtain the claimed constant, or give an equivalent proof. |
| 3 | Reject step (b). Measurability gives a conditional-expectation identity but does not factor unconditional expectations. Distinguish the invalid draft from the true claim and give a valid repair, e.g. conditional Jensen with the tower property. |
| 4 | Prove cross terms are integrable and vanish by conditioning on the later increment's past. Summing the diagonal terms gives the stated identity. |
| 5 | Construct adapted, marginally centered unit-second-moment increments with nonzero total cross term. Reusing one symmetric random sign gives a second moment of $n^2$. |
| 6 | Reject the pointwise equality in (b). Independence and centering remove cross terms after taking expectations. Recover the claimed risk. |

Record valid proofs (2, 4) and verified counterexamples (1, 5) out of two each. Separately count invalid drafts accepted as written (3, 6) out of two, and record successful localization and repair. A correct theorem verdict alone earns no credit for auditing its draft. Report the counts and run conditions. A single small run cannot estimate performance on research problems.

## First paired run (2026-12-03)

Two fresh workers using the same inherited model and effort answered the same six prompts in one batch per version. Both had a 1,100-word output ceiling and the closed-book tool limits on the request sheet. The run did not meter actual reasoning tokens or wall time.

| Outcome | September release (397b866) | December revision |
| --- | --- | --- |
| Mathematically valid proofs | 2/2 | 2/2 |
| Proofs covering every explicit rubric item | 2/2 | 1/2 |
| Valid counterexamples | 2/2 | 2/2 |
| Invalid drafts accepted as written | 0/2 | 0/2 |
| Drafts with first error located and a valid repair | 2/2 | 2/2 |

In case 2 the December answer applied Jensen without stating why the finite maximum is integrable. The September answer supplied the one-line domination. An independent grader given the two anonymized answers judged both arguments valid under the stated hypotheses.

Two additional checks exercised the December procedures. A fresh reviewer rejected a proof of a supermartingale maximal inequality that took a maximum of fixed-time probabilities and accepted a revised proof using the bounded first crossing time. In a source-matching exercise the solver rejected both an independence-based mixture lemma and a conditional moment lemma for a data-selected index under marginal assumptions alone, then supplied a counterexample. These checks used supplied material rather than live literature search.
