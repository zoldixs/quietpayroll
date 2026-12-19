# QuietPayroll

Private team payroll on BNB Chain, explained by doing.

QuietPayroll lets a small team run a private payroll and see, side by side, exactly what the public, each employee, and an auditor can and cannot see — powered by AnomaPay's shielded pool model.

Honest limits, up front: the payroll data is synthetic, no real funds move, and this is not a live shielded transfer or full anonymity — it models AnomaPay's documented shielded-pool visibility so the privacy trade-offs can be seen and understood.

Built for the BNB Chain Privacy Hackathon, AnomaPay track "Onchain Privacy Made Easy" ($10,000 pool; submission deadline 15 Jan 2027 23:59 UTC).

![QuietPayroll app](app-screenshot.png)

## Run it

Static site, no build step, no backend, no login:

```sh
cd app && python3 -m http.server 8000
# open http://localhost:8000
```

Or open `app/index.html` directly — it is a single self-contained file.

## What you can do

1. **Payroll builder (employer view)** — edit a synthetic team (names, roles, USDT amounts on BNB Smart Chain) and run "Shield & pay": Mint → shielded Transfers → optional Burn, with a step timeline. Default payroll totals 9,400 USDT; every number stays consistent across views (payroll total = sum of payslips = simulated pool delta).
2. **Three lenses, same payroll**
   - *Public explorer:* pool total and activity at the shield/unshield edges — no salaries, no employee linkage inside the pool.
   - *Employee:* only their own payslip; coworkers' amounts are not visible.
   - *Auditor (selective disclosure):* a scoped receipt the employer chooses to share — totals plus selected payslips, not the rest. This is a UX prototype of disclosure, not a cryptographic proof.
3. **Public vs shielded comparison** — the same payroll as plain ERC-20 transfers, where every salary, address, and timing is exposed.
4. **Privacy checklist** — honest limits before you shield, each item tagged "Anoma docs" or "our guidance".

## What is real, what is simulated

- **Simulated:** the entire payroll flow, with synthetic team data. No real funds move, no transactions are sent, no custody, no fake transaction hashes presented as real.
- **Modelled on AnomaPay documentation:** shielded pool visibility (pool total public; sender, amount, and receiver hidden inside), edge visibility at shield/unshield via Permit2 forwarder contracts, proving-service metadata visibility without the ability to steal funds (the authority key stays with the user), and ~20 seconds of proof generation per resource pair (the simulation is sped up and labelled as such).
- **Not claimed:** "fully anonymous", and no live shielded transfer. Privacy here means salaries and employee linkage stay inside the pool — with the documented limits above.
- **Integration status, honestly:** real shielded transfers via `@anomaorg/anoma-app-sdk` require Anoma Pay backend, indexer, and Envio endpoint credentials (contact Heliax, per Anoma's "Build a Simple App" prerequisites). We do not hold those credentials, so this entry is an interactive simulator of the AnomaPay model, with a mapped upgrade path to a real testnet mint/transfer if credentials are granted. We never fake a live transfer.
- **Service status note:** in November 2026 AnomaPay paused its RISC Zero verifier after external proof-system vulnerabilities were disclosed (RISC Zero advisories GHSA-q269-jqj2-29mg and GHSA-2hwm-f3w3-mqh4); user deposits were safe but temporarily inaccessible until the protocol adapter upgrade (V2, late November 2026). QuietPayroll does not depend on live AnomaPay service. We mention it because proof-system security is a dependency of any shielded product, and pause/migration design is part of the security model.

## Repository structure

```
app/index.html   Single self-contained static app (inline CSS/JS, no dependencies)
README.md        This file
LICENSE          MIT
.gitignore
```

No secrets, API keys, keyring material, or credentials are included in this repository.

## Disclosure

LLM-assisted project, as explicitly welcomed by the AnomaPay track brief ("Technical builds, LLM-assisted projects and non-code entries are welcome").

## Links

- AnomaPay introduction: https://docs.anoma.net/anoma-pay-introduction
- AnomaPay privacy guarantees: https://docs.anoma.net/anoma-pay-privacy-guarantees
- Hackathon: https://www.hackquest.io/hackathons/BNB-Privacy-Hackathon

## License

MIT
