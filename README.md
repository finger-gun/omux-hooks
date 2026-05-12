# OpenMUX Hooks Registry

This repository is the official OpenMUX hook registry. It hosts small, installable hook packages that can be discovered and copied into a user's local OpenMUX configuration with the `omux` CLI.

OpenMUX is a terminal-first, hackable workspace for developers. The main project lives at:

https://github.com/finger-gun/omux

## How the registry works

The registry root contains `catalog.toml`. Each package entry points to an `omux-hook.toml` manifest in `hooks/<package-id>/`.

```text
catalog.toml
hooks/
  notify-on-failure/
    omux-hook.toml
    20-notify-on-failure
```

Users discover and install packages with:

```sh
omux hooks discover
omux hooks install <hook-id>
omux hooks update <hook-id>
omux hooks uninstall <hook-id>
```

For local testing against a clone of this repository:

```sh
omux hooks discover --registry file://$HOME/projects/omux-hooks
omux hooks install notify-on-failure --registry file://$HOME/projects/omux-hooks
```

Installing a package copies its files into `~/.omux/hooks/<hook-name>/`. OpenMUX never runs code from the registry during discovery or install; installed hook handlers run later as local executable files when matching OpenMUX events occur.

## Package format

`catalog.toml` lists available packages:

```toml
schema = 1

[packages.notify-on-failure]
kind = "hook"
name = "Notify on failure"
description = "Raises an OpenMUX notification when a command exits nonzero."
version = "0.1.0"
path = "hooks/notify-on-failure/omux-hook.toml"
tags = ["notifications", "command"]
```

Each package manifest describes the hook and files to install:

```toml
schema = 1
id = "notify-on-failure"
name = "Notify on failure"
description = "Raises an OpenMUX notification when a command exits nonzero."
version = "0.1.0"
license = "Apache-2.0"
kind = "hook"

[hook]
name = "command-failed"
category = "command"

[files.handler]
source = "20-notify-on-failure"
target = "20-notify-on-failure"
executable = true
```

Hook handlers can be Bash, TypeScript, native binaries, or any other executable format with an appropriate shebang. Handlers receive one JSON invocation on stdin and can call the public `omux` CLI to interact with OpenMUX.

## Current examples

The initial packages mirror the copy-pasteable hook examples from the OpenMUX documentation:

| Package | Hook | What it does |
| --- | --- | --- |
| `bootstrap-git-workspace` | `workspace-opened` | Creates a read-only starter layout for Git workspaces. |
| `notify-on-failure` | `command-failed` | Raises an OpenMUX notification when a command exits nonzero. |
| `terminal-command-finished-helpers` | `terminal-command-finished` | Notifies on long commands and marks pane status after command completion. |
| `remember-recent-directory` | `terminal-cwd-changed` | Maintains `~/.omux/recent-directories` from live pane directory changes. |
| `open-resolved-path` | `terminal-text-activated` | Opens Command-clicked local paths in a configurable macOS editor app. |

## Trust model

Hooks are executable local code. Review package contents before installing packages from any registry you do not control. OpenMUX prints the package source, version, and target paths before installation.
