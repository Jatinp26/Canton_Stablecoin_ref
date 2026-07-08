# Canton Stablecoin

Reference Daml code for stablecoin issuance on Canton Network.

## Why this looks nothing like an ERC-20

On Ethereum, a stablecoin is a public mapping anyone can read and a `transfer` anyone can call. On Canton, **authorization is the design surface**:

- A `Holding` is signed by **both** issuer and owner so the issuer cannot vaporize customer funds, the holder cannot destroy the issuer's liability record. There is no `onlyOwner` modifier, the ledger itself rejects unilateral archival.
- Transfers are **not unilateral pushes** i.e. transfer creates an in-flight `TransferInstruction` that the recipient must accept and acceptance requires presenting a live `KycApproval` token, verified by the ledger, not by an off-chain API.
- The regulator supervises by **being an observer**, not by receiving reports. Every mint, burn, freeze, and unfreeze leaves an immutable `AuditEvent` visible to them.

## The two authorization tricks worth understanding

**Minting without a round-trip.** `Account` is signed by issuer *and* owner. `Account_Credit` (controller: issuer) can therefore create a dual signatory `Holding` in its consequences, because a choice's consequences are authorized by its actors **plus the signatories of the contract it was exercised on**. The propose-accept handshake happens once, at onboarding not on every mint.

**Transfer settlement.** `Holding_Transfer` runs with issuer + sender authority in scope, so it can create a `TransferInstruction` signed by both. When the recipient exercises `Accept`, their authority (actor) joins issuer + sender (instruction signatories) exactly covering the new Holding's signatories `{issuer, recipient}`. Authority is never assumed to be transitive i.e. every create's signatories are covered by its parent transaction.

## Build and test

```bash
dpm build 
dpm test 
dpm studio 
```

## Design

<img width="550" height="400" alt="stablecoin_transfer_authorization_flow" src="https://github.com/user-attachments/assets/70156f3a-2268-47f1-8d7d-7e160c15cee1" />

## Resources

- **Docs:** https://docs.canton.network
- **Technical Support:** https://forum.canton.network
- **Claude Code Daml Skill:** [canton-network-devs/CF-Daml-Skill](https://github.com/canton-network-devs/CF-Daml-Skill)
