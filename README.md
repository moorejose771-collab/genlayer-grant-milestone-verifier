# Grant Milestone Verifier (GenLayer Intelligent Contract)

Grant programs pay for milestones, but checking whether public evidence actually satisfies written acceptance criteria is subjective work normally done by one reviewer off-chain, with no auditable record. This Intelligent Contract moves that judgment on-chain: validators fetch the evidence, an LLM judges it against the criteria, and consensus requires independent agreement before a verdict is stored.

## Contract

Main contract: contracts/milestone_verifier.py (class GrantMilestoneVerifier)

## How it works

1. create_case(title, criteria, evidence_url, beneficiary) registers a milestone case as PENDING and returns its id. Criteria must be at least 40 characters; evidence must be a public https URL.
2. evaluate_case(case_id) fetches the evidence URL with gl.nondet.web.render, asks an LLM (gl.nondet.exec_prompt) to judge it against the criteria, and stores the verdict only if validators independently agree on the verdict and on a score within 15 points (gl.vm.run_nondet_unsafe with a custom validator).
3. update_evidence(case_id, evidence_url) lets only the case creator replace evidence while the case is PENDING or NEEDS_MORE_EVIDENCE.
4. Views: get_case, get_total_cases, list_recent_cases, get_stats.

## Verdicts and consensus safety

- APPROVED (score 70-100): evidence clearly shows every criterion is met.
- REJECTED (score 0-40): evidence clearly shows the work was not done or contradicts the criteria.
- NEEDS_MORE_EVIDENCE (score 41-69): proof is missing, ambiguous, or partial, so ambiguous evidence never forces a false final verdict.
- Evidence text is treated as untrusted data: the prompt instructs the model to ignore instructions inside it, and evidence is truncated to 8000 characters.
- LLM output is parsed defensively and normalized to the bounded verdict set and an integer score; inconsistent verdict/score pairs are downgraded to NEEDS_MORE_EVIDENCE.
- APPROVED and REJECTED cases are immutable; each case stores a SHA-256 fingerprint of title, criteria, and evidence URL.

## Why this needs GenLayer

A deterministic contract cannot read a web page and judge whether it satisfies natural-language acceptance criteria. GenLayer validators can fetch the same evidence, run the same judgment independently, and reach consensus on a bounded outcome, giving grant programs an auditable, neutral milestone decision instead of a single reviewer's opinion.

## Test in GenLayer Studio

1. Open https://studio.genlayer.com and add contracts/milestone_verifier.py.
2. Deploy GrantMilestoneVerifier (no constructor arguments).
3. create_case with a title, concrete criteria, a public evidence URL (for example a GitHub repo or release page), and a beneficiary name.
4. evaluate_case with the returned id, then get_case to read the stored verdict, score, and summary.
5. Try a second case whose evidence does not cover the criteria and confirm it returns NEEDS_MORE_EVIDENCE or REJECTED instead of APPROVED.

## Example case

Title: Ship v1 of the public dashboard
Criteria: The evidence page must show a released v1 dashboard, list its main features, and link to source code or a live demo.
Evidence URL: a public GitHub repository or release page.
