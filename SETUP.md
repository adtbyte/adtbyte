# adtbyte profile README

## Git Bonsai

This repository uses the published GitHub Marketplace action:
https://github.com/marketplace/actions/git-bonsai

The workflow references the upstream action directly:

`egorthinks/git-bonsai@v1`

No copy of the action's source code is stored in this profile repository.

### Generated files

The action writes these files into `output/`:

- `bonsai.svg`
- `bonsai.png`
- `bonsai.gif`
- `bonsai-growth.gif`

The README displays `output/bonsai-growth.gif`.

### Run it

1. Push the repository contents to `adtbyte/adtbyte`.
2. Open **Actions → Grow Git Bonsai**.
3. Select **Run workflow** to generate the first bonsai.
4. The scheduled workflow runs daily at 03:00 UTC and commits generated assets.

The workflow uses the repository's `GITHUB_TOKEN` through the action's default
configuration and requires repository Actions permissions that allow write access.
