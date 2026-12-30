# Unprivileged fund-drain leads

Working notes. Goal: find a critical where a caller with no role, key or allowlist entry can take funds
that belong to someone else.

- Commit under review: `f8af997`
- Started: 2026-12-30 (UTC)
- Method: source reading only. **Nothing here has been tested.** No PoC, fork run or live call backs any entry
  unless the entry says so. Treat every entry as a hypothesis.
- Keep private until triaged (SECURITY.md asks for private reports).

## Attacker model

- In scope: any EOA or contract, any prover or settler where proving/settling is permissionless, any Bitcoin
  transaction author, a flash-loan user, a permissionless keeper/relayer.
- Not counted: ops multisig, CollateralEngine governance, trusted signers, broken SP1/Groth16/secp256k1.

## Status key

| Status | Meaning |
| --- | --- |
| OPEN | Plausible from the code read so far, needs a test or more tracing |
| WEAK | Something is off, but the drain path looks blocked or uneconomic |
| CLOSED | Traced to a check that stops it; kept so it is not re-investigated |

## Leads

| ID | Status | Target | One line |
| --- | --- | --- | --- |

<!-- entries are added below as they are found -->

## Coverage log

| Area | Read? | Notes |
| --- | --- | --- |
