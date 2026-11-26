# Research notes and sources (from the minezcash.org mockup research, Nov 2026)

## Style reference
- z.cash homepage (curl). Elementor globals: accent #F3B724, primary #000, secondary #271219, text #141529, warm greys #F3F1EF/#E3DED7/#797576. Fonts are Inter (uppercase 700 headings) and DM Serif Display. The mockup uses its own hexagon "Z" mark, not the Zcash logo files.

## Protocol
- Equihash (200,9): equihash.com, Bitmain spec pages.
- NU7 activated at mainnet height 3,543,405 (Nov 5–6 2026). 25s blocks (ZIP 218); per-block subsidy /3 and halving interval x3, so ZEC/day is unchanged. NSM: 60% of fees go to a reserve and 40% to miners (ZIP 235); reissuance from block 8,939,664 (ZIP 237). Sources: zfnd.org/zebra-7-0-0-release, theblock.co 2026-11-06, zips.tools/zip/218, zips.z.cash/zip-0259.
- Subsidy: 1.5625 ZEC per 75s block after the Nov 2024 halving, /3 = 0.520833 ZEC per 25s block (formula MaxBlockSubsidy/(6*2^halving) = 12.5/24). Derived from the ZIP 218 formula, not read off an explorer. About 1,800 ZEC/day.
- Funding (ZIP 1016, NU6.1 at block 3,146,400, Nov 24 2025): 80% miners, 8% ZCG, 12% Coinholder-Controlled Fund. The lockbox (78,750 ZEC) went to a 2-of-3 multisig (ZF, ECC, Shielded Labs). The model runs until the 3rd halving. An Oct 2026 draft ZIP to redirect the 8% ZCG stream to the NSM is under discussion. Sources: z.cash/upgrade/nu6-1, zips.z.cash/zip-1016, zechub.wiki/zcash-tech/nu6-1.
- NU6.3 / Ironwood (ZIP 258, mainnet height 3,428,143): coinbase MUST NOT contain Orchard actions, and no new value may enter Orchard. Orchard-receiver payments go to Ironwood (ZIP 326). Source: zips.z.cash/zip-0258, zip-0326.
- Shielded coinbase: ZIP 213 (Heartwood, 2020), zodl.com/mine-to-shielded-coinbase (100-block maturity applies to transparent coinbase).
- Crosslink (hybrid PoW/PoS, Shielded Labs): feature-net testing; mainnet activation TBD. Sources: shieldedlabs.net/roadmap, /crosslink-incentivized-feature-nets.

## Hardware (manufacturer: support.bitmain.com Z15 Pro and Z15 series pages; others via equihash.com/asics)
- Z15 Pro 840 kSol/s, 2,780 W, 3.31 J/kSol, 200–240 V, 75 dBA, 0–40 °C, Jun 2023.
- Z15 420 / 1,510 W / 3.6; Z15j 320 / 1,510; Z15e 200 / 1,510; Z11 135 / 1,418 / 10.5; A9++ 140 / 1,550.
- Z15K 525 and 565 kSol/s at 2,483 W are MARKET-REPORTED (equihash.com), not Bitmain specs.
- Bitmain's next-gen ZEC miner ("Z17" is an unofficial name) is unconfirmed (millionminer.com, fortitudemining.com).

## Pools: equihash.com/pools, miningboard.com snapshot (pool shares are a snapshot and shown as [live] on the page)
- ViaBTC PPS+/PPLNS 2–4%, min 0.001; F2Pool PPS/PPS+ 3%, 0.1, zec.f2pool.com:3357 (f2pool.io guide); Luxor FPPS 3%, zec.global.luxor.tech:700 (luxor.tech); AntPool 0–3%; 2Miners PPLNS 1%, solo 1.5%, zec.2miners.com:1010 / us-zec / asia-zec (zec.2miners.com/help); Kryptex 1.5–3%; Mining-Dutch 1%; Foundry is large but institutional, so it was left out.
- Zec Mining Pool (zecminingpool.com): PPS 0.1%, shielded coinbase, u1 payouts, pool.zecminingpool.com:3334. Small, newer pool; vet it before endorsing.

## Wallets
- Zashi was renamed Zodl (ZODL, the former ECC team, Feb–Mar 2026): zodl.com. Ywallet is deprecated for Zcash after Ironwood, and Zkool is its successor (zcashwatch.com/blog/ywallet-to-zkool). Best-wallet roundup: zecwallet.at (Oct 2026).

## Calculator example defaults (Nov 25 2026 ~4:45 PM ET)
- ZEC $765 (CoinGecko API), network 36.9 GSol/s 24h (Blockchair API), height 3,612,047.
- Note: equihash.com showed a much lower Z15 Pro gross ($9.03/day), which conflicts with the formula estimate (~$25 gross). Possibly stale data. The calculator is formula-based; validate it against a live calculator before publishing.

## BlockOps
- blockopsmining.com ZEC profitability page (Aug 2026) mentions "five owner-operated Arkansas sites at $0.08/kWh, passed through at cost". The page leaves this as placeholders for Ryan or BlockOps to confirm.

---
## Revision 2 (Nov 25 2026, ~5:30 PM ET): account-free pool mining
Pool signup and payout checks for the directory (pools that don't require accounts or KYC).

### Pool signup and payout checks (each pool's own pages, fetched this session)
- **Zec Mining Pool** (zecminingpool.com): "No account, no sign-up. Your address is your login." "Blocks are mined directly to a shielded coinbase. Give us a unified address and your payouts arrive shielded." PPS 0.1%, hourly payouts, min 0.01 ZEC, stratum pool.zecminingpool.com:3334 (ASIC port). Page figures dated Oct 22 2026. => ACCOUNT-FREE + SHIELDED: VERIFIED.
- **Sluicey** (sluicey.xyz, /docs): "Your address is the account." "Payouts are shielded coinbase only (ZIP-213 / Ironwood). Register a Unified Address with an Orchard receiver… transparent t1 workers are not paid." Email is optional and only for alerts ("never replaces your Unified Address"). TIDES accounting, non-custodial (miners are paid in the coinbase), stratum sluicey.xyz:3333. Fee of 0.75% comes from equihash.com only [verify on Sluicey's fee page]. "Register" binds a UA, not an account with email. => ACCOUNT-FREE + SHIELDED: VERIFIED. Newer pool with a short track record.
- **2Miners** (2miners.com/zec-mining-pool, zec.2miners.com/help): "No registration needed." Worker = YOUR_WALLET_ADDRESS. PPLNS 1%, solo 1.5%, min 0.1 ZEC, payouts every 2h, SSL ports 11010/11111. Docs example is a t1 address; third-party guides (miningreturns.com, shieldzec.com) say transparent-only. Shielded/u1 support => [verify], shown as "t1 payouts".
- **Kryptex** (pool.kryptex.com/zec): "Wallet format: wallet/worker or username/worker". A username (account) is only needed for BTC/USDT payouts. PPS+ 3%, SOLO 1.5%, min 0.025 ZEC, zec-us.kryptex.network:7042 plus 7 other regions. Shielded => [verify].
- **Grand Pool** (grandpool.io/pools/zcash): "Wallet address and worker… WALLET.WORKER", no signup step in the guide. PPLNS 0%, SOLO 0%, min 0.01 / max 10 ZEC, fr/kz/us.grandpool.io:2050. Shielded => [verify].
- **F2Pool** (f2pool.io guide): "Sign up for an f2pool account", username = account.worker, register a payout address. ACCOUNT required (verified).
- **Luxor** (luxor.tech/mining/coins/zec): setup goes through "signing into our mining dashboard". ACCOUNT (verified from page wording).
- **Mining-Dutch** (mining-dutch.nl/pools/zcash.php): Login/Sign Up; payout threshold is set "on your Wallets page". ACCOUNT. Fees: D-PPS 1.5%, PROP/PPLNS 1%, SOLO 0.5%, withdrawal 0.001 ZEC. (Its page shows a reward of 0.41666668 ZEC = 80% of 0.520833, which matches our post-NU7 math.)
- **CoolMine** (ZEC+WEC merged mining): "Create or sign in to your CoolMine account. Save your ZEC receiving address." ACCOUNT. 24h hold on changed addresses.
- **TrustPool**: signup with email and password (trustpool.cc). Left out of the table.
- **ViaBTC, AntPool**: account sites (ViaBTC shows Log In / Sign up; the ZEC page 404'd for curl, and AntPool's page is JS-only). Shown as "Account [verify]". KYC tier not checked.
- **molepool (solo, 2%)**: page didn't load for curl. Left out.
- **Tor/VPN friendliness**: not verified for any pool. Marked [verify per pool].
- **Pool share snapshot** (equihash.com/pools, Nov 25 2026): ViaBTC 29.3%, Foundry 23.4%, F2Pool 14.1%, Luxor 12.2%, AntPool 5.3%, sluicey 4.8%, 2Miners 4.0%, ZP 2.0%, Kryptex 0.8%. Foundry is institutional, so it appears only in the decentralization bar.
