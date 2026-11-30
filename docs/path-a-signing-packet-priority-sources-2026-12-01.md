# PIP Path A Signing Packet — Priority Source Candidate

**Prepared:** 2026-12-01  
**Purpose:** Sign and promote the frozen priority-source candidate. This document contains public metadata only. It contains no private key and no signature.

## Exact candidate staged on this branch

- Repository: `26pritamance4/prokolpo-data`
- Branch: `release/priority-source-data-2026-12-01`
- File to become the production dataset: `schemes.json`
- Base ref for approval binding: `refs/heads/main`
- Exact candidate source: `candidates/schemes-priority-source-verification-2026-12-01.json`
- Git blob SHA (staged `schemes.json`): `6c8f3b1982c5b9681880f42cb843fdc0e409f089`
- SHA-256 of exact UTF-8 file bytes: `b4331edf69aab032f29f61942e0b6b8b1676583cf3ee383e3af2a9a875f5c156`
- Byte length: `204888`
- Scheme record count: `38`
- Source entries: `113`
- Verification counts: `30 verified`, `8 needs_review`
- Trusted public-key ID pinned in `.github/workflows/pip-path-a-fidelity-gate.yml`: `9efed76d286866ae`

The SHA-256 implementation used to calculate the value was checked against the standard SHA-256 test vector for `abc`. The staged root `schemes.json` has the same Git blob SHA as the candidate file, confirming byte-identical content at the Git blob level.

## Approval fields required by `scripts/pip_path_a_approval.py`

Use these values when creating the signed approval message:

| Field | Value |
|---|---|
| `repo` | `26pritamance4/prokolpo-data` |
| `ref` | `refs/heads/main` |
| `path` | `schemes.json` |
| `sha256` | `b4331edf69aab032f29f61942e0b6b8b1676583cf3ee383e3af2a9a875f5c156` |
| `bytes` | `204888` |
| `records` | `38` |
| `generation` | `1` |
| `run_id` | **Operator-supplied PIP/manual run identifier** |
| `approved_at` | **UTC timestamp at the actual time the operator signs**, format `YYYY-MM-DDTHH:MM:SSZ` |
| `key_id` | `9efed76d286866ae` |

Main currently has no `approved/approval.txt`, so the fidelity workflow reads the published base generation as 0. The first approved promotion must therefore use generation 1.

Do not copy an old timestamp into `approved_at`: the verifier enforces a 30-day approval freshness window.

## Required operator actions

1. Confirm the candidate is final. Any change to `schemes.json` after signing invalidates the SHA-256 and requires a new approval.
2. Run the established PIP Path A operator signing tool in the trusted environment holding the private key. The private key must remain outside this repository and must not be pasted into ChatGPT.
3. Create the exact signed message in `approved/approval.txt` using the field order and values above, filling in the actual `run_id` and signing-time `approved_at`.
4. Sign the exact approval message bytes using the configured Ed25519 private key and write the base64 signature to `approved/approval.sig`.
5. Verify locally using the pinned public key and trusted verifier before opening the PR.
6. Add `schemes.json`, `approved/approval.txt`, and `approved/approval.sig` to this same release branch.
7. Open the production PR to `main`. The trusted `PIP Path A Fidelity Gate` must pass before merge.

## Manual checks still useful before signing

Automated web access is not equivalent to an ordinary Android user journey. The latest source review found:
- Social Registry is still referenced by the West Bengal scheme page as the online Annapurna route; automated fetch times out. The Social Security portal is indexed with applicant-status tracking and downloadable forms.
- The Ministry of Rural Development's Awaas+ SOP confirms self-survey and assisted-survey routes; `pmayg.nic.in` is the referenced download route, but the web tool received 502.
- Hooghly Mohsin College's 23-Nov-2026 notice confirms `nspwb.wbmdfc.org` for Aikyashree 2026–27; its notice's college hard-copy submission window ended 30-Nov-2026. The public portal returned 403 to automated access, and a direct current-cycle WBMDFC notice remains outstanding.

Keep these records marked `needs_review` until normal user access/current official confirmation is obtained. The candidate already reflects that caution.

## Safety boundary

No signature is included or generated in this packet. Do not bypass the fidelity workflow, fabricate approval artifacts, change the pinned public key, or merge a failed gate.
