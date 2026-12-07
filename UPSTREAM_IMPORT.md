# Upstream source import — F-CatOS

## Upstream

- Main source repository: https://github.com/alexmoondev/FurrOS
- Upstream default branch: `main`
- Upstream license: GPL-3.0 for the code, with separate licensing for artwork and other bundled assets.

## Important status

The upstream project currently states that ISO distribution is paused while maintainers review source availability and licenses. Its README specifically notes that the `linux-furros` kernel is rebuilt from CachyOS and that source publication and attribution are being corrected.

F-CatOS must not present itself as a completed fork until the full upstream source has actually been imported.

## Import requirements

1. Create a real GitHub fork of `alexmoondev/FurrOS`, or import the upstream Git history into this repository.
2. Preserve upstream commit history, GPL-3.0 license text, copyright notices and attribution.
3. Audit every package, kernel component, font, wallpaper and illustration separately.
4. Replace only assets that may legally be replaced. Do not copy upstream character art or branding into F-CatOS.
5. Keep source for modified GPL components available in accordance with their licenses.
6. Document changes from upstream and identify third-party projects such as CachyOS where applicable.

## Why the source tree is not copied by this commit

The connected GitHub write interface available for this session can create and update text files, but it does not provide a repository-fork/import operation or bulk binary/tree transfer. A network clone from the execution environment is also unavailable. Therefore this commit deliberately does not pretend that a few documentation files are the complete operating-system source.

## Local import commands

After creating a real fork or obtaining permission to push to the target repository, a maintainer can import the source and preserve history with:

```bash
git clone --mirror https://github.com/alexmoondev/FurrOS.git
cd FurrOS.git
git push --mirror https://github.com/mieson656-cell/F-CatOS.git
```

Only run the mirror push after confirming the destination is the intended repository and that its existing commits have been backed up. A mirror push can overwrite refs in the destination.

For a normal working checkout instead:

```bash
git clone https://github.com/alexmoondev/FurrOS.git F-CatOS
cd F-CatOS
git remote rename origin upstream
git remote add origin https://github.com/mieson656-cell/F-CatOS.git
```
