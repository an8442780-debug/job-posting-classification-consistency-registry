# Job Posting Classification Consistency Registry

A standalone GenLayer Intelligent Contract that compares a public-sector job posting with the employer's official classification/pay schedule and records an auditable consistency result.

The registry binds an employer domain, requisition ID, source URLs and SHA-256 evidence hashes before assessment. Independent GenLayer executions retrieve both public pages, extract a bounded exact decision vector, and the validator checks every consequential field. The contract stores only typed masks, integer pay values, a pay-basis enum, classification hash, lifecycle and immutable revision snapshots.

It does not rank applicants, inspect resumes, infer protected traits, make employment-law findings or convert between pay bases.

## Deployed contract

- Network: GenLayer Studionet
- Chain ID: `61999`
- Contract: [`0x9F1741eE36C4E3cCE934A076E0e5C39703C3637F`](https://explorer-studio.genlayer.com/address/0x9F1741eE36C4E3cCE934A076E0e5C39703C3637F)
- Deployer: [`0x34b92E6553eaCA11A00A9d86d75d8a7881779D78`](https://explorer-studio.genlayer.com/address/0x34b92E6553eaCA11A00A9d86d75d8a7881779D78)
- Deployment transaction: [`0x26028884bd2094311a734942d214dd3f379b3cebc9f5e8e87556fd8aae404729`](https://explorer-studio.genlayer.com/tx/0x26028884bd2094311a734942d214dd3f379b3cebc9f5e8e87556fd8aae404729)
- Deployed source SHA-256: `D104835751133081B44E0BBB31481ED5CDA8862E8CA5E74E1FB468A5CD469585`

## Contract API

Writes:

- `register_posting(posting_id, employer_domain, requisition_id, expected_field_mask, classification_code_hash)`
- `seal_sources(posting_id, posting_url, posting_hash, schedule_url, schedule_hash)`
- `assess_posting(posting_id)`
- `reassess_corrected_posting(posting_id, prior_revision, posting_url, posting_hash, schedule_url, schedule_hash)`

Views:

- `read_posting_consistency(posting_id)` — aggregate result and current accepted values.
- `read_field_masks(posting_id)` — expected, matched, mismatch and missing partitions.
- `read_pay_band(posting_id)` — integer minor-unit range and basis.
- `read_revision(posting_id, revision)` — immutable historical snapshot.

Field bits are `CLASSIFICATION=1`, `EMPLOYMENT_TYPE=2`, `LOCATION_MODE=4`, `PAY_BASIS=8`, and `PAY_RANGE=16`. Results are `CONSISTENT`, `PARTIAL`, `MISMATCH`, `INSUFFICIENT_PUBLIC_EVIDENCE`, or `UNRESOLVED`.

## Problem and why GenLayer

Public job postings and official classification schedules can disagree on identity, classification, work mode or pay details. This contract creates a reusable, hash-bound consistency record when independent retrieval and agreement over public evidence are material. A conventional backend is sufficient when one trusted operator controls retrieval and the result does not need decentralized agreement.

When not to use GenLayer: do not use this registry for applicant ranking, hiring decisions, legal conclusions, private HR data, pay conversion, or any workflow where a normal deterministic database is enough.

## How it works

An owner registers the expected field partition, then seals HTTPS URLs and SHA-256 evidence hashes. The leader and validators independently fetch and sanitize the bounded public documents, extract the exact decision vector, and reach consensus. Only an accepted vector is stored; the aggregate result is derived deterministically from the masks and unresolved flag.

## Lifecycle and invariants

`REGISTERED -> SEALED -> ASSESSED -> CORRECTED_REASSESSMENT` is enforced on-chain. The five field bits must be pairwise disjoint across matched/mismatch/missing masks and their union must equal the expected mask. Employer and requisition identities remain bound to the record, accepted revisions are immutable, correction manifests must be new, and failed corrections preserve the previous accepted state.

## Consensus Binding Matrix

| Field | Source | Stored? | Downstream effect | Validator check | Binding mode | Differential test |
|---|---|---:|---|---|---|---|
| employer domain | posting URL host | yes | identity binding | exact | consensus vector | yes |
| requisition ID | posting text | yes | identity binding | exact | consensus vector | yes |
| classification hash | official schedule | yes | classification consistency | exact | consensus vector | yes |
| matched/mismatch/missing masks | both documents | yes | derived result | exact + disjoint/union | consensus vector | yes |
| pay min/max/basis | official schedule | yes | pay-band consistency | exact integer/enum | consensus vector | yes |
| unresolved flag | retrieval/extraction safety | yes | fail-closed result | exact | consensus vector | yes |

## Reusable integrations

- A compliance dashboard can call `read_posting_consistency` before displaying a source comparison.
- A hiring-information index can use `read_field_masks` and `read_pay_band` as a provenance oracle without storing applicant data.
- An audit workflow can use `read_revision` to compare a current result with an immutable prior evidence snapshot.

## Consensus and safety

The leader and validator independently fetch the hash-bound HTTPS sources. The validator exact-compares employer domain, requisition ID, identity flag, classification hash, all three masks, pay minimum, pay maximum, pay basis and unresolved flag. Invalid or hostile evidence, malformed outputs, unavailable pages and identity mismatches fail closed. A correction must use a new evidence manifest and the previous accepted revisions remain queryable.

The official fixture uses a deterministic structured evidence anchor for the literal job number, classification code and common pay basis. When both hourly and annual values are present, the locked fixture explicitly selects the common basis in the order `ANNUAL`, `MONTHLY`, `HOURLY`; no annualization or currency conversion is performed.

## Verified Studionet evidence

The complete E2E matrix E2E-00 through E2E-18 was executed on the contract above. The hash-bound, per-scenario evidence is public in [`verification/e2e-matrix.json`](verification/e2e-matrix.json). Successful consensus assessment E2E-10 finalized with Explorer `SUCCESS` and returned `matched_mask=9`, `mismatch_mask=16`, `missing_mask=6`, `pay_min=5861440`, `pay_max=8087040`, `pay_basis=ANNUAL`, `result=MISMATCH`, revision `1`. Corrected reassessment E2E-16 finalized with consensus and produced revision `2` with the same verified vector. The wrong-requisition counterexample E2E-12 finalized with `INSUFFICIENT_PUBLIC_EVIDENCE`, matched/mismatch masks `0/0`, and missing mask `31`.

Key transaction evidence:

- E2E-10 assessment: [`0x5fa30667e4a6c7ce21c7d2d71f5a618a7931e04ddd577cf38c4ad2581b9d2d7e`](https://explorer-studio.genlayer.com/tx/0x5fa30667e4a6c7ce21c7d2d71f5a618a7931e04ddd577cf38c4ad2581b9d2d7e)
- E2E-12 wrong-requisition assessment: [`0x0de28fa9fa2d4c542d6938c8960655a5a658a9f2401761b6e4b2a371fd49eaff`](https://explorer-studio.genlayer.com/tx/0x0de28fa9fa2d4c542d6938c8960655a5a658a9f2401761b6e4b2a371fd49eaff)
- E2E-16 corrected reassessment: [`0xd14f8cad91b73d539eef73e24535d7ccfe67cf543aa167a62003c36b1e72dd8b`](https://explorer-studio.genlayer.com/tx/0xd14f8cad91b73d539eef73e24535d7ccfe67cf543aa167a62003c36b1e72dd8b)
- E2E-18 failed correction preservation: [`0x0daba281bc197b8c202320d4e77ac5f8518f31ea32ec27f6d96ada3ec2a1fd01`](https://explorer-studio.genlayer.com/tx/0x0daba281bc197b8c202320d4e77ac5f8518f31ea32ec27f6d96ada3ec2a1fd01)

The fixture inputs and exact hashes are in [`samples/e2e_fixture.json`](samples/e2e_fixture.json). The public matrix records the exact transaction/readback evidence needed to verify the deployment without local files.

## Consensus engineering lessons

- Bind source content before nondeterministic execution; a URL alone is not an evidence identity.
- Put every consequential value, including exact identities, in the validator comparison vector.
- Prefer explicit basis selection when a public schedule lists equivalent hourly, monthly and annual bands.
- Treat disagreement, malformed output, prompt injection and unavailable evidence as safe unresolved outcomes.
- Store immutable accepted revisions so corrections never erase the prior audit state.

## Limitations

The contract evaluates public publication consistency, not legal compliance or applicant outcomes. It depends on public pages remaining available and on an operator supplying correct canonical/raw SHA-256 evidence hashes. It supports one employer domain and one declared currency context per posting, uses unsigned integer minor units, and deliberately excludes pay conversion.

## Run locally

```text
py -m pip install -r requirements.txt
```

On PowerShell, run the linter with UTF-8 output enabled:

```powershell
$env:PYTHONIOENCODING='utf-8'; genvm-lint check contracts/job_posting_classification_consistency_registry.py
```

On a POSIX shell:

```sh
PYTHONIOENCODING=utf-8 genvm-lint check contracts/job_posting_classification_consistency_registry.py
```

Then run:

```text
pytest -q tests/test_job_posting_classification_consistency_registry.py
py -m pip check
```

No frontend, backend, wallet integration or value-transfer component is required.

## Repository structure

```text
contracts/job_posting_classification_consistency_registry.py
tests/test_job_posting_classification_consistency_registry.py
samples/e2e_fixture.json
verification/e2e-matrix.json
README.md
requirements.txt
LICENSE
.gitignore
```

## License

MIT. See [`LICENSE`](LICENSE).
