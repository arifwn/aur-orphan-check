# aur-orphan-check

A read-only pre-upgrade audit for Arch Linux AUR packages. It flags installed
and incoming AUR packages that are exposed to the "orphan takeover" malware
vector, before your AUR helper builds anything.

## Why

AUR packages are owned by their maintainer. When a package is orphaned (no
maintainer) anyone can adopt it, and when a package is deleted its name can be
re-registered by anyone. In both cases the next `yay -Syu` or `paru -Syu`
may pull and build a PKGBUILD written by a stranger, with no prompt that
anything changed hands.

This script checks for that exposure so you can review it before upgrading.

## What it checks

For every installed foreign package (`pacman -Qm`, excluding `*-debug`):

| Flag | Meaning |
|---|---|
| **ORPHANED** | Still on AUR but has no maintainer. Anyone can adopt it. |
| **VANISHED** | Installed, but no longer on AUR. The name can be re-registered. |
| **DROPPED** | Installed from an official repo that has since dropped it, and not on AUR. AUR helpers treat it as foreign, so whoever registers the name on AUR becomes its upgrade source. |
| Formerly official, now from AUR | Informational: installed from an official repo, now provided by an AUR package of the same name with a pending upgrade. This run replaces the signed repo build with an AUR build. |

Repo-installed packages are told apart from local AUR builds by
`Validated By: Signature` in `pacman -Qi` (makepkg builds show `None`).

For every installed AUR package with a pending upgrade, it walks the build
dependencies (`depends`, `makedepends`, `checkdepends`) recursively and finds
anything that would be newly fetched from AUR:

| Flag | Meaning |
|---|---|
| **NEW DEP ORPHANED** | A new AUR dependency that has no maintainer. |
| **NEW DEP UNRESOLVED** | Not installed, not in the repos, and no AUR package by that name. |
| New AUR deps (maintained) | Informational: new AUR packages that would be built, with their maintainer. |
| Repo version not yet available | Informational: a repo package exists but not at the pinned version. Not an AUR risk, but the build may fail. |

Repo dependencies are resolved against a freshly synced private copy of the
pacman sync databases (the same approach as `checkupdates`), so a stale
`/var/lib/pacman/sync` does not make newer versioned deps look unresolvable.
The system database is never modified.

## Requirements

- `bash`, `python3` (standard library only)
- `pacman`, `pacman-conf`, `vercmp`
- `fakeroot` (recommended, for the fresh sync DB; without it the system DB is used and a warning is printed)
- Network access to `https://aur.archlinux.org/rpc/v5/info`

## Install

```sh
install -Dm755 aur-orphan-check ~/bin/aur-orphan-check
```

Any directory on your `PATH` works.

## Usage

```sh
aur-orphan-check
```

Exit codes:

- `0` clean
- `1` exposure found (orphaned, vanished, dropped, new orphaned dep, or unresolved dep)
- `2` error (missing tool, AUR RPC failure)

Example output:

```
== DROPPED from official repos, not on AUR (name can be registered) ==
  libwpe  (packaged by Jan Alexander Steffens (heftig) <heftig@archlinux.org>)
  wpebackend-fdo  (packaged by Jan Alexander Steffens (heftig) <heftig@archlinux.org>)
== New AUR deps that would be built (maintained) ==
  lib32-portaudio [nikooozzz]  (needed by lib32-openal)

queried=67 maintained=65 orphaned=0 vanished=0 dropped=2 moved_to_aur=0 pending=15 new_deps=1 new_orphaned=0 unresolved=0
```

## Run it automatically before upgrades

A zsh wrapper that runs the check before any `yay` system upgrade
(bare `yay`, `-S...u...`, or `--sysupgrade`) and asks before continuing if
anything was flagged. Add it to `~/.zshrc`:

```zsh
yay() {
  local _upg=0 a
  if (( $# == 0 )); then
    _upg=1                       # bare `yay` defaults to -Syu
  else
    for a in "$@"; do
      case "$a" in
        -S*u*|--sysupgrade) _upg=1 ;;
      esac
    done
  fi
  if (( _upg )) && [[ -x "$HOME/bin/aur-orphan-check" ]]; then
    print -P "%F{cyan}::%f Pre-upgrade AUR orphan/vanish check..."
    if ! "$HOME/bin/aur-orphan-check"; then
      print -P "%F{yellow}::%f Exposure flagged above."
      if ! read -q "?Continue with yay anyway? [y/N] "; then
        print; return 1
      fi
      print
    fi
  fi
  command yay "$@"
}
```

The same pattern works for `paru`.

## Handling findings

- **Vanished, dropped or orphaned, and nothing needs it:** check with
  `pacman -Qi <pkg>` (`Required By`) and remove it with `pacman -Rns`.
- **Vanished but still needed:** the package may have moved to the official
  repos under the same or a new name, or been replaced. Look it up before
  reinstalling from AUR.
- **Orphaned but needed:** read the PKGBUILD and its history on AUR before
  every upgrade, or adopt the package yourself.
- **Long chain of new AUR deps:** trace who pulls it in with `pacman -Qi`.
  Often a single orphaned dependency at the top can be removed instead.

## Safety

The script only reads local pacman state and makes outbound GET requests to
the AUR RPC. It installs, removes, and modifies nothing on the system.
