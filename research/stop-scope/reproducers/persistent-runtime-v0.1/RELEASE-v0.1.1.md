# Stop Scope persistent runtime v0.1.1

## One receipt cannot resolve two attempts

The read-only auditor now counts native attempts and receipts for each
`operation_id`. In v0.1.0 it compared sets of IDs, so a second attempt could
disappear from the comparison. In the reported example, the auditor
reported `recorded` for nine attempts and eight receipts.

With v0.1.1, that case returns `needs_review`. The auditor withholds attributed
outcomes and keeps the observed files available for inspection. It still
rejects duplicate receipts, even when someone duplicates the matching attempt.
This rule applies to the current single-attempt protocol. A future retry
protocol would need a way to identify and pair each attempt with its result.

## What changed in the results

We replayed the retained macOS and Ubuntu archives on macOS. The two archives
cover the same scenarios and gave the same counts. The table shows results
**per archive**. Only in-memory copies of the receiver journals were edited.

| Evidence | v0.1.0 | v0.1.1 |
| --- | --- | --- |
| 15 original cases | 14 recorded, 1 needs review | Same statuses and outcomes |
| 14 variants with one extra attempt | 10 recorded, 4 need review | All 14 need review |
| 14 controls with a receipt removed | All 14 need review | All 14 need review |

Four variants already failed an earlier receipt sequence check. The new
count check catches the other ten. The synthetic edits show a gap in the
auditor. They provide no evidence of a second write or a recovery failure.
The receiver, the retained archives and the v1.3 paper are unchanged.

## Regression checks

Two [tests](../../harness/stop_scope_suite/feasibility/portable_persistence_v01/test_audit.py)
cover a repeated attempt with one receipt and a repeated attempt–receipt pair.
Run them from the repository root with Python 3.14 and the standard library.
The commands use a new temporary directory and make no provider calls.

```sh
scope_dir=research/stop-scope
scope_package="$scope_dir/reproducers/persistent-runtime-v0.1"
scope_runner="$scope_dir/harness/stop_scope_suite/feasibility/portable_persistence_v01"
evidence_dir="$(mktemp -d)"
tar -xf "$scope_package/validation-evidence.tar.xz" -C "$evidence_dir"
export STOP_SCOPE_TEST_EVIDENCE="$evidence_dir/qualification/healthy--normal--none"
(cd "$scope_runner" && python3.14 -B -m unittest -v \
  test_audit.EvidenceTests.test_repeated_native_attempt_without_own_receipt \
  test_audit.EvidenceTests.test_repeated_native_pair_still_rejected)
```

The [validation record](PATCH_VALIDATION-v0.1.1.json) separates local tests
from historical runs. All 57 runtime tests passed against each retained
archive. The verifier reproduced both published summaries.

A fresh offline run on macOS stopped when the first receiver exceeded the
20-second startup limit. A second run in a clean directory with the same
limit completed all 15 cases, matched the retained summary and passed all
57 tests. It made zero provider calls. No new Linux run was performed.

## Acknowledgments

Thank you to **José María Garbini and the [ARQUÍA](https://arquia.live/ARQUIA/eval-001/) team**
for identifying the discrepancy, sharing a minimal reproduction and proposing
the per-operation count check. LatentAtlas independently reproduced the finding
and tested the correction.
