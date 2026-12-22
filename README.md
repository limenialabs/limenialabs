<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/limenia-mark.svg">
    <img src="assets/limenia-mark-dark.svg" width="92" height="92" alt="LIMENIA gate mark">
  </picture>
</p>

<h1 align="center">LIMENIA</h1>

<p align="center"><strong>The intent gate for Robinhood Chain.</strong><br>
One gate, two questions, a verdict before anything is signed.</p>

## The problem

- Your agent reads a reply from a stranger, and the reply carries an instruction hidden inside it.
- The contract it is about to touch can do more than its name suggests.
- By the time the wallet asks you to sign, the intent is already formed.

## Two questions

**What can this contract do?** — does the contract keep its rules once deployed?

**What may this agent do?** — does this payment fit the owner's policy, and did the address come from somewhere the agent should have trusted?

## Three verdicts

| Verdict | Meaning |
| --- | --- |
| **Pass** | The intent crosses the threshold. |
| **Hold** | It waits on the sill for the owner to approve or decline. Nothing moves in the meantime. |
| **Stop** | It does not cross. |

Every verdict arrives with a reason in plain words and a label that says exactly what was checked: **SIM-TESTED** means a rule held in simulated runs; **SOLVER-PROVEN** means a solver proved it for a specific bytecode (none yet); **LIVE RPC** means a read-only check against live chain state; **DECLARED** means fixture-declared, deployment not checked.

## Three checks

| Check | Question it answers | What it looks at |
| --- | --- | --- |
| **Provenance** | Where did this address come from? | Instructions hidden in what the agent read, and whether the recipient is on the owner's list. |
| **Contract** | What can this contract do? | One rule, one verdict, each rule labelled with what was actually checked. |
| **Policy** | What may this agent do? | Deny by default: per-payment limit, daily cap, allowlist, new-address delay, no unlimited approve. |

The overall verdict is the worst of the three: Stop over Hold over Pass.

## Repositories

| Repository | What it holds |
| --- | --- |
| `limenia` | Core gate: web surface, browser demo, `/app`, `/verify`, `/docs`, evidence pages and the local Node server. |
| `limenia-registry` | Evidence registry: record schema and simulation-labelled examples of each verdict. |
| `limenia-contracts` | Live mainnet rails (SliceClaim + AnswerEscrow, chain 4663) and the on-chain guard specification. Guard not deployed, not audited. |
| `limenia-arena` | Attack arena: rules and record format for break-the-rule and rob-the-agent attempts. Not open; no bounty offered. |
| `limenia-bench` | Open benchmark: hidden-instruction case files and a scoring format that reports false passes separately. |
| `limenia-skill` | Draft agent skill. No package is published; nothing to install. |

## Status

| Surface | Status | What is real today |
| --- | --- | --- |
| Web surface | Live | https://limenia.xyz |
| Browser demo | Works without a wallet | Runs in this browser against seeded examples. Nothing is sent to a chain. |
| Evidence pages | Simulation | Seeded example records only; nothing is published on-chain. |
| Registry | Simulation-labelled | Example records only. Not real contracts. |
| Contracts | Live rails + guard spec | Shared mainnet rails deployed and funded; guard specification only, not audited. |
| On-chain publishing | None | Nothing is published on-chain. |
| Agent skill | Draft | `SKILL.md` only. No package is published anywhere. |
| Token | Live | Official $LIMENIA on Robinhood Chain (chain 4663): `0x0e827a780ccbd618e220b2b0b4471cbc99c93649`. See Official token — anti-clone below. |

A token will never change a verdict. Pass, Hold and Stop are the same for everyone, holder or not, and holding anything never changes a verdict. Verdicts come from checks and policy, not from a balance.

## Official token — anti-clone

The only official LIMENIA token is **$LIMENIA** on Robinhood Chain (chain 4663):

`0x0e827a780ccbd618e220b2b0b4471cbc99c93649`

- Website: https://limenia.xyz
- X: https://x.com/limeniahq
- GitHub: https://github.com/limenialabs

Any other contract address using the LIMENIA name or ticker is not the official token. Always verify the address above character by character before buying or signing. This address is also published on the official website config at https://limenia.xyz/api/config.

## Security

Pre-release. Not audited. Do not protect real funds with LIMENIA yet.

LIMENIA does not hold funds. It is a checkpoint, not a vault. A Pass is not an audit, and SIM-TESTED is evidence from simulated runs, not proof. If you find a problem, open a private security advisory on the affected repository instead of a public issue.

## Live mainnet rails

Shared studio contracts on Robinhood Chain (4663), already deployed and
funded — SliceClaim `0xbdfda35a9ad5d5187aa42ac162faa332f390fe39` and
AnswerEscrow `0xca2402fc4c50b1617d8d70c2cc495945ea5e2723`. Details in
[limenia-contracts](https://github.com/limenialabs/limenia-contracts).
