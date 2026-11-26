# data/

`pools.yaml` is the source of truth for the pool directory on minezcash.org.

- **Listed, not endorsed.** Order: pools that don't require accounts or KYC first, then account-required pools, then solo.
- `account_required`, `shielded_payouts`, `scheme`, `fee`, `min_payout_zec`, `stratum`, `regions`, `tor_friendly`, `share_snapshot`.
- `checks.<field>: true` means confirmed on the pool's own page on `checked_on`. `false` shows as `[verify]` on the site.
- `share_snapshot` is a dated snapshot, not live data.
- To propose a change, open a PR with a link to the pool's own documentation (see CONTRIBUTING.md).
