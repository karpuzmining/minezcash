# Contributing to MineZcash

Thanks for helping make Zcash mining accessible.

## Ground rules
- **Neutral and sourced.** Link the primary source (a pool's own docs, a ZIP, a manufacturer spec page). If you can't confirm something, mark it `[verify]` rather than guessing.
- **Listed, not endorsed.** No paid placements. If you have a relationship with a pool, vendor or host you're editing, disclose it in the PR.
- **No profit promises** and no price predictions.
- **Respectful.** Describe trade-offs. Don't disparage pools, projects or people.
- **Lawful.** Content is education about running mining hardware. Don't add content aimed at evading laws or regulations.
- **Never** post seed phrases, private keys, or anything that identifies another person.

## Adding or correcting a pool
1. Edit `data/pools.yaml`.
2. Set `checks.<field>: true` only for fields you confirmed on the pool's own page, and update `checked_on`.
3. In the PR description, add the URLs and the exact quotes you relied on.

## Guide content
Open an issue first for new chapters or large changes. Small fixes can go straight to a PR (site text lives in the `minezcash-site` repo).

## License
By contributing, you agree that your contributions are licensed under the MIT License (see LICENSE).
