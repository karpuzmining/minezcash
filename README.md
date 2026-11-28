# MineZcash

**Zcash mining can be done from home, and it is foundational to the Zcash privacy stack.**

MineZcash is an open, neutral, community project that teaches people how to mine Zcash (ZEC) at home. It covers hardware, power and cooling, pools that don't require accounts or KYC, solo mining on your own node, and how to receive rewards privately. The public face of the project is the guide site at **minezcash.org** (source in a separate repo, [`minezcash-site`](#related-repositories)).

## Why this exists

> "Zcash has invested heavily in making the ownership and transfer of money private. We believe the next step is making the independent acquisition of that money more accessible. Residential mining is not merely a means of securing the network or generating income; it is a permissionless on-ramp into the Zcash economy. Our goal is to provide the education, open-source software and infrastructure necessary to make that on-ramp accessible to everyone."
> — Ryan Blass (@karpuzmining)

- **Privacy starts with acquisition.** Shielded transactions hide sender, receiver and amount, but coins that first pass through an identity-linked purchase carry that history. Mining earns ZEC directly from the protocol, with no counterparty.
- **Home mining is possible, but the know-how is scattered.** Pool lists, wallet guides, protocol specs (ZIPs) and hardware specs all live in different places. When we started, we didn't find a single neutral guide for home miners that also covers private payouts. <!-- TODO(verify): confirm with a short landscape review before citing as fact in the grant -->
- **Decentralization.** A few pools report most of Zcash's pool hashrate (see [`docs/RESEARCH-NOTES.md`](docs/RESEARCH-NOTES.md)). More independent home miners, spread across more pools and solo nodes, make block production harder to censor.

## Scope

| Area | What it is |
| --- | --- |
| **Guide site** (minezcash.org) | An 8-chapter mining guide written for home miners first |
| **Pool directory** | Pools that don't require accounts or KYC are listed first, with shielded-payout support shown. Data lives in [`data/pools.yaml`](data/pools.yaml) with per-field verification flags |
| **Solo-mining guide** | Running your own full node (e.g. Zebra) and mining without a pool |
| **Calculator** | A transparent, formula-based revenue/cost estimator. Estimates only, never a promise of returns |
| **Hardware** | Equihash ASIC comparison, plus our own home-setup parts list, duct drawings and configs ([`hardware/`](hardware/), [`configs/`](configs/)) |
| **Video** | Long-form videos and shorts on YouTube that walk through the setup and point people to the guide |

Out of scope: running a pool, custody of anyone's funds, price or profit predictions, and shielded-coinbase mining software (a future goal enabled by related infrastructure work, see below).

## Principles

1. **Neutral.** Pools, wallets and hardware are *listed, not endorsed*. We don't take placement fees. Any affiliate relationship is disclosed next to the listing.
2. **Privacy-first.** Pools that don't require accounts or KYC and shielded payouts come first. Users are always told how to keep their own keys.
3. **Accurate and sourced.** Every number is sourced. Anything unconfirmed is marked `[verify]` until it's checked.
4. **No profit promises.** Mining revenue depends on ZEC price, network hashrate, power cost and protocol changes, and halvings reduce it.
5. **Lawful.** This is education about running mining hardware. Miners are responsible for following local law, including tax on mined coins.
6. **Open source.** Code, configs and guide text are MIT-licensed ([LICENSE](LICENSE)). If we later want the prose easier to reuse on its own, we can dual-license the writing as CC BY 4.0.

## Repository layout

```
minezcash/
├── README.md              # this file
├── LICENSE                # MIT
├── CONTRIBUTING.md        # how to add or correct pools, hardware, guide content
├── docs/
│   ├── MISSION.md         # mission and thesis
│   ├── ROADMAP.md         # phases and milestones
│   ├── GRANT.md           # draft Zcash Community Grants proposal
│   └── RESEARCH-NOTES.md  # sources behind the facts we use
├── data/
│   ├── README.md          # pools.yaml schema
│   └── pools.yaml         # pool directory seed (verified flags per field)
├── hardware/
│   ├── README.md
│   ├── parts-list.md      # placeholder: home Z15K setup parts list
│   └── duct-drawings/     # placeholder: inline fan + ductwork drawings
└── configs/
    └── README.md          # placeholder: MIT-licensed miner/pool/node configs
```

## Related repositories

- **[`minezcash-site`](https://github.com/karpuzmining/minezcash-site)**: source for [minezcash.org](https://minezcash.org). It keeps a copy of `data/pools.yaml` from this repo.

## Related work

- **Zakura node / Umbrel solo-mining app**: infrastructure follow-on, a one-click solo-mining app. Planned as a separate grant (see [`docs/ROADMAP.md`](docs/ROADMAP.md)). `TODO(Ryan): link`
- **ZecPass / Passport Prime signer**: related work only, not part of MineZcash. `TODO(Ryan): link`
- **Mujina firmware (with Mining Dev) and the Hashboard app**: Ryan's existing open-source mining work. `TODO(Ryan): links`
- **Karpuz Mining**: Ryan's home-mining YouTube channel and community. https://www.youtube.com/@karpuzmining

## Disclaimers

MineZcash is an independent community project. It is not affiliated with or endorsed by ZODL, the Electric Coin Company, Shielded Labs, Zcash Community Grants or Bootstrap. It is also **not affiliated with the @mineZcash account on X.** Nothing here is financial, tax or legal advice.
