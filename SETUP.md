# adtbyte profile README

## Git Bonsai

This profile uses the official GitHub Marketplace action:
https://github.com/marketplace/actions/git-bonsai

The workflow uses `egorthinks/git-bonsai@v1`; its source code is not copied
into this repository.

### Generated files

The action commits these files into `output/`:

- `bonsai.svg`
- `bonsai.png`
- `bonsai.gif` — the wind-loop animation
- `bonsai-growth.gif` — the seed-to-tree growth animation

The README displays `output/bonsai-growth.gif`.

### Run it

The workflow runs when `README.md` or the workflow changes, once daily at
03:00 UTC, or manually from **Actions → Grow Git Bonsai → Run workflow**.

It uses the repository's default `GITHUB_TOKEN` and needs Actions to have
permission to write repository contents.
