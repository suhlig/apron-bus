---
name: apron-bus
description: Use when `fly` fails with "apron-bus: Error - could not find flyX.Y.Z in $PATH", when setting up or fixing the `fly` -> `apron-bus` symlink in ~/bin, or when a Concourse target needs a fly version that is not installed.
---

# apron-bus: install a missing fly version

`apron-bus` is symlinked as `~/bin/fly`. It asks the Concourse target which fly version the server requires and runs the binary `~/bin/flyX.Y.Z`. It never downloads binaries, so each required version has to be installed by hand.

## 1. Find the required version

The error names it, e.g. `could not find fly8.3.4 in $PATH`. Installed versions: `ls -al ~/bin/fly*`.

## 2. Find the target's API URL

Read only the `api:` line of the target (e.g. `ce`) in `~/.flyrc`. Do not print the whole file, because it contains tokens.

## 3. Download, make executable, remove quarantine

Download from the server itself so that the version matches exactly (Apple Silicon shown):

```bash
curl -fL "<api-url>/api/v1/cli?arch=arm64&platform=darwin" -o ~/bin/fly<X.Y.Z>
chmod +x ~/bin/fly<X.Y.Z>
xattr -dr com.apple.quarantine ~/bin/fly<X.Y.Z>
~/bin/fly<X.Y.Z> --version   # must print X.Y.Z
```

If the printed version differs, the server is not at the version apron-bus reported; stop and tell the user.

## 4. Log in if needed

`not authorized. run the following to log in: fly8.3.4 -t ce login` is expected for a freshly installed version. Ask the user to run it, because it is interactive.

## Related: `fly` is not linked to apron-bus

The link is created by `~/.profile.d/apron-bus` (from the dotfiles repo, `common/.profile.d/apron-bus`):

```bash
if type apron-bus &> /dev/null && [ ! -e ~/bin/fly ]; then
  ln -s "$(command -v apron-bus)" ~/bin/fly
fi
```

Pitfall: the older `[ ! -L $(which fly) ]` failed in zsh with `[: too many arguments`. When `fly` is missing, zsh's `which` prints `fly not found`, which expands to several words. Use `command -v` and quote expansions.
