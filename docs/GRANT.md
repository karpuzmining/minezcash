# Grant proposal: draft outline

> **Status:** DRAFT, not submitted. Primary target: **Zcash Community Grants (ZCG)**.
> Process (per Idea Bot, confirm against the current ZCG template): application filed as a GitHub issue plus a forum post, paid in ZEC per milestone, with monthly forum updates.
> Planned filing: **Mon Dec 7, 2026**, once minezcash.org is live with Chapter 1.
> `TODO(Idea Bot/Ryan): paste the final ZCG template headings here and map the sections below onto them.`

## 1. Summary

MineZcash is an open guide, open data and an open-source home-mining reference build. Its goal is to show that Zcash can be mined from home, and that mining is a permissionless on-ramp into the Zcash economy and the foundation of its privacy stack.

## 2. Problem

> "Zcash has invested heavily in making the ownership and transfer of money private. We believe the next step is making the independent acquisition of that money more accessible."

- Information for home miners is scattered across pool sites, wallet guides, ZIPs and hardware spec pages. `TODO(verify): short landscape review of existing guides before submission.`
- Pool hashrate is concentrated. On Nov 25, 2026, three pools reported about two-thirds of pool hashrate (equihash.com snapshot; see RESEARCH-NOTES.md). Idea Bot's figure that "ViaBTC mines ~32% of blocks" is `[source needed]`; our own snapshot showed 29.3% of *pool-reported hashrate*.
- Few miners receive rewards shielded. Idea Bot's figure that "~5.5% of blocks pay a shielded coinbase" is `[source needed]`.

## 3. Solution

- **minezcash.org**: an 8-chapter guide for home miners, a neutral pool directory (pools that don't require accounts or KYC listed first, shielded-payout support shown, listed not endorsed), a solo-mining guide, hardware comparison and a transparent calculator.
- **An educational reference build**: a Z15K set up at home with proper electrical work and ducted cooling, documented end to end. The miner is a teaching tool that demonstrates home setup and management. It isn't a request for "a miner for us". Its mining revenue helps cover hosting and ongoing video production. Revenue isn't guaranteed and will fall at the 2028 halving.
- **A public repository** with the parts list, duct drawings and MIT-licensed configs.
- **Video and social**: long-form videos and shorts that walk through the build. X and Instagram posts point people to the guide.

## 4. Deliverables (6 months)

| Deliverable | Total |
| --- | --- |
| minezcash.org plus the 8-chapter mining guide | 8 chapters |
| Long-form YouTube videos | 6 |
| YouTube shorts | 12 |
| Public repo: parts list, duct drawings, MIT-licensed configs | 1 |
| Posts pointing to the guide (X / Instagram) | 24 / 24 |

## 5. Milestones (ZEC paid per milestone)

| Milestone | Due | Guide | Long-form | Shorts | X posts | IG posts | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| M1 | Jan 31, 2027 | ~1/3 (Ch. 1–3) | 2 | 4 | 8 | 8 | Build complete; parts list and first drawings |
| M2 | Mar 31, 2027 | ~1/3 (Ch. 4–6) | 2 | 4 | 8 | 8 | Configs published; directory automation |
| M3 | Jun 30, 2027 | ~1/3 (Ch. 7–8) | 2 | 4 | 8 | 8 | Final drawings; final report |

Monthly progress updates on the Zcash Community Forum throughout.

## 6. Budget (startup costs)

| Item | Amount (USD) | Notes |
| --- | --- | --- |
| Antminer Z15K | $5,900 | `TODO: attach vendor quote` |
| Inline fan and ductwork | ~$900 | `TODO: attach parts list / quotes` |
| Licensed electrician and 240 V circuit | ~$1,100 | `TODO: attach quote` |
| Salary | $0 | Content and maintenance are volunteered |
| **Total ask** | **$7,900** | Paid in ZEC per milestone. `TODO: confirm how the hardware cost is split across milestones, since it's an upfront cost` |

Ongoing hosting and video costs are expected to be helped by the reference miner's revenue. Idea Bot estimates a Z15K nets ~$175–290/month `[source needed]`. That isn't guaranteed: it moves with ZEC price, network hashrate and power cost, and the 2028 halving cuts it.

## 7. Team

- **Ryan Blass (@karpuzmining)**: project lead. Home-mining YouTuber and developer (`TODO(Ryan): confirm the "35 years as a developer" wording`). Prior open-source mining work: Mujina firmware with Mining Dev, and the Hashboard app. `TODO: links, GitHub, prior grants if any.`
- `TODO: additional contributors or reviewers (technical review of the guide, editing)`

## 8. Commitments and risks

- Maintenance for **24 months**. Pool data re-verified every milestone and after network upgrades.
- **Stop-or-sell plan:** `TODO(Ryan/Idea Bot): wording for what happens to the hardware and funds if the project ends.`
- **Protocol risk, stated neutrally:** Crosslink (hybrid PoW/PoS) is proposed and not activated. Idea Bot reports it would change the miner share from 80% to 40% `[source needed]`. Our research confirms only that it's in feature-net testing with mainnet activation TBD. The guide will be updated as decisions are made.
- **Neutrality:** no paid placements. Any affiliate relationship is disclosed (`TODO(Ryan): BlockOps relationship, disclose if paid`).

## 9. Follow-on (separate application)

- **Zcash coinholder-directed grants program** (retroactive, pays after the work): **Zakura Umbrel solo-mining app**, ~$17.8k, Q1 2027. `TODO(Idea Bot): framing, itemized budget.`

## 10. Related work

Zakura node and the Umbrel solo-mining app (infrastructure follow-on) · ZecPass / Passport Prime signer (related work only) · Mujina firmware and the Hashboard app (credibility) · the Karpuz Mining YouTube channel. `TODO(Ryan): links`

## 11. Open questions before filing

- [ ] Final ZCG template sections and the KYC/payment requirements *for the grantee* (grantee identity requirements apply to Ryan, not to miners)
- [ ] Hardware ownership after the grant, and the stop-or-sell wording
- [ ] Guide text license (MIT vs CC BY 4.0)
- [ ] Sources for the figures marked `[source needed]`
