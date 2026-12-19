# gitm

Git repository status check

`gitm` stands for *git master*.

Check the status of the local and remote git repositories listed in a configuration file, and build that list automatically.

## Install

Copy the gitm executable file into one of the directories in the PATH environment variable.

```
sudo cp src/gitm /usr/local/bin
```

Verify that the file has the correct execution rights
```
sudo chmod +x /usr/local/bin/gitm
```

### Install for the current user only (no sudo)

Copy the script into `~/.local/bin`:
```
mkdir -p ~/.local/bin
cp src/gitm ~/.local/bin
chmod +x ~/.local/bin/gitm
```

Many distributions already include `~/.local/bin` in the PATH. Check it with:
```
echo $PATH
```

If it is missing, add it to the PATH:

- bash: add `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc`
- zsh: add `export PATH="$HOME/.local/bin:$PATH"` to `~/.zshrc`
- fish: run `fish_add_path ~/.local/bin` once

Then open a new terminal.

## Configure

Copy the `src/.gitmrepos` template to your home directory, or let `compose` create `~/.gitmrepos` for you (see below).

Edit the file by inserting a git repo for each line with the following syntax
```
<nameoftherepowithoutspaces> <absolutepathoftherepo>
```

The name of the repo must be separated from the path of the repo by one or more spaces.

Paths may contain spaces; names may not. Commented lines (#) and empty lines are allowed.

Example:
```
TestRepo /home/user/TestRepo
#TestOldRepo /home/user/TestOldRepo
```

## Usage

```
gitm <command>

commands:
localstatus  | ls : Check the status of the local git repo (and of all its branches)
remotestatus | rs : Check the status of the remote git repos (all remotes)
compose <path>    : Add to ~/.gitmrepos all the git repos found under <path>
help | -h | --help : Show this help
```

The old forms `--localstatus`/`-ls` and `--remotestatus`/`-rs` still work.

`compose` searches `<path>` recursively and appends every git repo it finds to `~/.gitmrepos`, creating the file if it does not exist. The repo name is the name of its folder, with spaces (and a leading `#`) replaced by `_`. Repos already listed in the file, commented-out ones included, are not added again.

Example:
```
gitm compose ~/Git
```

For each repo `gitm` prints a header with its name and path, then its status, one repo after the other without pauses. On a terminal the header is colored; set `NO_COLOR=1` to disable colors. Problems are reported without stopping the run:

- a path that does not exist, or a folder that is not inside any git repo, is skipped and counted as an error;
- a subfolder of a repo prints a warning and shows the status of the enclosing repo;
- a bare repo is checked by `remotestatus` and skipped by `localstatus`.

`localstatus` shows `git status` for the checked out branch, then every local branch compared with its upstream:

```
Branches:
  dev     → origin/dev     ahead 2
* master  → origin/master  up to date
```

The possible states are `up to date`, `ahead N`, `behind N`, `ahead N, behind M`, `no upstream` and `upstream gone`. The comparison uses the data of the last `git fetch` and does not access the network: `remotestatus` checks the remote server.

`gitm` exits with 1 if any repo had errors, otherwise with 0.
