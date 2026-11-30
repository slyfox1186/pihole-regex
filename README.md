# Pi-hole® v6+ FTLDNS: Advanced Filter Collection
- Maximize the efficiency of your Pi-hole setup with our extensive collection of Regular Expressions (RegEx) and Exact Match filters. Designed to block a broad range of domains effectively, our filters simplify your blocking strategy by minimizing the need for numerous individual entries. Additionally, this repository includes customizable Exact Match filters for precise domain blocking, tools to facilitate the easy management of Adlist Group entries, and a script that sets up unbound as Pi-hole's own recursive DNS resolver.

## Last updated on 11.29.2026

Added `chat.z.ai` to the exact allowlist for access to Z.ai chat.

## Updated on 11.22.2026:
We checked every entry in the RegEx and Exact lists against the adlists, and removed the ones the adlists already handle. Nothing new gets through, and your Pi-hole has a little less to load.

- Removed 9 Exact blocks that the adlists already block: eight Samsung TV hosts under `samsungcloudsolution.com` (including `vdterms.samsungcloudsolution.com`) and LinkedIn's `snap.licdn.com`.
- Shortened the RegEx block rule for the ViperSoftX malware. HaGeZi's lists already block 39 of its 50 domains, so the rule now lists only the other 11.
- Stopped allowing 5 tracking hosts that several adlists block (Akamai, Adobe and mParticle analytics, a Microsoft tracking host, and a widget host listed for Fox News). If one of them was holding up something you use, add it back to your own allowlist with `pihole allow <domain>`.
- Every other allow entry stays, including the ones no list blocks today. They protect services like Microsoft sign-in, Apple updates and Xbox Live in case a list starts blocking them later.

To get these changes, run `sudo python3 pi.py -a`. Entries you added yourself are never touched. The details for every change are in [docs/domain-notes-sources.md](docs/domain-notes-sources.md).

`pihole_admin.py` moved into the `scripts` folder with the other scripts. Run it as `sudo python3 scripts/pihole_admin.py`.

The [sources page](docs/domain-notes-sources.md) is easier to read: a contents list at the top, and one small table of evidence per entry.

## Updated on 11.21.2026:
This update makes the collection lighter and easier on your Pi-hole. Most of the work removes overlap: several lists and rules were already covered by HaGeZi Multi PRO, the main list in this collection. The core protection against ads, trackers, malware and phishing (HaGeZi Multi PRO, HaGeZi Threat Intelligence Feeds and the Firebog lists) stays in place.

- Gravity is about 3.5 million entries smaller. The HaGeZi DGA, Gambling, URL Shortener and Referral lists from the 11.14 update are no longer part of the default set. They are specialty lists that HaGeZi offers for specific needs, such as strict security or family filtering, and they make gravity updates much heavier on smaller devices. If you want any of them, you can add them yourself from [HaGeZi's page](https://github.com/hagezi/dns-blocklists).
- Removed the HaGeZi native LG webOS, Roku and TikTok lists and the FadeMind UncheckyAds list. HaGeZi Multi PRO already includes their domains, so this does not change what gets blocked.
- Removed Perflyst's Fire TV, Android tracking and Session Replay lists, which have not been updated since 2023 or earlier. HaGeZi Multi PRO covers most of their domains. Perflyst's Smart TV list stays.
- Tidied the RegEx and Exact blocklists. 54 entries were removed, most of them because the adlists already block them or because they no longer match any active domain. The general `count`, `pixel` and `mads` rules were also retired, since they sometimes caught ordinary websites.
- The Google allow rule no longer covers `dns.google.com`, so HaGeZi's encrypted DNS list can do its job.
- Updated the descriptions of several allow entries so they name the list that blocks each domain today. No allow entries were removed.

To get these changes, run `sudo python3 adlist.py` (it removes the lists that left the collection and offers to update gravity), then `sudo python3 pi.py -a`. Lists and entries you added yourself are never touched. The details and sources for every change are in [docs/domain-notes-sources.md](docs/domain-notes-sources.md).

## Updated on 11.14.2026:
Every entry now has a description that says what the domain is and what it does, backed by sources you can check in [docs/domain-notes-sources.md](docs/domain-notes-sources.md). While checking every entry we also fixed four rules:

- Twitch extensions work again. A blocked Twitch server turned out to be the one that loads every extension, not an ad server.
- The LG Channels app on LG TVs can start again. Two LG services it needs were blocked; LG's tracking services stay blocked.
- Removed the allow for `pagecdn.io`. That domain no longer hosts code libraries and now sends visitors somewhere else.
- Fixed a rule so Apple's Swift Playgrounds downloads are allowed.

To get these changes, run `sudo python3 pi.py -a`. It also updates the descriptions on entries it manages.

New: `unbound.py` sets up Pi-hole's own recursive DNS resolver for you, following Pi-hole's official guide, and can remove it completely. See [Recursive DNS with unbound](#recursive-dns-with-unbound-optional).

## Updated on 11.13.2026:
This update is a full review of every domain in these lists. Companies move their services to new servers over time, so an entry that was right when it was added can fall out of date. We checked each one against how things work today and brought the lists up to date:

- Retired six blocklists whose author stopped maintaining them. The other malware and scam lists stay in place.
- Tightened an allow rule so a group of websites linked to a 2024 attack on websites is now blocked.
- Now blocks more ad and tracking services, including a few that the other lists in this collection were not catching.
- Removed blocks that affected a Windows Update service, LG TV updates and apps, the LG ThinQ app, some smart home appliances, county property records and sports scores.
- Removed entries for websites that no longer exist and improved the entry descriptions.
- Removed three broad rules that blocked college student portals, Maryland's unemployment website and other sites whose names start with `banner`, `beacon` or `affiliate`.
- Stopped blocking Brazilian law firm websites (`.adv.br`), the Jamaica tax portal and CCleaner's update server.
- Now blocks Microsoft Office telemetry that an older allow entry let through.

To get these changes, download fresh copies of `pi.py` and `adlist.py` with the `curl` commands below, then run `sudo python3 pi.py -a` and `sudo python3 adlist.py`. The new `pi.py` also updates the descriptions on entries it manages.

## Updated on 11.12.2026:
- Full audit of all five lists. Four allowlist regexes that Pi-hole could never load (they used lookaheads, which Pi-hole's regex engine does not support) were removed or rewritten
- Removed blocks that broke real services: YouTube playback and embeds, the whole `.xyz` domain, catch-all rules for Amazon AWS load balancers and US API endpoints, Snapchat, Steam sign-in, Prime Video, Philips Hue setup, LG and Samsung TV cover art, sign-in and updates
- Removed allow rules that reopened ads, trackers and phishing (`accounts.` on any domain, the Microsoft catch-all, Yahoo and Algolia analytics)
- Adlists: added HaGeZi Multi PRO, replaced the retired URLhaus hostfile with its malware-filter mirror, and dropped lists that were stale, duplicated or made for AdGuard Home, including the Block List Project YouTube list, which blocked YouTube's video servers
- `pi.py` and `adlist.py` were rebuilt: an interactive menu, command-line options for every task, previews before any change, and color help (`--help`)
- `adlist.py` can now remove one, several or all of its adlists, and turn them off or on
- Neither script needs any pip packages anymore

## Quick Links
- **[Pi-hole Official Website](https://pi-hole.net/)** - Your starting point for Pi-hole setup and documentation.

## Filter Lists Overview
Our expertly curated filter lists are tailored to bolster your Pi-hole's domain blocking capabilities. Each list is focused on eliminating specific types of unwanted content, offering a more refined and efficient filtering approach:

| Script Name         | Access Link                                                                                     |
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

`pi.py`, `adlist.py` and `unbound.py` need only Python 3.9 or newer, which Pi-hole's supported systems already have. There is nothing to install with pip.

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

### Adlists
Download and run `adlist.py`. With no options it adds every adlist Pi-hole is missing:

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

For `--add`, `--remove`, `--enable` and `--disable`, omit the items or pass
`all` by itself (case-insensitive) to select all applicable lists. Adding selects
the repository's lists; the other actions select only installed lists managed by
this script, including retired lists. Numbers and URLs still select individual
lists. Quote shell variables used as selections: `-r "$ITEMS"` rejects an empty
value, while `-r $ITEMS` with an empty variable means remove all. `--yes` skips
the removal confirmation.

`pi.py` and `adlist.py` only change entries they manage, which are tagged in their comment. Entries you added with a comment of your own are never touched. Older versions of `pi.py` left some comments empty, so `pi.py` also takes over an entry that has no comment and matches one of the repository's domains. Add `--dry-run` to any change to see it first.

## Advanced: Pi-hole Database Administrator
`scripts/pihole_admin.py` is an optional power-user toolkit for managing the Pi-hole
databases directly (statistics, backups, optimization, removal of duplicate entries,
query analysis, and reporting).

Install its dependencies (or run `pip install -r requirements.txt` for everything):
```bash
pip install tabulate                   # result tables
pip install matplotlib pandas seaborn  # --report, --analyze-query-trends charts
pip install rapidfuzz tld              # --find-similar, --categorize-domains
```
Each package is loaded only when a command needs it, so `--help`, `--stats`,
`--backup`, and `--optimize` work with none of them installed. `--help` lists
which options need which package.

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

- Errors: hidden control characters, exact entries that are not valid hostnames, and regexes that fail to compile. When `pihole-FTL` is installed, every regex is compiled with Pi-hole's own engine. Without it, the script rejects syntax that Pi-hole's TRE engine does not support, such as lookahead and lookbehind.
- Warnings: duplicate entries, a `.` that matches any character where `\.` was probably meant, stray `\s` or `\c` escapes, an allow regex that matches a domain on the exact blocklist (the allow wins), and the same regex in both the allow and block regex lists.
- Intended exceptions: a domain on the exact allowlist that a block regex also matches. This is how one service is let through a broad block rule, so it is not a problem.

The checks of regexes against the exact lists need `pcre2grep` (`sudo apt install pcre2-utils`). Without it they are skipped with a warning.

Fix every error. Look at each warning, since some are deliberate.

Exit codes: 0 no problems found, 1 warnings only (or the `--check-tlds` download failed), 2 errors or bad option.
