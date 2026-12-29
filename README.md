# aur-update

Keeps the AUR packages on an Arch Linux system up to date, and checks every
change for signs of malware before anything from it is run.

It is a single bash script built on `git`, `makepkg` and `pacman`. There is no
database of its own: each package is an ordinary git checkout of its AUR
repository in one folder, `~/aur` by default.

## What a run does

For each package in the AUR folder, `aur-update`

1. fetches the new commits from the AUR, without applying them;
2. runs the malware check on everything that changed since the commit you last
   accepted;
3. if nothing was flagged, or you approve what was flagged, moves the checkout
   forward, builds the package with `makepkg` and installs it with `pacman`;
4. lists at the end what was updated, what was already up to date, what you did
   not approve and what failed.

The order matters. Reading a PKGBUILD already executes it, so the check works
on the git history alone, and nothing from a commit you have not accepted is
sourced, built or installed.

## Installing

From the AUR, where the package is called
[aur-update-checked](https://aur.archlinux.org/packages/aur-update-checked).
(The plain name `aur-update` belonged to an older, unrelated package.) The
command it installs is `aur-update`.

```
git clone https://aur.archlinux.org/aur-update-checked.git ~/aur/aur-update-checked
cd ~/aur/aur-update-checked
makepkg -si
```

Cloning it into `~/aur` means it keeps itself up to date from then on.

## Using it

```
aur-update                  update every package in the AUR folder
aur-update zoom lyx         handle only these; clone the ones that are new
aur-update -f some-pkg-git  rebuild and reinstall even if it looks up to date
aur-update -d ~/other       use another AUR folder for this run
aur-update --help
```

To add a package, name it: `aur-update <package>` clones it into the AUR
folder, reviews the whole package and installs it. To stop updating one, delete
its folder (and remove the package with `pacman -R` if you no longer want it).

If you already keep AUR checkouts in a folder, point `AUR_DIR` at it. On the
first run each checkout, as it is, is taken as the trusted starting point, and
later changes are checked against it.

Run it as your normal user. `sudo` is used for `pacman -U`, and for pacman's
keyring if you turn on signing.

## The malware check

Findings come in two grades. **SUSPICIOUS** matches something malicious AUR
packages have actually done. **UNUSUAL** is a change that goes beyond a routine
version bump and deserves a glance. Each finding is shown with the lines that
caused it and an explanation in plain words of why it matters. You are then
asked whether to build anyway, with the full diff one key away. The default
answer is no, and without a terminal to ask on the answer is no too. A declined
package stays at its installed version and is asked about again next time.

It looks at the lines a change adds to the PKGBUILD, to `.install` scripts and
to the other text files in the package repository, for:

- a download piped straight into a shell or interpreter;
- network access of the recipe's own, outside `source=()`;
- encoded, obfuscated or `eval`ed commands, and long encoded blobs;
- control characters, escape sequences and invisible or direction-changing
  Unicode characters, which make a line look different from what it is;
- parts of reverse shells and crypto miners;
- access to SSH and GPG keys, browser profiles, wallets and password stores;
- ways of starting automatically: shell start-up files, cron, systemd, autostart;
- `sudo`, setuid bits, sudoers and polkit rules, new users, firewall, hosts
  file and certificate changes;
- changes to pacman's configuration, hooks or keyring, and to core programs;
- paste sites, file drops, webhooks, tunnels, URL shorteners, bare IP addresses;
- destructive commands;
- commands hidden in fields that should be plain text, such as `pkgver`;
- install scripts that call `npm`, `bun`, `pip` and the like, or run another
  script, as root;
- references to your home directory, inline scripts in other languages,
  switched-off certificate or checksum verification, plain `http://` sources.

It also compares the old and the new version of the package as a whole:

- build steps changed, not only version and checksums;
- sources downloaded from a location that was not used before;
- the same download address with a different checksum;
- more sources exempted from checksum verification;
- an install script added or changed;
- new dependencies on downloaders, or on packages that are in none of your
  pacman repositories;
- a different PGP key accepted for signed sources;
- a binary file in the package repository;
- commits by somebody who never committed to the package before;
- a change in what gets built without a change of version.

And it asks the AUR about the package: whether it is still listed, whether its
maintainer changed since you last accepted it, and, for a package you are
installing for the first time, how old it is and how many votes it has.

Whatever it shows you from a package (the flagged lines, the full diff, names
and versions) is printed as plain text: control characters and invisible
Unicode characters are replaced by `�` first, so a package cannot use escape
sequences to erase or rewrite what is reported about it.

What it remembers is kept inside each checkout's `.git` folder:
`aur-update-reviewed` holds the last commit you accepted and
`aur-update-maintainer` the maintainer at that time.

### What it cannot do

These are heuristics over the build recipe, and no guarantee.

- It cannot look inside the program a package downloads. A package whose
  upstream is malicious, or whose recipe is honest but downloads a poisoned
  release, passes.
- Patches are reported when they are added or changed, and not analysed.
- Somebody who studies the rules can write a malicious recipe that avoids them.
- A clean result means that nothing known to be bad was seen. It does not
  mean that the package is safe.

Reading the PKGBUILD yourself remains the real protection. The check is there
so that the changes that most need reading do not slip past.

## Configuration

Settings are read from `/etc/aur-update.conf` and then from
`~/.config/aur-update/aur-update.conf`, which is yours and wins. The file in
`/etc` explains each setting; copy it to start your own.

| Setting         | Default      | Meaning                                         |
|-----------------|--------------|-------------------------------------------------|
| `AUR_DIR`       | `$HOME/aur`  | the AUR folder                                  |
| `SIGN_KEY`      | empty        | GPG key to sign the packages you build with     |
| `POST_RUN_HOOK` | empty        | a program of your own to run after every run    |

### Signing

By default packages are not signed, which pacman accepts for locally built
packages unless you changed `LocalFileSigLevel` in `/etc/pacman.conf`.

With `SIGN_KEY` set to a key from your GPG keyring, every package is signed
after it is built. pacman only accepts signatures from keys trusted in its own
keyring, so when your key is not trusted there yet, `aur-update` copies its
public half into pacman's keyring and locally signs it (`pacman-key --add`,
`pacman-key --lsign-key`), using `sudo`. From then on pacman accepts any
package signed with that key, so only do this with a key you look after.

## Things to know

- `makepkg` and `pacman` are run with `--noconfirm`. The question that
  matters, whether to trust a change, has been asked before they start.
- `makepkg -s` installs missing dependencies from the official repositories. A
  dependency that is itself an AUR package has to be added like any other
  package, before the one that needs it: `aur-update the-dependency the-package`.
- A package is rebuilt when its PKGBUILD changes or when its version differs
  from the installed one. A `-git` package therefore does not follow its
  upstream by itself; use `aur-update -f <package>` when you want the newest
  commit.
- The package folders are managed: built packages of earlier versions and
  downloaded sources that the PKGBUILD no longer refers to are deleted from
  them. Files that belong to the AUR repository are not deleted.
- The exit status is 0 when everything went well, 1 when a package failed to
  update, and 2 when `aur-update` could not start.

## Licence

GPL-3.0-or-later; see [LICENSE](LICENSE).
