# Canton Stablecoin — a compliance-aware tokenization system in Daml

A production-shaped stablecoin issuance system for Canton Network (SDK 3.5.1, `dpm` tooling), built by composing canonical Canton patterns rather than porting an ERC-20 mental model.

## Why this looks nothing like an ERC-20

On Ethereum, a stablecoin is a public mapping anyone can read and a `transfer` anyone can call. On Canton, **authorization is the design surface**:

- A `Holding` is signed by **both** issuer and owner. The issuer cannot vaporize customer funds; the holder cannot destroy the issuer's liability record. There is no `onlyOwner` modifier — the ledger itself rejects unilateral archival.
- Transfers are **not unilateral pushes**. A transfer creates an in-flight `TransferInstruction` that the recipient must accept — and acceptance requires presenting a live `KycApproval` token, verified by the ledger, not by an off-chain API.
- The regulator supervises by **being an observer**, not by receiving reports. Every mint, burn, freeze, and unfreeze leaves an immutable `AuditEvent` visible to them.

## Architecture

Three-layer sharded design (config / hot state / records):

| Layer | Template | Mutability | Role |
|---|---|---|---|
| Config | `IssuerConfig` | Immutable | Symbol, cap, regulator — never conflicts |
| Hot state | `SupplyState` | Archive-and-recreate | Aggregate total only; single serialization point |
| Records | `Holding` | Sharded per position | Source of truth for funds |

Supporting contracts: `AccountProposal`/`Account` (propose-accept onboarding; the dual-signatory Account is the authority hub for mint and burn), `TransferInstruction` (propose-accept settlement with Accept + Reject + Withdraw), `KycApproval` (authorization token), `AuditEvent` (observable event).

## The two authorization tricks worth understanding

**Minting without a round-trip.** `Account` is signed by issuer *and* owner. `Account_Credit` (controller: issuer) can therefore create a dual-signatory `Holding` in its consequences, because a choice's consequences are authorized by its actors **plus the signatories of the contract it was exercised on**. The propose-accept handshake happens once, at onboarding — not on every mint.

**Transfer settlement.** `Holding_Transfer` runs with issuer + sender authority in scope, so it can create a `TransferInstruction` signed by both. When the recipient exercises `Accept`, their authority (actor) joins issuer + sender (instruction signatories) — exactly covering the new Holding's signatories `{issuer, recipient}`. Authority is never assumed to be transitive; every create's signatories are covered by its parent transaction.

## Financial correctness invariants

- **Delta conservation:** `Account_Credit` and `Account_Burn` adjust `SupplyState` and create/archive the corresponding `Holding` with the *same amount, in the same choice*. A bug becomes a ledger rejection, not silent drift.
- **Value conservation in flight:** `Holding_Transfer` splits a holding into instruction + change that sum exactly to the original. All three exits from an instruction (Accept / Reject / Withdraw) recreate the full amount. No path mints or destroys units.
- **Structural invariants via `ensure`:** amounts strictly positive, cap positive, sender ≠ recipient — rejected before anything lands on the ledger.
- **Cap enforcement inside the write:** `SupplyState_Adjust` fetches the config and asserts `0 ≤ newTotal ≤ cap` in the same transaction that rewrites the total.

## Freeze (regulatory action)

Locking state-change variant: `locker == owner` means unlocked. `Holding_Freeze` sets `locker = issuer`; both `Holding_Transfer` and `Account_Burn` assert the holding is unlocked. Each freeze/unfreeze emits an `AuditEvent`.

## Project layout

```
canton-stablecoin/
├── multi-package.yaml
├── stablecoin/                 # production package — NO daml-script
│   ├── daml.yaml
│   └── daml/Stablecoin/{Types,Compliance,Core}.daml
└── stablecoin-tests/           # test package — daml-script isolated here
    ├── daml.yaml
    └── daml/StablecoinTests.daml
```

## Build and test

```bash
dpm build --all     # builds production DAR, then tests against it
dpm test            # runs all four Daml Script suites
dpm studio          # VS Code with inline script runner
```

Test coverage: `fullLifecycle` (mint → split transfer → KYC accept → burn → regulator audit count), `refundPaths` (Reject and Withdraw both refund in full), `freezeLifecycle` (freeze blocks transfer *and* burn, unfreeze restores), and `authorizationBoundaries` — a `submitMustFail` for every boundary: non-issuer mint, over-cap mint, unilateral archive by either signatory, spending someone else's holding, overspend, un-KYC'd acceptance, wrong-recipient acceptance, and acceptance after KYC revocation.

## Deliberate scope choices

- **No contract keys.** Everything threads `ContractId`s explicitly, so the package runs on PV 34 or PV 35 unchanged. Adding keys later means `--target=2.3` and a version bump (key definitions can't be added to an already-deployed template — plan for it).
- **Account existence is the mint-side KYC.** The issuer only opens accounts it has approved; the `KycApproval` token gates *receiving transfers*, which is the path involving parties the issuer didn't just onboard.
- **Next step for interop:** implement Token Standard V2 (CIP-0056) interface instances on `Holding` and a registry template, pulling the Splice DARs in via `data-dependencies`.
