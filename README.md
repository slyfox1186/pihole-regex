# Pi-hole® v6+ FTLDNS: Advanced Filter Collection

This collection combines subscribed blocklists with exact and regular expression filters for [Pi-hole](https://pi-hole.net/). The included scripts manage the lists and can set up Unbound as a local recursive DNS resolver.

## December 14, 2026 update

The default adlists went from 32 to 13. The ones removed were out of date, already covered by HaGeZi's lists, or blocking sites people use. Run `adlist.py` with no options to switch over: it removes the old subscriptions and keeps any you added yourself.

The general `analytics` and `stats` block rules are gone because they caught ordinary websites, and four Paramount+ blocks were removed because one of them stops video from loading in Firefox. Run `pi.py -a` to get these changes.

HaGeZi's Dynamic DNS list is no longer included because it breaks remote access through DuckDNS, No-IP, ASUS routers and similar services. If you do not use any of those and want the extra protection, add this address under Lists in Pi-hole:

```text
https://hagezi-mirror.dnsbunker.org/adblock/dyndns.txt
```

See the [reasons for each change](docs/domain-notes-sources.md#2026-12-14), [how to update the filters](#regex-and-exact-lists) or the [change history](docs/domain-notes-sources.md#change-history).

## Filter Lists Overview

| Filter list         | Access link                                                                                     |
|---------------------|-------------------------------------------------------------------------------------------------|
| Adlists             | [View](https://raw.githubusercontent.com/slyfox1186/pihole-regex/main/domains/adlists.txt)       |
| Exact Whitelist     | [View](https://raw.githubusercontent.com/slyfox1186/pihole-regex/main/domains/exact-whitelist.sql) |
| Exact Blacklist     | [View](https://raw.githubusercontent.com/slyfox1186/pihole-regex/main/domains/exact-blacklist.sql) |
| RegEx Whitelist     | [View](https://raw.githubusercontent.com/slyfox1186/pihole-regex/main/domains/regex-whitelist.sql) |
| RegEx Blacklist     | [View](https://raw.githubusercontent.com/slyfox1186/pihole-regex/main/domains/regex-blacklist.sql) |

Each entry's description says what the domain is and what it does. The sources behind every description are listed in [docs/domain-notes-sources.md](docs/domain-notes-sources.md).

## Getting Started
### Compatibility
This collection is built and tested for Pi-hole (FTLDNS) version 6 or newer. Several adlists use the Adblock format (`||example.com^`), which needs FTL v5.22 or newer.

### Scripts
| Script | What it does |
|--------|--------------|
| [`pi.py`](#regex-and-exact-lists) | Adds, updates, removes and searches the RegEx and Exact lists in Pi-hole, and backs up Pi-hole's database |
| [`adlist.py`](#adlists) | Adds, removes and turns off or on this collection's adlists |
| [`unbound.py`](#recursive-dns-with-unbound-optional) | Installs unbound as Pi-hole's own recursive DNS resolver, or removes it completely (Debian-based systems only) |
| [`pihole_admin.py`](#advanced-pi-hole-database-administrator) | Optional toolkit for Pi-hole's databases: statistics, backups, cleanup and reports |

### Remote Management Tools
For managing your Pi-hole remotely, consider using one of the following SSH clients:

- **[OpenSSH](https://www.openssh.com/)** - A secure shell for remote management.
- **[PuTTY](https://www.putty.org/)** - A popular SSH and telnet client for Windows.
- **[Termius](https://termius.com/)** - An SSH client for Android, iOS, and desktop systems.

### Requirements
Run every Python script in this repository with `sudo` or from a root shell. This also applies to `--help` and the list linter.

All scripts require **Python 3.11 or newer**. Check the interpreter used by `sudo` with `sudo python3 --version`. If it is older, use the path to an installed Python 3.11 or newer in the commands below.

Only `pihole_admin.py` uses optional third-party packages. The other scripts use the standard library.

### Recursive DNS with unbound (optional)
Pi-hole normally passes the lookups it does not block to an outside DNS provider. If you would rather not depend on one, Pi-hole can use its own recursive resolver, unbound, running on the same machine. Pi-hole's official guide walks through the setup and how to test it: [Pi-hole documentation: unbound](https://docs.pi-hole.net/guides/dns/unbound/).

`unbound.py` follows that guide for you, step by step, and can remove unbound completely again later.

It works only on Debian-based systems: Debian, Ubuntu, Raspberry Pi OS, Armbian and other systems built on Debian. It was tested on Debian 13 and Ubuntu 24.04. It also needs Pi-hole v6 installed on the machine itself (the Pi-hole Docker image is not supported), systemd, and a network that lets the machine reach the internet's root DNS servers on port 53 over UDP and TCP. On any other operating system it changes nothing and exits with code 1.

```bash
curl -LSso unbound.py https://raw.githubusercontent.com/slyfox1186/pihole-regex/main/scripts/unbound.py
sudo python3 unbound.py              # menu: install, remove or status
sudo python3 unbound.py --install    # install unbound and point Pi-hole at it
sudo python3 unbound.py --status     # show the setup and run the guide's checks
sudo python3 unbound.py --remove     # remove unbound and put everything back
sudo python3 unbound.py --help       # every option
```

Add `--dry-run` to run the checks and see the plan without changing anything, and `--yes` to skip the questions.

When you install, the script:

1. Checks that the root DNS servers answer directly (the guide's UDP, TCP and identity tests). If your internet provider or router changes DNS traffic, it stops before changing anything.
2. Writes the guide's settings to `/etc/unbound/unbound.conf.d/pi-hole.conf`, so unbound listens on 127.0.0.1 port 5335, and installs unbound with apt.
3. Applies the guide's fix for Debian's resolvconf and raises `net.core.rmem_max` for the guide's `so-rcvbuf` setting, but only where needed.
4. Starts unbound and runs the guide's DNSSEC checks.
5. Only then points Pi-hole at `127.0.0.1#5335`, and checks that Pi-hole really sends its lookups there.

If a step fails or you press Ctrl+C, the changes are undone, starting with Pi-hole's DNS servers. The script does not install over an unbound you set up yourself; it tells you and stops.

When you remove, the script moves Pi-hole back to the DNS servers it used before (or the ones you name with `--upstream 9.9.9.9,149.112.112.112`) and proves that Pi-hole resolves names with unbound stopped. Only then does it remove unbound and the packages it installed, and put back every setting it changed. If the new servers do not work, Pi-hole stays on unbound and nothing is removed. It can also remove an unbound you set up yourself; then it removes only the unbound package and the guide's `pi-hole.conf`.

If something cannot be undone safely, the script leaves unbound installed, keeps its record of changes in `/var/lib/pihole-unbound/`, and tells you what it could not do and how to fix it; running `--remove` again finishes the job.

Exit codes: 0 done, 1 error or unsupported system, 2 bad option, 130 cancelled.

### RegEx and Exact Lists
Download and run `pi.py`. With no options it opens a menu:

```bash
curl -LSso pi.py https://raw.githubusercontent.com/slyfox1186/pihole-regex/main/scripts/pi.py
sudo python3 pi.py
```

Every menu task is also a command-line option:

```bash
sudo python3 pi.py -a              # add or update all four lists
sudo python3 pi.py -a exact-deny   # only the exact denylist
sudo python3 pi.py -r rd -n        # preview removing the regex denylist entries
sudo python3 pi.py -s netflix      # search the lists in Pi-hole
sudo python3 pi.py -b              # back up Pi-hole's database
sudo python3 pi.py --help          # every option
```

For `--add`, `--remove` and `--list`, omit the selection or use `all` alone to select all four lists. Quote shell variables. An empty quoted selection stops the command, while an unquoted empty variable can turn a removal into a request to remove everything managed by the script.

`--restore FILE` replaces an existing Pi-hole gravity database. It saves a safety copy before replacing the contents. It cannot recreate a missing database.

### Adlists
With no options, `adlist.py` adds missing subscriptions and removes retired ones that it manages. Use `-a` to keep retired subscriptions.

```bash
curl -LSso adlist.py https://raw.githubusercontent.com/slyfox1186/pihole-regex/main/scripts/adlist.py
sudo python3 adlist.py
```

To see, remove or switch off individual adlists:

```bash
sudo python3 adlist.py --list         # every adlist with its number and status
sudo python3 adlist.py -a             # add missing lists; keep retired lists
sudo python3 adlist.py -r 4,7         # remove adlists 4 and 7
sudo python3 adlist.py -r             # remove all managed adlists (asks first)
sudo python3 adlist.py --remove-all   # remove all of them (asks first)
sudo python3 adlist.py -d 12          # turn adlist 12 off but keep it
sudo python3 adlist.py -d             # turn all managed adlists off
sudo python3 adlist.py -e all         # turn all managed adlists back on
sudo python3 adlist.py --help         # every option
```

For `--add`, `--remove`, `--enable` and `--disable`, omit the items or pass `all` by itself (case-insensitive) to select all applicable lists. Adding selects the repository's lists; the other actions select only installed lists managed by this script, including retired lists. Numbers and URLs still select individual lists. Quote shell variables used as selections: `-r "$ITEMS"` rejects an empty value, while `-r $ITEMS` with an empty variable means remove all. `--yes` skips the removal confirmation.

`pi.py` and `adlist.py` only change entries they manage, which are tagged in their comment. Entries you added with a comment of your own are never touched. Older versions of `pi.py` left some comments empty, so `pi.py` also takes over an entry that has no comment and matches one of the repository's domains. Add `--dry-run` to any change to see it first.

## Advanced: Pi-hole Database Administrator
`scripts/pihole_admin.py` is an optional power-user toolkit for managing the Pi-hole databases directly (statistics, backups, optimization, removal of duplicate entries, query analysis, and reporting).

When you combine `--backup DIR` with other actions, the backup runs first. If it fails, the command stops before modifying either database. The blocklist counts in `--stats` and `--report` exclude disabled subscriptions and subscribed allowlists.

Install its dependencies (or run `pip install -r requirements.txt` for everything):
```bash
pip install tabulate                   # result tables
pip install matplotlib pandas seaborn  # --report, --analyze-query-trends charts
pip install rapidfuzz tld              # --find-similar, --categorize-domains
```
Each package is loaded only when a command needs it, so `--help`, `--stats`, `--backup`, and `--optimize` work with none of them installed. `--help` lists which options need which package.

```bash
sudo python3 scripts/pihole_admin.py --stats
sudo python3 scripts/pihole_admin.py --report
sudo python3 scripts/pihole_admin.py --help     # full list of commands
```

`--check-updates` compares the installed Core, Web and FTL versions with the latest releases (Pi-hole v5.14 or newer). When an update is available on a non-Docker installation, it offers to run `pihole -up` and then checks the installed versions.

Exit codes: 0 done, 1 something failed, 2 bad option, 130 cancelled.

## Checking Your Changes to the Filter Lists
If you edit any of the four `.sql` lists in `domains/`, run `scripts/lint_domain_lists.py` before you add them to Pi-hole or share them. You do not need it to install or update the published lists, and `pi.py` and `adlist.py` never run it. It only reads the lists; it changes nothing in your files or in Pi-hole.

```bash
sudo python3 scripts/lint_domain_lists.py                # run from the repository root
sudo python3 scripts/lint_domain_lists.py --verbose      # also list the intended exceptions
sudo python3 scripts/lint_domain_lists.py --check-tlds   # also check top-level domains against IANA's list (downloads it)
```

Findings about an entry name its file and line number. The script sorts what it finds into three groups:

- Errors include missing or empty lists, invalid UTF-8, hidden control characters, invalid or uppercase hostnames, and malformed regex entries. Separate each pattern from its comment with ` -- `. When `pihole-FTL` is installed, the linter checks regexes with Pi-hole's own engine. Without it, the script rejects unsupported syntax such as lookahead and lookbehind.
- Warnings include duplicate entries, suspicious regex escapes or dots, a domain on both exact lists, an allow regex matching an exact block, and a regex on both lists.
- Intended exceptions: a domain on the exact allowlist that a block regex also matches. This is how one service is let through a broad block rule, so it is not a problem.

The checks of regexes against the exact lists need `pcre2grep` (`sudo apt install pcre2-utils`). Without it they are skipped with a warning.

Fix every error. Look at each warning, since some are deliberate.

Exit codes: 0 no problems found, 1 warnings only (or the `--check-tlds` download failed), 2 errors or bad option.
