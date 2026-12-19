# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`gitm` is a single Bash script (`src/gitm`) that iterates over a user-maintained list of git repositories and runs a git status command in each one, one after the other with no pauses; its `compose` command builds that list by searching for repos. There is no build system, test suite, or linter configured.

## Running

```
bash src/gitm localstatus      # or ls  → runs `git status` plus a list of all local branches vs their upstream (`local_status`)
bash src/gitm remotestatus     # or rs  → runs `git remote show <remote>` for every remote of each repo (`remote_status`; "No remote configured." is not an error)
bash src/gitm compose <path>   # appends every git repo found under <path> to ~/.gitmrepos
```

The legacy `--localstatus`/`-ls` and `--remotestatus`/`-rs` forms are still accepted. `help`/`-h`/`--help` prints usage to stdout and exits 0; a missing or unknown command prints usage to stderr and exits 1. All error messages go to stderr. Install is just copying `src/gitm` to a directory on `PATH` (e.g. `/usr/local/bin`) and making it executable.

The script always reads `~/.gitmrepos` (hardcoded in `CONFIGREPOS`, resolved against `$HOME`), not the repo's `src/.gitmrepos`, which is only a template. To test changes without touching your real config, run with a temporary `HOME`, e.g. `HOME=/tmp/x bash src/gitm ls` after creating `/tmp/x/.gitmrepos`.

## How the script works

- Option parsing is a single `case` on `$1` that sets `MODE` and `CMD` (a command as a bash array); the per-repo loop runs it as `"${CMD[@]}"`, no `eval`. `compose` is handled in the same `case` and exits before the config-file check and the loop. Adding a new command means adding a `case` branch (keep the dash-less form as the primary one), updating `usage()`, and updating the Usage section of `README.md`.
- `compose` finds repos with `find <path> -name .git -prune` (so submodules/worktrees with a `.git` file are included, bare repos are not), resolves paths with `pwd -P`, names each repo after its folder (spaces and a leading `#` become `_`), skips paths already in the config (commented entries included), and makes sure the file ends with a newline before appending.
- Config format: one repo per line, `<name> <absolute-path>`, parsed with `read -r REPONAME REPOPATH`: the name can't contain spaces, the path is the rest of the line (spaces allowed). CRLF endings are stripped; empty lines and lines starting with `#` are skipped; a last line without trailing newline is still read.
- Each repo is entered with `pushd`/`popd`; a missing path, a non-existent directory, or a directory not inside any git repo is reported on stderr and skipped. A subfolder of a repo only gets a warning, then the command runs on the enclosing repo (`git rev-parse --show-toplevel`). Bare repos are accepted: `remotestatus` runs normally, `localstatus` prints a note and is skipped (not an error); `MODE` (`local`/`remote`) tells the two apart. Every error above, or a failing git command, increments `ERRORS`; the script exits 1 if any occurred, else 0. The command runs with `< /dev/null` because stdin of the `while read` loop is the config file — anything reading stdin inside the loop would consume config lines.
- `local_status` lists branches with `git for-each-ref` (`%(upstream:track,nobracket)`, so the output is not localized and needs no network; `:` is the field separator because it can't appear in ref names) and colors the state green/yellow only on a terminal.
- Each repo starts with `print_header` (rule above, name, path); `setup_header` sets the rule to the terminal width (80 when not a terminal), uses colors only on a terminal without `NO_COLOR`, and falls back to ASCII (`=`, `>`) outside UTF-8 locales.
- The screen is cleared once before the loop with `clear -x` (keeps the scrollback), and only if stdout is a terminal (`[[ -t 1 ]]`), so redirected output has no escape codes.

## Conventions

- Everything (comments, output, README) is in English.
