# `apron-bus`

Takes you to your aircraft.

> Passengers will be transferred from the airport […] gate to the aircraft using an […] apron bus.
>
> https://en.wikipedia.org/wiki/apron_bus

`apron-bus` selects the `flyX.Y.Z` binary that matches the exact version the Concourse target server requires. It can be aliased as `fly` and transparently invokes the correct binary.

# Installation

```command
$ go install github.com/suhlig/apron-bus@latest
```

Link it as `fly` somewhere early in your `$PATH`, e.g. `ln -s "$(command -v apron-bus)" ~/bin/fly`.

# Installing fly versions

`apron-bus` does not download anything. If it reports `could not find flyX.Y.Z in $PATH`, fetch that version from the Concourse server itself (Apple Silicon shown), using the `api` URL of your target in `~/.flyrc`:

```command
$ curl -fL "<api-url>/api/v1/cli?arch=arm64&platform=darwin" -o ~/bin/flyX.Y.Z
$ chmod +x ~/bin/flyX.Y.Z
$ xattr -dr com.apple.quarantine ~/bin/flyX.Y.Z
$ ~/bin/flyX.Y.Z --version
```

A freshly installed version needs `flyX.Y.Z -t <target> login` once.

# Agent skill

[`skills/apron-bus/SKILL.md`](skills/apron-bus/SKILL.md) teaches coding agents how to fix the above. Install it globally with the [skills CLI](https://github.com/vercel-labs/skills):

```command
$ npx skills add suhlig/apron-bus --skill apron-bus -g
```

# Updating the Concourse dependency

`github.com/concourse/concourse` is not consumable via release tags: its `go.mod` has no `/vN` suffix, so Go ignores the `v5`–`v8` tags, and `go get -u` never moves the pseudo-version. Pin the commit of the release that matches your server instead:

```command
$ git ls-remote --tags https://github.com/concourse/concourse | grep 'refs/tags/vX.Y.Z$'
$ go get github.com/concourse/concourse@<commit>
$ go mod tidy && go test ./...
```
