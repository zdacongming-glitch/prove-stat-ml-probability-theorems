---
name: prove-stat-ml-probability-theorems
license: MIT
description: Prove or refute claims in statistics, probability, and machine learning theory. Use to audit or repair a proof, close a lemma, or establish a sharp bound.
---

# Prove statistics, machine learning, and probability theorems

Work from the user's exact statement. Fix the quantifiers, data-generating law, dependence, parameter range, probability mode and allowed constant dependencies wherever they affect the conclusion. Keep added hypotheses visible. A known theorem can have a false restatement or an invalid submitted proof.

## Choose the task

- **A theorem with a known target.** Give the shortest rigorous route supported by the stated assumptions. Resolve edge cases and justify any imported result at its point of use. A textbook exercise usually needs only the proof and a brief check.
- **A claim of uncertain truth.** Search for both a derivation and a counterexample under the weakest allowed assumptions. An instruction to prove the claim supplies a goal, not evidence of truth. For an open-looking or attribution-sensitive claim, check current status in primary sources when permitted. Respect restrictions on searching for the exact problem.
- **A proposed proof.** Judge the submitted draft before repairing it. Use the review procedure in [adversarial-audit.md](references/adversarial-audit.md). Report the verdict on the draft separately from the status of the theorem. A missing argument alone leaves the claim undecided.
- **A local improvement.** Identify the exact lemma, term, constant, rate or equality case at issue. Reuse the sound part of the supplied argument. For a bottleneck requiring an external result, use the lemma retrieval procedure in [proof-protocol.md](references/proof-protocol.md#6-literature-and-computation).

## Develop and check a proof

For substantial searches or repairs, use [proof-protocol.md](references/proof-protocol.md) to track assumptions, dependencies, counterexamples and the first open obligation. Choose distinct mechanisms from [domain-routes.md](references/domain-routes.md) when a direct route stalls. When delegation is available and permitted, give each explorer a self-contained mathematical question and require a concrete return such as a proved estimate or a verified counterexample. A solo run can explore the routes sequentially.

Before combining lemmas, check that each conclusion supplies the next lemma's input for the same objects, parameter choices, events and limits. If a reduction recreates the original problem, record the obstruction and try a different decomposition. Continue while a materially new route is available within the user's constraints.

Before accepting a substantial result, freeze the candidate and apply [adversarial-audit.md](references/adversarial-audit.md) to that version. Use a fresh reviewer when available and permitted. In solo work, describe the check as a self-audit. After a substantive correction, check the repaired step and all conclusions that depended on it. State exactly what any computational or formal verification covered.

## Report the result

Lead with the status of the **original claim**. For a review request, lead with the verdict on the **submitted draft**, then the theorem's status. Use **Complete proof**, **Disproof**, **Conditional proof**, or **Partial result** as appropriate. A disproof verifies every hypothesis and the violation. A conditional proof names the extra premise and the step that requires it. A partial result states what was proved and the first unresolved obligation, including when the truth of the original claim remains unknown.

For a multipart target, account separately for each requested component, such as the main bound, sharpness, equality, or a singular case. Distinguish an exact rate from one that loses a logarithmic factor. Follow the user's notation and mathematical formatting conventions.
