# perch-terminal-bin

Arch Linux package for [Perch Terminal](https://www.perchai.app/) — the
Perch AI desktop app. It repackages the official prebuilt AppImage; nothing
is built from source.

Source: <https://github.com/zsh-ncursed/perch-terminal-aur>

## Install

```sh
git clone https://aur.archlinux.org/perch-terminal-bin.git
cd perch-terminal-bin
makepkg -si
```

Approved folders, chats and credentials live in the user's home directory
and are not touched by the package.

## What the package does

- downloads `linux-x64.AppImage` from
  `https://download.perchai.app/desktop/<version>/`;
- verifies it against the `sha512` published in the vendor's
  `latest-linux.yml`;
- extracts it to `/opt/perch-terminal` and normalizes the directory modes
  that `--appimage-extract` creates as `700`;
- installs `/usr/bin/perch-terminal`, a `.desktop` entry and the icon;
- sets `chrome-sandbox` to setuid `4755`, which is what Perch's sandbox
  needs instead of the AppArmor profile the Ubuntu `.deb` ships.

The AppImage is fetched when the package is **built** (on the user's machine
or in CI), not at install time: pacman packages must install offline.

## Updates

The app bundles `electron-updater`, but self-updating only works when it
runs from a real `.AppImage`. Here the app runs from `/opt`, so updates
arrive through pacman/AUR:

```sh
makepkg -si  # rebuild from this directory
```

## CI/CD

`.github/workflows/build.yml` builds and lints the package in an
`archlinux:latest` container on every push and pull request.

`.github/workflows/update-aur.yml` runs every 6 hours and on demand:

1. reads the vendor feed `latest-linux.yml`
   (`https://perchai.t3.tigrisfiles.io/desktop/updates/linux/`);
2. if `version` or `sha512` changed, updates `pkgver`, `pkgrel` and
   `sha512sums`;
3. regenerates `.SRCINFO`;
4. builds the package in a clean Arch container (so a broken package never
   reaches AUR);
5. commits to this repository and pushes `PKGBUILD` + `.SRCINFO` to AUR.

AUR stores recipes only. Users of the AUR package download the AppImage and
build the package locally. A prebuilt binary repository (`pacman -S`
without building) is a separate thing.

GitHub disables scheduled workflows after 60 days without repository
activity; re-enable the workflow or push a commit occasionally.

## One-time setup

1. Create an AUR account and add an SSH public key:
   <https://aur.archlinux.org/account/>
2. Use a passphrase-less deploy key (here: `aur_github_actions`); add its
   public half to the AUR account and the private half as the repository
   secret `AUR_SSH_PRIVATE_KEY` (Settings -> Secrets and variables ->
   Actions).
3. Settings -> Actions -> General -> Workflow permissions: **Read and
   write**.
4. Run the `update-aur` workflow once (Actions -> update-aur -> Run
   workflow).

No AUR web submission is needed: pushing to
`ssh://aur@aur.archlinux.org/perch-terminal-bin.git` creates the package if
it does not exist yet.

## Maintenance

- Packaging-only change: bump `pkgrel` manually.
- Set the `# Maintainer:` line in `PKGBUILD` to your name/email.
- Same upstream version but a new AppImage checksum (re-release): the
  update script bumps `pkgrel` automatically.
- New upstream version: `pkgver` is updated automatically and `pkgrel`
  resets to 1.
- Proprietary application: `license=('custom:Perch')`; the AppImage is
  redistributed as published by Perch AI. Check the vendor's terms.
