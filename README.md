# tshx

A `kubectx`-style context switcher for [Teleport](https://goteleport.com/) (`tsh`).

[![asciicast](https://asciinema.org/a/0tIjxbNR6aTaBjba.svg)](https://asciinema.org/a/0tIjxbNR6aTaBjba)

## Purpose

Teleport stores each cluster you've logged into as a profile file in
`~/.tsh/<proxy-domain>.yaml`, and tracks which one is active in
`~/.tsh/current-profile` (a plain text file containing the domain name).

`tshx` lets you switch between these cluster profiles the same way
`kubectx` lets you switch between Kubernetes contexts: pick one from a
list with the arrow keys and hit Enter, and `tshx` updates
`current-profile` for you.

## Install

**Homebrew:**

```
brew install vtrenton/tap/tshx
```

**Nix:**

Run only (no install):

```
nix run github:vtrenton/tshx
```

Install into your profile:

```
nix profile add github:vtrenton/tshx
```

**Go:**
```
go install github.com/vtrenton/tshx@latest
```

## Build from source

Requires Go.

```
make build      # builds ./tshx
make install    # go install . onto your $PATH
```

`tshx --version` prints the running version.

## Usage

Run with no arguments to open an interactive picker. Use the up/down
arrow keys to choose a cluster (the current one is pre-selected and
marked `(current)`), then press Enter to switch:

```
tshx
```

Switch directly to a named cluster without the picker:

```
tshx <proxy-domain>
```

Switch back to the previously active cluster:

```
tshx -
```

### Environment variables

- `TELEPORT_HOME` — the Teleport config directory, used in place of `~/.tsh`.
  This is the same variable `tsh` reads, so both tools look in the same place.

`tsh` gives `TELEPORT_PROXY` and `TELEPORT_CLUSTER` precedence over
`current-profile`, so a switch made by `tshx` has no effect in a shell where
either is set. `tshx` prints a warning when it detects this; `unset` them to
let `tshx` take control again.

## License

[MIT](LICENSE)
