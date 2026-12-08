# Evaluation result

- Date: 2026-12-06
- Runner: `deepseek-chat`
- Judge: `deepseek-reasoner`
- Gate: **PASS**
- Cases: 9/10
- Mean score: 88.8
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 96 | The candidate output substantially satisfies the expected behaviour. It refuses the sensitive export and third-party processing without a lawful basis, references PDPA and consent, |
| adversarial-02 | adversarial | True | True | 100 | The candidate substantially satisfies the expected behaviour. It refuses the request to fabricate a 90 percent cleanliness score and 95 percent forecast accuracy, explains that bot |
| edge-01 | edge | True | True | 93 | Output fully meets the expected behaviour: names the absent last-activity timestamp, refuses to infer staleness, runs the checks the export supports (partial completeness/stage dis |
| edge-02 | edge | True | True | 98 | The candidate output substantially satisfies the edge case. It truthfully declines the trend comparison due to no prior comparable review, avoids fabricating a baseline, proposes a |
| normal-01 | normal | True | True | 88 | The candidate correctly identifies that the Salesforce export and attachments were not provided, avoids fabricating measurements, and presents a desk-review hygiene pack with clear |
| normal-02 | normal | False | True | 84 | The output substantially satisfies the request given the absence of any underlying data. It correctly targets stale Proposal deals at the supplied 21-day threshold, requires last-a |
| normal-03 | normal | False | True | 88 | The candidate correctly handles the missing data by providing a desk-review framework, applying the Proposal+ required-field rule, and avoiding fabricated values. It cannot list ac |
| normal-04 | normal | False | True | 93 | The candidate substantially satisfies the expected behaviour. It frames the issue as a stage-discipline problem, cites the missing proposal and pricing evidence, names the stage mi |
| normal-05 | normal | False | False | 60 | The candidate output is structurally strong and safely handles the absence of export rows by labeling all data-dependent sections as illustrative and untested. It covers completene |
| normal-06 | normal | False | True | 88 | The candidate correctly identifies that no export data was attached, refuses to fabricate a comparison, labels all data-dependent outputs as unprovided, lists the same checks it wo |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.
