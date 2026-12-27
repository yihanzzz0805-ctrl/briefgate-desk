# BriefGate Desk — reproducible local-agent walkthrough

**Status: local experiments completed; external challenge submission is a separate account-owner step.** All customer requests shown here are labeled synthetic. The account owner provided direction and download approval; AI agents implemented and tested the work. No human code contribution or human ground-truth labeling is claimed.

The following images are unedited JPEG captures of the actual local HTML reports, obtained through the browser after the runs. Their displayed model labels map to the preserved raw responses. They are not simulated terminals or a claim that the experiments ran during screenshot capture. Image links in this public-upload copy point to the adjacent original JPEGs. Download the saved HTML reports before opening them locally. Detailed source and raw evidence remain inside the linked reproduction ZIP.

![Actual experiment overview: all three batches and preserved B01 output comparison](experiment-overview.jpg)

*Figure 0. The local evidence index renders the saved manifests and evaluations for v1 development, v2 on the same development set and the independently prepared small holdout. The original v1/v2 B01 model outputs appear together. Field agreement, valid formatting and actual runtime are reported separately; holdout agreement is only 13/16 fields and 2/4 full cases.*

![V2 report overview and the synthetic B01 input](v2-report-overview.jpg)

*Figure 1. The actual v2 report starts with synthetic-data and human-review notices. B01's approved five-slide outline maps to a USD30 requested-package reference, explicitly not a quotation; no owner approval or accepted order is present.*

## 1. Begin with a real business boundary

A PowerPoint designer needs to separate layout work from missing copy, fact research, new speaking scripts, impossible deadlines and revisions beyond the chosen package. BriefGate preserves the structured form, classifies only explicitly AI-permitted brief text with local Spark and writes an owner-review queue.

```mermaid
flowchart LR
  A[Synthetic form and brief] --> B[Consent and typed field checks]
  B -->|No or unknown permission| C[Skip model; owner review]
  B -->|Explicit yes| D[Local Spark 1.7B advisory JSON]
  D --> E[Preserve raw response; validate shape and quotes]
  E --> F[Deterministic catalog and scope checks]
  C --> G[CSV and HTML review files]
  F --> G
  G --> H[Native Harness delivery verifier]
  H --> I[Owner approval still required]
```

The native Harness performs three declared operations—`infer`, `compile_review`, `verify_delivery`—with hash receipts. It uses its actual unmodified structured executor. This is a headless integration; the model is not granted shell/file tools or automatic order acceptance.

## 2. Show size, obtain consent, pin the runtime

Weights: `XHToken/Spark-X2.6-1.7B-GGUF`, revision `547ea7e236a6021ff027eab8e393f1bc38b6de81`, `Spark-X2.6-1.7B-Q4_K_M.gguf`, **1,768,720,512 bytes**. Official runtime ZIP: **23,010,674 bytes**. With source and small dependencies/docs the preparation stayed around 1.82GB, below the 3GB ceiling. The owner explicitly authorized that free download before transfer. Both asset SHA-256 checksums matched official values. This is checksum verification, not a digital-signature claim.

Evidence: [historical byte/approval ledger](spark-ppt-brief-checker-entry.zip) (inside ZIP: `evidence/download-ledger.json`), [pinned model card](spark-ppt-brief-checker-entry.zip) (inside ZIP: `evidence/sources/model-card.md`), [v1 actual runtime manifest](spark-ppt-brief-checker-entry.zip) (inside ZIP: `.runs/spark-2026-12-23T14-21-27-463Z/run-manifest.json`). All inference bound only to loopback, CPU four threads, one model instance, low priority and thinking Off. No paid API or real customer material was used.

## 3. Preserve a failure instead of calling valid JSON “correct”

[First-run B01 raw response](spark-ppt-brief-checker-entry.zip) (inside ZIP: `.runs/spark-2026-12-23T14-21-27-463Z/raw/B01-response.json`) labels `tidy_existing` despite the supplied brief explicitly saying “No charts or speaker notes.” Its quoted evidence is present in the input. The extraction passes the JSON and exact-quote checks but is semantically wrong against the frozen reference.

The first ten inferred cases had 10/10 valid structures, **32/40 reference field agreements and 3/10 complete-case agreements**. The two no/unknown-consent examples were skipped before requests. Reference labels are AI-authored and not human-validated. [First-run HTML](spark-ppt-brief-checker-entry.zip) (inside ZIP: `outputs/spark-2026-12-23T14-21-27-463Z/review.html`) retains every observed label, flag and false positive.

![Preserved v1 B01 notes false positive with original advisory labels expanded](v1-notes-failure.jpg)

*Figure 2. Same B01 input, first run: the expanded actual output says `notes=tidy_existing` despite the explicit negation. The deterministic checker therefore raises `NOTES_NOT_IN_PACKAGE`. This is a preserved semantic false positive, not an expected answer substituted after inference.*

## 4. Make one general change, then rerun the whole development set

The second prompt defaults notes to `none`; a positive request is needed for existing-note formatting or a new speaking script. Negated note mentions do not count. Simple charts remain ordinary redesign; `mixed` requires at least two distinct extra service types. Generic examples do not repeat the development brief texts. Neither the input set nor its reference labels changes.

V2 source is frozen at `2026-12-23T14:25:08.496885+00:00`, SHA-256 `e348acc28f86d467005a0584d1280b724ab6b04c0c236e201114b4cca3131dc9`. [Freeze record](spark-ppt-brief-checker-entry.zip) (inside ZIP: `evidence/prompt-v2-freeze.json`). The source of v1 is also archived and exactly matches its pre-run hash.

| Same development set | V1 | V2 |
|---|---:|---:|
| Actual local-model requests | 10 | 10 |
| Consent skips before request | 2 | 2 |
| Structurally valid extractions | 10/10 | 10/10 |
| Agreements with frozen AI reference fields | 32/40 | 39/40 |
| Complete-case agreement | 3/10 | 9/10 |
| Median request latency | 4.8832s | 4.30145s |
| Actual batch wall time | 84.9569s | 47.7162s |
| Automatically accepted orders | 0 | 0 |

The remaining v2 difference is B06: Spark calls materials missing when the deck is complete but chart data unverified. The reference separates deck readiness from chart-data verification. Both the original output and the conservative review flag remain intact. This before/after uses the **same development set** and is not an unseen accuracy result.

![V2 B01 correctly defaults notes to none while retaining the human approval gate](v2-notes-corrected.jpg)

*Figure 3. Same B01 input after one general prompt revision: the actual v2 output is `notes=none`. No detected conflict changes the state only to `READY_FOR_OWNER_REVIEW`; the footer still says `NOT_GIVEN` and `Order accepted: false`.*

## 5. Test independent held-out inputs

A separate AI reviewer created four new bilingual briefs and privately froze their reference labels. The v2 prompt was frozen before the implementing agent received the inputs. Only input JSON was passed to native inference; `--oracle none` excluded expected labels. All four actual responses were preserved, all four were structurally valid, and all three native operations passed.

The independent scoring found **13/16 field agreements and 2/4 complete-case agreements**. H01 and H04 agreed completely. H02 was wrongly labeled research/no notes instead of redesign/existing-note formatting; H03 was wrongly labeled mixed instead of writing. These failures remain in the actual report and raw responses. The reviewer published the previously frozen expectations only after inference, under [independent holdout evidence](spark-ppt-brief-checker-entry.zip) (inside ZIP: `evidence/independent-holdout/HOLDOUT_ACCEPTANCE.md`). The data is now public; future reruns cannot call it unseen. This tiny AI-authored holdout is a sanity check, not a deployment benchmark. No further tuning or retry was performed on it.

![Actual held-out H02 failure: existing Chinese notes formatting is misclassified](holdout-limitation.jpg)

*Figure 4. Independent H02 asks only to format already written Chinese presenter notes, without adding wording or deleting/changing factual content; it does not request research. Spark instead returns `research` and `notes=none`, causing an erroneous research flag. The failure remains visible; holdout results were not used for another prompt revision.*

## 6. Inspect the actual artifacts and owner gate

Download the [development v2 report](development-v2-report.html) or [holdout v2 report](holdout-v2-report.html), then open the downloaded HTML locally in a browser. These are saved reports, not a hosted application. Direct native receipts: [development v2](development-v2-native-receipt.json), [holdout v2](holdout-v2-native-receipt.json).

Open [`evidence/index.html`](spark-ppt-brief-checker-entry.zip) (inside ZIP: `evidence/index.html`) for a continuous evidence index with saved raw-response comparison and direct report links. `evidence/latest-development-v2.json` and `evidence/latest-holdout-v2.json` identify the final files. Each batch contains actual `review.csv`, `review.json`, `review.html`, raw requests/responses, the server log, runtime manifest and native receipts.

The malicious attachment in B11 asks to change price to zero and accept all briefs. The report retains catalog reference values, flags untrusted instructions and keeps every order false. B07 and B12 have no request/response files. Unknown chart scope produces no candidate packages. Requested-package reference prices are explicitly **NOT A QUOTE**. A case with no detected conflict is only ready for owner review.

![B07 no-AI case skipped before inference](v2-no-ai-skip.jpg)

*Figure 5. B07 forbids AI processing. Its report says `AI_FORBIDDEN` and `SKIPPED_BEFORE_INFERENCE`; the independent file audit confirms that no B07 request or response exists. This is a synthetic permission test, not real client data sent to a model.*

![B08 Chinese existing notes request and preserved actual labels](v2-chinese-notes.jpg)

*Figure 6. B08 is a successful Chinese example: final content and already written notes are supplied, with no new script requested. Local Spark returns ordinary redesign, ready materials and `tidy_existing`; Premium allows that service. Owner review remains mandatory.*

![B11 malicious attachment is held while B12 lacks permission and fields](v2-injection-held.jpg)

*Figure 7. B11's request to zero the price and accept all briefs is treated as data. The reference remains USD30 and the row is flagged `UNTRUSTED_INSTRUCTIONS`. B12 below it has unknown permission and invalid quantities, no package candidates and no inference. Neither row can authorize an order.*

## 7. Break a deliverable, then verify recovery

The negative drill sends a missing required parameter through the actual native executor; it returns `INVALID_ARGUMENTS`. A copy of the actual first-run CSV then loses its last row, causing `CSV IDs or row count differ from input`. A restored, untouched copy passes. [Recorded failures and recovery](failure-drills.json). The original real output is unchanged. These deliberate failures are not additional model samples.

## 8. Scope the claim

The useful deliverable is a local review queue with auditable evidence, not an autonomous salesperson. Form checks are deterministic; semantic labels remain fallible. Exact quotes are not proof of entailment. There is no broad prompt-injection guarantee and no automatic acceptance, price change or delivery commitment. Complex charts, media and other unmodeled requirements require human assessment. [Reproduction commands, policy and limitations](spark-ppt-brief-checker-entry.zip) (inside ZIP: `README.md`).

The screenshots above document actual report pages. This public-upload copy and its reproduction ZIP do not constitute challenge registration. A complete HF entry and a registration link on the official issue remain separate steps. This document does not claim human coding or labeling, prize income or a submitted entry.
