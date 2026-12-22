# hejug

hejug is a troubleshooter for the shell's lookup order, identifying the program a name resolves to and the flaws in `$PATH`.

## Which python is this

Several installers each add a folder to the front, so whichever initialised last takes precedence. Upgrading then appears to do nothing. Standard lookup commands report the winner without explaining how it got there.

## Usage

```sh
hejug git
hejug --doctor --shell bash
hejug --trace ruby
```

A bare name shows all candidates, best first, with versions and link destinations.

## Doctor

- Entries that do not exist or are not directories.
- Directories listed twice.
- A blank segment, silently equivalent to `.`.
- World writable locations outranking system binaries.
- Relative paths.

A trailing colon is worth fixing quickly, since it allows a planted script in the working folder to be executed by name.

## Finding the culprit

The trace mode launches an instrumented shell and attributes every segment to the file and line that introduced it. This turns an afternoon of commenting out lines into one command. Because it runs your startup files, anything they do happens again, which the tool states before proceeding.

## Shell definitions

A binary on disk is irrelevant if the shell has an alias or function of the same name. hejug asks an interactive shell and reports those first, along with stale entries in the shell's command hash table. `hash -r` clears the latter.

## Cron and services

Scheduled jobs get a much shorter path than your terminal, which is why a script works by hand and fails at night. `--as cron` shows what would be found with that environment.

## Suggested fix

The doctor can print a cleaned value preserving the order of valid entries. It does not edit dotfiles, since the correct place for the change depends on your shell and habits.

## Process result

Clean gives zero, warnings one and an unresolved name two.

## Portability

It works with bash, zsh and fish on Linux and macOS. For fish, segments are treated as array items.

## Installing

Copy the single script to a directory that is, ideally, already on the path, or run it by its full location when the path itself is what you are repairing.

## Comparing machines

`--export` writes the ordered list of directories and the resolved version of common tools to a file, and `--compare` shows how another machine differs. This settles the usual argument about why something builds on one laptop only.

## Containers

Inside a container the path is set by the image and the entrypoint, not by your profile, and login files are often not read at all. hejug notes when it is running in one and skips advice about shell startup files.

## Slow segments

Very long lists with directories on network mounts slow every command that is not already cached. The doctor times each entry and names the slow ones.

## Windows

PowerShell and cmd follow other conventions that this program does not model.

## Spaces in names

Awkward folder names are quoted in the listing, leaving no doubt where one segment ends.
