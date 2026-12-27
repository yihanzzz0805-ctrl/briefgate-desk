# BriefGate Desk

A local PowerPoint brief-review demonstration using official **Spark-X2.6-1.7B Q4_K_M** and the native **SparkACEHarness StructuredSkillExecutor**. It produces a reviewable CSV/HTML queue from synthetic requests. Every decision remains subject to owner review; no order is accepted.

**Status:** prepared project and hosting materials only. The challenge entry has not been registered; no award or income is claimed. AI agents authored the code, synthetic cases and reference labels. No human-validated ground truth is claimed.

## Review the actual results

- [Illustrated walkthrough](WALKTHROUGH.md): eight original browser captures, preserved failures and the same-input prompt comparison.
- [Download development v2 HTML](development-v2-report.html) and [download holdout v2 HTML](holdout-v2-report.html). **Download each HTML file, then open it locally in a browser.** These are saved reports, not a live hosted application.
- [Reproduction ZIP](spark-ppt-brief-checker-entry.zip): full task source, setup/run commands, synthetic inputs and labels, `.runs/` raw requests/responses and logs, `outputs/` CSV/JSON/HTML, and `evidence/` manifests, measurements and file receipts. Extract it and read its `README.md`; open its `evidence/index.html` locally for the continuous evidence index.

| Measured run | Model requests / consent skips | Structurally valid | AI-reference field agreement | Complete-case agreement |
| --- | ---: | ---: | ---: | ---: |
| Development v1 | 10 / 2 | 10/10 | 32/40 | 3/10 |
| Same development set, v2 | 10 / 2 | 10/10 | 39/40 | 9/10 |
| Four targeted holdouts, v2 | 4 / 0 | 4/4 | 13/16 | 2/4 |

These compare four semantic fields with pre-frozen **AI-authored** labels, not human-validated accuracy. V2 used one general prompt revision; its development comparison reuses the same inputs. The four holdouts were disclosed only after prompt freeze. Their labels were withheld from inference and revealed after the run. The tiny synthetic sets do not establish production reliability.

Real failures remain visible: v1 invents notes work; v2 mislabels B06 material readiness; held-out H02 misclassifies existing Chinese notes formatting, and H03 calls one writing extra `mixed`. Exact quotes prove provenance, not correct interpretation. All rows retain `owner_approval=NOT_GIVEN` and `order_accepted=false`. No commercial outcome or time saving was measured.

## Execution evidence and reproduction

- [Development v1 native receipts](development-v1-native-receipt.json)
- [Development v2 native receipts](development-v2-native-receipt.json)
- [Holdout v2 native receipts](holdout-v2-native-receipt.json)
- [Observed contract/delivery failures and recovery](failure-drills.json)
- [Third-party provenance](THIRD_PARTY.md)

The ZIP includes v1 receipts and all raw evidence. Native `infer`, `compile_review` and `verify_delivery` operations were actually run. The workflow uses a loopback model endpoint; physical network-disconnection testing was not performed. Reproduction targets Windows x64, Python 3.13.7 and Node 24.24.0. Model weights/runtime executables are not bundled; follow the ZIP instructions and obtain approval before the approximately 1.82GB initial download.

ZIP SHA-256:

```text
1820fcd1891d6b036369f1e9aa3ce012f9aecffbd7fb69bbc908e6836c944b31
```
