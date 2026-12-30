# Changelog

Notable changes to HomelabHero, newest first.

The version lives in `HH_VERSION` at the top of `bin/hh` and is printed by
`hh version`. Versioning is semantic: MAJOR for a breaking change to an existing
command, MINOR for new functionality, PATCH for fixes.

To move between versions, re-run the installer (see README). `hh update` pulls
the latest and needs no manual migration for any release below.

## Linking to a release

Every version heading carries a stable anchor of the form
`v<major>-<minor>-<patch>`, so a GitHub release body, an issue, or a commit can
link straight to the notes instead of duplicating them:

    https://github.com/serversathome/homelabhero/blob/main/CHANGELOG.md#v1-1-0

The anchor is written explicitly rather than relying on the heading text,
because GitHub strips the dots out of `## 1.1.0` and generates `#110`, which is
easy to get wrong and changes if a date is added to the heading.

When adding a version, keep the three in sync: the anchor (`v1-1-0`), the git
tag (`v1.1.0`), and `HH_VERSION` in `bin/hh` (`1.1.0`).

<a id="v1-8-0"></a>

## 1.8.0 (2026-12-30)

An existing host can change platform without a new key, which is what a MikroTik
registered as `linux` before 1.6.0 needed.
([#55](https://github.com/serversathome/homelabhero/issues/55))

### Added

- `hh set-platform <alias> <platform>` switches an SSH host between `linux`,
  `truenas`, `proxmox` and `routeros`, keeps its address, login and credential,
  and tests it afterwards. Operator-only, like `hh rm-host`. The API
  integrations are refused, since they use a different kind of credential.
- `hh doctor` recognizes a host that runs RouterOS but is registered as
  something else, and prints the `hh set-platform` command that fixes it.

### Fixed

- `hh doctor` told every non-root host without passwordless sudo to change a
  setting in the TrueNAS UI. Linux and Proxmox hosts now get the sudoers line
  instead, and `midclt` is only mentioned for TrueNAS.

<a id="v1-7-2"></a>

## 1.7.2 (2026-12-05)

One fix, for a regression in 1.7.1 that broke every remote command. Update
with `hh update`.

### Fixed

- **`hh run` failed on every host with `bash: --: invalid option`** (or
  `zsh: no such option` on a zsh host). 1.7.1 put a `--` in front of the SSH
  destination so it can only ever be a destination, and left the older `--`
  after it in place. `ssh` used to swallow that second one, but once the first
  has ended option parsing it passes the second through as the start of the
  remote command, so the remote shell was handed `-- <command>`. The trailing
  `--` is gone. The leading one still does its job by itself: a command that
  starts with a dash goes to the remote shell and is never read as an option
  by the local `ssh`.

<a id="v1-7-1"></a>

## 1.7.1 (2026-12-02)

Security fixes from a full audit of every script, plus a pass against Claude
Code's current documentation. **Update soon** (`hh update`,
or wait for the weekly run): the first three close ways a hijacked agent could
have reached credentials in the vault, which is the one thing the design
promises it cannot do. No new commands, and nothing to migrate.

### Security

- **A username beginning with a dash could make the SSH broker run a command
  as the vault user.** The broker hands `ssh` a single `user@host` argument,
  and `ssh` reads one that starts with `-` as an option. `hh provision` (the
  one registration path the agent can reach) accepted such a username, and
  `-F<file>` then loaded an ssh config of the caller's choosing. `hh-provision`
  now refuses a user or host that starts with a dash, `hh-connect` refuses a
  registry entry that has one, `hh add-host` does the same, and the
  destination is passed after `--` so it can only ever be a destination.
- **`hh firewalla get`, `hh netbird get` and `hh cloudflare get` could send a
  vault file to the API they talk to.** Extra arguments go to curl's
  `--data-urlencode`, where `@file` and `name@file` mean "the contents of this
  file". The brokers run as the vault user, so that read the vault. Query
  arguments must now be `name=value`, the one form curl treats as literal text.
- **The installer wrote into the agent's ops tree as root.** The tree belongs
  to the agent user, so a symlink planted in it sent root's write wherever the
  link pointed, and in the one case where the installer backs a file up first,
  a link to a vault key would have been copied into the tree and handed to the
  agent. Everything the installer does to the live ops tree now runs as the
  agent user. A file it cannot write is reported and skipped instead of
  stopping the update.
- The path refusals on `hh netbird get` and `hh cloudflare get` (tunnel tokens,
  proxy tokens) matched literal text, so a percent-encoded spelling walked
  past them. Those two now refuse `%`, backslashes and whitespace in the path;
  anything that needs encoding goes in a `name=value` argument. The Cloudflare
  list also covers the WARP connector token.
- A newline or tab in a brokered command is folded to a space in the audit
  log, so a command can no longer append lines that read as other records.

### Fixed

- **The pre-approved read-only commands prompted anyway on a box that never
  ran the sign-in step** (an API-key install, or a skipped sign-in). Claude
  Code honours a project's allow list only after the folder's trust dialog is
  accepted, and the web UI never shows that dialog. The installer now marks
  the ops directory trusted for the agent user. Deny rules and the pinned
  permission mode were never affected.
- `hh overview` stopped at the first TrueNAS host whose `zpool status` call
  failed, dropping every host after it from the report.
- `hh cloudflare records` printed the first 100 records of a larger zone as
  though they were all of it. It now says how many there are.
- A new `CLAUDE.local.md` still said `CLAUDE.md` imports it; since 1.6.3 Claude
  Code loads it on its own. Wording only, and only for new installs.
- `hh unifi` tab completion picks consoles by `PLATFORM=unifi`, as the CLI does.

### Changed

- **Your `infra/` notes are read when needed, not loaded into every session.**
  `CLAUDE.md` used to import all four, which with the file itself put about
  550 lines in context against Claude Code's documented target of 200. It now
  lists them and says to read the one that matches the task, the way 1.6.3
  did for the capability catalogs; the skills already point at them. If you
  have edited `CLAUDE.md`, yours is kept and the new one arrives as
  `CLAUDE.md.upstream`.
- The SSH broker and `hh provision` refuse this machine's own addresses and
  hostname, not only loopback. If you registered the HomelabHero box as one of
  its own hosts, `hh run` on that alias now refuses.
- `ops/.claude/settings.json`: reads of the agent's own
  `~/.claude/.credentials.json` and `~/.claude/settings.json` (where an API key
  lives) are denied; `nc` is pre-approved only as a port check (`nc -z`); the
  deny list also covers `mkfs.*`, `poweroff`, `systemctl reboot|poweroff|halt`,
  `rm -r -f` and `rm -Rf`; and the skill listing gets twice the default
  context budget so no skill description is dropped.
- `docs/install.md`, API section: `ANTHROPIC_SMALL_FAST_MODEL` is deprecated
  and replaced by the `ANTHROPIC_DEFAULT_*_MODEL` variables, which a custom
  endpoint needs because the web UI asks for models by alias. It also says
  plainly that Anthropic does not support non-Claude models behind a gateway.
- The sign-in step is also skipped for `CLAUDE_CODE_OAUTH_TOKEN` and the
  Bedrock, Vertex and Foundry switches.
- nvm installer 0.40.8 to 0.41.0 (new installs only). CI: `actions/checkout`
  v4 to v7, pinned by commit; shellcheck runs on every script; the release
  workflow passes values through the environment. `CLAUDE.local.md` is in the
  ops `.gitignore`.

<a id="v1-7-0"></a>

## 1.7.0 (2026-10-23)

HomelabHero can run Claude Code on an Anthropic API key or any
Anthropic-compatible endpoint instead of a Claude subscription
([#50](https://github.com/serversathome/homelabhero/issues/50)). No new
commands.

### Added

- [Using an API instead of a Claude subscription](docs/install.md#using-an-api-instead-of-a-claude-subscription):
  set `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`/`ANTHROPIC_API_KEY` and the
  model in the `env` block of `~hhagent/.claude/settings.json`. Claude Code
  applies it to every session, and HomelabHero never writes that file, so it
  survives `hh update`. OpenAI-compatible servers work behind a translating
  proxy such as LiteLLM.

### Changed

- The installer's sign-in step (9/10) is skipped when that file already sets
  an API endpoint, key, token or `apiKeyHelper`, instead of offering a
  subscription sign-in that is not needed.

<a id="v1-6-3"></a>

## 1.6.3 (2026-10-14)

Brings the shipped Claude Code configuration in line with Claude Code's
current documentation (2.1.x): how permission rules are written and anchored,
what `CLAUDE.md` should carry at launch, and how Claude Code itself is
installed. No new commands.

### Fixed

- `ops/.claude/settings.json` denied `Read(/etc/homelabhero/vault/**)`, but a
  rule starting with a single `/` is anchored at the project directory, so it
  guarded `~hhagent/homelab-ops/etc/homelabhero/vault/`, not the vault. It is
  now `Read(//etc/homelabhero/vault/**)`, the absolute form. (The vault was
  never readable by the agent user anyway: that is the OS boundary, and it is
  unchanged. This fixes the guard rail, not the boundary.)
- The `hh scan --add` deny rule only matched `--add` as the first argument;
  `hh scan 10.0.0.0/24 --add` slipped past it. The rule is now
  `Bash(hh scan *--add*)`. `hh` itself still refuses `--add` without sudo.
- `CLAUDE.md` imported `CLAUDE.local.md`, which Claude Code already loads on
  its own beside `CLAUDE.md`, so local notes were in context twice. The import
  is gone; the file loads exactly as before, once.
- The deny list spelled `hh update`, `reboot` and `halt` as exact commands,
  which an argument sidestepped; they take a trailing wildcard now, and
  `rm -fr` is denied beside `rm -rf`.

### Changed

- **Claude Code is installed with Anthropic's native installer first**, the
  method its documentation recommends, with the npm package kept only as the
  fallback when the native installer cannot run. The two ship the same binary.
  A box installed earlier is moved over on its next `hh update` and the npm
  copy is removed; `hh doctor` shows which one is running. On every update the
  installer also runs `claude update` for a native install, so the weekly job
  keeps Claude current even though the web UI never opens an interactive
  terminal session.
- **The eight capability catalogs are no longer imported into `CLAUDE.md`.**
  Claude Code loads every `@import` at launch, so around a thousand lines of
  per-platform command reference sat in every session whether the task touched
  that platform or not, against the documented guidance to keep always-loaded
  instructions short and move the rest into skills. Each platform skill now
  names its catalog and reads it when the skill runs (`unifi-ops`,
  `firewalla-ops`, `network-diag`, `docker-stack-ops` and `homelab-triage` gained
  the pointer; the other platform skills already had it), and `CLAUDE.md` lists
  the catalogs and says to read the relevant one. The catalogs themselves are
  unchanged.
- `CLAUDE.md` is shorter where a skill already carries the detail: the NetBird
  and Cloudflare write rules keep the three that matter in every session and
  defer the rest to `netbird-ops` and `cloudflare-ops`. The passwordless-sudo
  rule and its exact fix steps stay in `CLAUDE.md`, where 1.0.x put them so
  Claude can give them the moment it hits the wall; `truenas-ops` and
  `host-ops` now repeat the step for their platform.
- Permission rules use the documented trailing-wildcard form, `Bash(hh list *)`
  rather than the `Bash(hh list)` + `Bash(hh list:*)` pair. A trailing `*`
  also matches the bare command, so the list halves with no change in what is
  allowed or denied. The file carries the `$schema` line the docs recommend,
  so an editor validates it.
- `docs/security.md` says what the `hh run` prompt depends on now that Claude
  Code's built-in starting mode is auto: the shipped settings pin Manual mode,
  the web UI's skip-permissions toggle should stay off, and the deny list is a
  guard rail enforced in every mode but not a boundary. `docs/updating.md`,
  `docs/layout.md`, `docs/install.md` and `docs/troubleshooting.md` describe
  the native install and the local-notes file as they now are.

<a id="v1-6-2"></a>

## 1.6.2 (2026-10-07)

Documentation only, plus the shipped TrueNAS notes. No code path changes.

### Added

- `docs/troubleshooting.md`: every line `hh doctor` can print with its fix, the
  install failures that have actually been reported (no_new_privs, no systemd,
  the Debian sign-in hang) and the runtime ones (a missing claude, the web UI
  not starting or not reachable, the weekly update stopping partway, hosts that
  cannot be reached or cannot sudo, each integration's rejected-credential
  case), and where the logs are. Linked from the README, the docs index,
  `install.md` and `updating.md`.
- `docs/install.md` gains "The port, and keeping the UI off the LAN": `PORT`
  and `HOST` in `cloudcli.env`, binding to localhost, and what a reverse proxy
  must pass through (WebSockets) for the chat and the terminal to work.
- `docs/layout.md` gains "Moving to a new LXC" (what to carry over, with
  ownership reasserted on the new box) and "Uninstalling" (every path the
  installer created, and the public keys left behind on the hosts).
- The docs index says where to start depending on what you are doing.

### Fixed

- `docs/install.md` and `docs/security.md` lost section headings when the
  README was split into `docs/` in 1.5.2: the install page opened with no
  heading and a floating "Updating" subsection, and the "What Claude knows"
  list sat under none. Restored from the pre-split README.
- `docs/install.md` linked to a heading that lives in `docs/updating.md`
  (fragment links are not checked by CI), and still said "the `hh` commands
  below" after the commands moved to their own page.
- The NetBird and Cloudflare pages read like release notes ("until now",
  "same problem as the mesh"); they now stand on their own.
- The README banner described the pre-1.0 npm problem. It now says what is
  actually true after 1.6.1: a box that only ever updated by cron needs one
  manual `hh update`, and why.
- `docs/updating.md` lists what `hh doctor` checks about the weekly job since
  1.6.1, and no longer implies `git diff` on the ops brain is per-update.
- The two remaining em dashes, and three lines left unwrapped by earlier edits.

### Changed

- TrueNAS: the release the shipped notes called "26 (beta)" is shipping as
  TrueNAS 27 (27-RC.1 on 2026-10-06; its betas were numbered 26). The
  capability catalog, the TrueNAS skills, `infra/truenas.md`, `docs/layout.md`
  and the installer's no_new_privs advice say so. The version-detection
  guidance is unchanged: read `system.version` and the live method list rather
  than trusting a number.

<a id="v1-6-1"></a>

## 1.6.1 (2026-10-07)

A pass over the repository for anything stale, contradictory or quietly
unfinished. No command changes its signature.

### Fixed

- The weekly auto-update was aborting the installer partway through, every
  week, on every box. Debian cron starts a job with `PATH=/usr/bin:/bin`, and
  the sudoers step calls `visudo`, which lives in `/usr/sbin`; under cron that
  was "command not found", reported as "sudoers template failed validation",
  and the installer stopped there. The CLI binaries, installed in the step
  before, did update; the ops brain, Node, claude and the service unit did
  not. `hh update` from a shell goes through sudo's `secure_path`, which has
  `/usr/sbin`, so it worked, and the failure sat in
  `/var/log/homelabhero-update.log` where nothing surfaced it. Both
  `hh-update` and the installer now append the sbin directories to `PATH`,
  the cron template sets a full one for new installs, and the installer says
  "visudo not found" when that is what happened. `hh doctor` (below) now also
  reports an installer error from the last run, so a repeat of this cannot be
  silent.

  To check whether a box was affected:

      grep -c "sudoers template failed" /var/log/homelabhero-update.log*

  Every fix shipped as "heals itself on the next weekly update" since the
  weekly job began - the three-way sync for edited files (1.3.1), the baseline
  seeding and prune (1.3.3, 1.5.3), preferring a native claude (1.3.0) - took
  effect only on boxes where someone ran `hh update` or the installer by hand.
  The first cron run after this update does what that manual run would have:
  the service restarts, and a box with no baseline yet keeps the previous copy
  of any edited shipped file as `<file>.bak-<stamp>`, as the 1.3.1 notes
  describe.
- `hh netbird proxies`, `services`, `service` and `domains` softened EVERY
  failure to "Bring Your Own Proxy is not available on this NetBird", exit 0,
  and `hh netbird traffic` did the same with "not available on this account".
  A rejected token, a timeout, a rate limit and a TLS pin mismatch all got the
  same reassuring line. Only a 404 means a server without BYOP, so only a 404
  gets that message now (a 402, 403 or 404 for `traffic`, since a plan limit
  can answer either way); everything else fails with the broker's usual
  message and exit 2, as every other op does.
- `hh unifi device` and `hh unifi stats` validate the device id before splicing
  it into a URL. The `get` op already checked its whole path; these two took
  the id as given, so an id containing a slash or a query string reached a
  different endpoint than the one named. UniFi ids are opaque strings with none
  of those characters, so nothing legitimate is refused.
- The Cloudflare broker's "no Access application matches" message pointed at
  `hh cloudflare access`, the pre-1.4.0 name. It now names `access-apps`, the
  op that is documented and allow-listed (the old name still works when typed).
- `hh rm-host` checks for sudo up front like every other operator command,
  instead of failing partway through.
- `SECURITY.md` said the agent may run "the two broker helpers". The sudoers
  rule has granted six since the API brokers arrived, and `docs/security.md`
  already said so; both now agree.
- `docs/layout.md` described "two read-only router APIs" and listed the skills
  as of 1.3.0, omitting `netbird-ops` and `cloudflare-ops`. It also promised
  "where everything lives on disk" and then showed only the repository tree;
  it now lists what the installer puts under `/etc`, `/var/log` and
  `~hhagent`, and who owns each piece.
- `docs/security.md` named four capability catalogs; there are eight.
- `docs/commands.md` lacked `hh inventory --save`, `hh scan --add`, the `hh cf`
  alias, and what `--force` does. `docs/updating.md` claimed `git diff` on the
  ops brain shows what an update changed; the installer commits only at first
  install, so the diff is cumulative, and the page says so.
- `ops/hosts/README.md` documented six registry keys. Entries for API hosts
  also carry `PIN`, `WRITE`, `SITE`/`SITE_NAME`, `GID`/`BOX` and `ACCOUNT`,
  which the skills rely on, so they are listed.
- `CLAUDE.md` described the `hh list` columns as "alias, platform, ip, port,
  user" and then depended on the `ACCESS` column it left out.
- Five shipped skills referred to the operator as "he". They say "the
  operator" now, the same personalisation fix that kept a name out of them.
- The Firewalla docs page lists the Purple SE, as the capability catalog did.

### Changed

- `hh doctor` checks the weekly auto-update job itself, not just the last log
  line: it reports a missing `/etc/cron.d/homelabhero`, a last run more than
  ten days old, and any `[error]` the installer logged during the last run,
  which until now was visible only to someone who opened the log. It reads the
  rotated log when logrotate has just truncated the live one.
- The installer removes Node versions nothing uses. Every weekly run does
  `nvm install --lts` and nvm keeps every version it ever installed, so a box
  collected one Node tree per LTS bump, each a few hundred MB with its own copy
  of the global packages. After the service has been restarted onto the
  current version, every other one under `~hhagent/.nvm/versions/node` is
  uninstalled. The order matters and is deliberate: the restart comes first, so
  the running service is never pulled out from under itself.
- The nvm installer is pinned to v0.40.8 (was v0.40.1). This only affects a
  fresh install; a box that already has nvm keeps it.

### Removed

- The installer no longer deletes `/usr/local/bin/hh-upgrade`. That binary
  was retired before 1.0.0, so no box installed from a release ever had it.
  The 1.5.3 baseline prune stays: it heals boxes that took 1.3.3 by hand, and
  given the cron fault above, some of those have not run an update since.

<a id="v1-6-0"></a>

## 1.6.0 (2026-09-23)

MikroTik RouterOS is a platform in its own right, so a MikroTik switch no longer
has to be registered as `linux` and then misread by every sweep.
([#45](https://github.com/serversathome/homelabhero/issues/45))

### Added

- Platform `routeros`, accepted by `hh add-host`, `hh provision` and the
  `hh scan --add` picker. It is reached with `hh run` over SSH like any other
  host; the connection broker is unchanged.
- `hh overview` shows RouterOS vitals: identity, `/system resource`,
  `/system health`, and any port that is enabled but has no link.
- `hh inventory` shows interfaces, bridge ports and the bridge VLAN table.
- `hh doctor` reports the login's RouterOS `/user` group, and says plainly when
  it is not `read`, since then `hh run` can change the switch's config.
- `ops/capabilities/routeros.md`, a capability catalog in the same style as the
  others, including why RouterOS safe-mode does not protect `hh run`.
- `hh add-host` defaults the RouterOS user to `admin` and prints the
  `/user ssh-keys import` steps instead of offering `ssh-copy-id`, which cannot
  work against RouterOS.

### Fixed

- The liveness probe in `hh overview` and `hh inventory` ran `true`, which
  RouterOS rejects as a bad command name, so a MikroTik that answered `hh run`
  fine was reported UNREACHABLE. `hh test` and `hh doctor` had the same problem
  with `echo`. All four now use one probe that suits the platform.

### Not included

A fenced `hh routeros` broker with named writes. UniFi and Firewalla are
read-only because a router's failure takes away the access needed to fix it,
and a switch carrying storage and cluster traffic is the same kind of device.

<a id="v1-5-5"></a>

## 1.5.5 (2026-08-31)

A full audit of every script, prompted by three bugs in a row that shipped
looking correct. Five real defects, all reproduced before being fixed.

### Fixed

- `hh unifi` no longer reports a broken console as an empty one. `_site` was
  called inline in the request path - `_get ".../sites/$(_site)/devices"` - and
  `die` inside a command substitution ends only that subshell, so a failure to
  resolve the site printed its reason and then issued a SECOND request with an
  empty site anyway. With a rejected API key that answered exit 0 and an empty
  device table, which reads as "nothing is adopted" rather than "your key does
  not work"; with no sites it answered a 404 whose advice ("needs Network 9.0
  or newer") had nothing to do with the actual problem. The site is now resolved
  into a variable first, so the failure propagates and the first message is the
  only one.

  This is the same defect the Firewalla broker had and 1.3.x fixed. Every other
  broker was checked for it; UniFi was the last one carrying it.

- `hh unifi` no longer picks a site when a console has several. It took the
  first and cached it into the registry, so a console with a site per location
  reported one of them as though it were the network, with nothing saying which.
  That is exactly the bug reported against Firewalla in #30. An alias is now
  pinned to one site at registration - `hh add-unifi` asks when there is more
  than one - and an entry that predates the pin refuses and lists the sites
  rather than guessing. Single-site consoles are unaffected and still resolve
  silently.

- `hh run` against a NetBird or Cloudflare alias named the wrong platform and
  called it read-only. All three token platforms register with `AUTH=token`, and
  the refusal keyed on that rather than on `PLATFORM`, so it always said
  "Firewalla ... It is read-only". Both of those are wrong for NetBird and
  Cloudflare, and a false read-only assurance is the kind of thing an agent
  repeats to a user. Each platform now gets its own message, naming what it can
  actually do.

- Bash completion knows the NetBird and Cloudflare commands. It was never
  updated when they were added, so `hh netbird <TAB>` offered nothing and the
  subcommand list stopped at the older feature set.

- An empty response body no longer prints a second, emptier error under the real
  one. `_expect_data` reported `unexpected response from <path>:` with nothing
  after the colon, directly beneath the message explaining what had gone wrong.

### Changed

- Removed a duplicated comment block in `hh-netbird` left by an earlier edit.

<a id="v1-5-4"></a>

## 1.5.4 (2026-08-31)

### Changed

- `hh firewalla trends` scopes itself to the box's MSP group. The trends
  endpoints filter by group rather than by box, so these numbers used to be
  account-wide with a footer explaining how to narrow them by hand. The pinned
  box's group is now resolved from `/v2/boxes` and passed automatically, which
  makes the figures per-box whenever that group holds only that box - the usual
  arrangement, and no id to look up.

  Every run states what it actually covers, because a group is not always one
  box:

      Daily flows, covering box group Home Site, which holds only this box.
      Daily flows, covering box group Sites, which holds 3 boxes including this one.
      Daily flows, covering the whole MSP account - this box is in no MSP group.

  A box in no group still reads account-wide, and still gets the advice to make
  a group of its own - after which the command finds it without help. A box
  whose group cannot be read as a single group also reads account-wide, and says
  that rather than claiming there is no group, since that would send someone off
  to fix something that is not wrong.

  The `group` field is thinly documented - nullable, and seen in the wild as an
  object with an id and as a bare id string - so all of those shapes are
  handled, plus a numeric id and a single-element array, and anything else is
  treated as "cannot tell" rather than guessed at.

  Proposed by @lesterktm, who implemented it in their fork first and identified
  the group-shape ambiguity.

<a id="v1-5-3"></a>

## 1.5.3 (2026-08-31)

Fixes a defect in the 1.3.3 baseline seeding, found reviewing it after it
shipped, and a Firewalla target-list bug found against a real MSP account.

### Fixed

- `hh firewalla lists` was filtering out Firewalla's built-in target lists. The
  query named two of the three owner categories (`global`, `firewalla`, box
  gid), so an account whose lists are all built-ins returned nothing; it now
  asks for all three, and reads list size from `.count` since built-ins do not
  inline `targets`. The same two-owner query was also taught as the raw
  escape-hatch example in `capabilities/firewalla.md`, where it was wrong
  independently of the broker, and is corrected there too.

  Reported, fixed and verified live by @lesterktm, on an account whose 13 target
  lists are all built-ins: the table went from zero rows to all 13 with their
  real sizes.

- The shipped-file baseline no longer collects files HomelabHero does not own.
  1.3.3 seeded it with the WHOLE `ops` tree, but the update only manages
  `.claude/`, `capabilities/` and `CLAUDE.md`. So the user's own `infra/`,
  `inventory/`, `runbooks/` and `hosts/` notes were copied into the baseline as
  though they were shipped files.

  Nothing was overwritten or lost by this - the sync is driven by what the repo
  ships, not by the baseline - but `hh doctor` reads the baseline to decide
  which files carry local edits, so filling in `infra/network.md`, exactly what
  that file exists for, was reported as editing a shipped file. On a box whose
  only changes were its own notes, doctor claimed two shipped files had been
  edited.

  The seed now copies only the owned paths, and every run prunes anything else
  out of the baseline, so a box that already took 1.3.3 heals itself on its next
  update with nothing to do by hand.

  The root cause was three separate lists of what "shipped" means - one in the
  seed, one in the sync loop, one implicit in `hh doctor`. There is now a single
  `SHIPPED_PATHS` in the installer that the seed, the prune and the sync all
  read, and `hh doctor` derives its answer from the pruned baseline rather than
  a list of its own.

<a id="v1-5-2"></a>

## 1.5.2 (2026-08-27)

Documentation restructure, and one fix.

### The README is now an entry point, not the manual

It had grown to 31 KB - 582 lines - and the shape of the growth was the problem
rather than the size: each new integration added about 2.5 KB in the middle,
pushing the part a new reader actually needs (what this is, and whether it is
safe) further under router-specific reference material.

It is now 5 KB: what it is, install, what it can do, why the credentials are
safe, and a table of links. Everything else moved to `docs/`, unedited except
where the split broke a cross-reference:

    docs/install.md          first install, discovery, registering hosts
    docs/commands.md         every hh subcommand
    docs/security.md         credential isolation, what the agent knows,
                             how strongly each integration is fenced
    docs/updating.md         hh update, the weekly job, hh doctor
    docs/layout.md           where things live, platform notes, backup
    docs/integrations/       unifi, firewalla, netbird, cloudflare

`docs/security.md` gains two sections that did not exist anywhere a reader on
GitHub would find them: the three fencing tiers (UniFi and Firewalla cannot
write at all; NetBird and Cloudflare can, behind named ops and `--force`;
`hh run` on a shell host can do anything, gated only by the permission prompt),
and an explicit list of what the security model does NOT protect against.

In-repo rather than a GitHub wiki, deliberately. A wiki is a separate git
repository: doc changes cannot be reviewed in the same pull request as the code
they describe, and a page can only ever describe HEAD, so someone on an older
release reads about behaviour they do not have.

### A CI job that makes the split safe to keep

Documentation drifts silently - nothing fails when a page describes a command
that was renamed - so `.github/workflows/docs.yml` asserts the parts that are
mechanically knowable:

- every `hh` subcommand mentioned anywhere in `README.md`, `docs/` or `ops/`
  exists in the dispatch table in `bin/hh`;
- every broker op mentioned exists in that broker's own dispatch table;
- every internal markdown link resolves;
- every `bin/hh-<name>` broker has a `docs/integrations/<name>.md`.

All four were verified to actually fail on planted drift, not merely to pass.

### Fixed

`ops/.claude/skills/security-audit/SKILL.md` pointed at "the top-level README",
which is never installed - `setup/main.sh` rsyncs only `ops/` to the box. It now
points at `CLAUDE.md` and the capability catalogs, which are installed, and
names the section that answers the question it raises.

<a id="v1-5-1"></a>

## 1.5.1 (2026-08-27)

A full audit pass over both brokers, with shellcheck and by hand. shellcheck is
clean at warning level on each; everything below is the kind of defect it cannot
see.

**One signature changed.** `hh cloudflare dns-set` now REQUIRES the `on|off`
proxying argument for A, AAAA and CNAME records, where it previously defaulted
to off.

The reason is that a homelab legitimately needs BOTH settings on the same zone,
and which one is right depends entirely on what the record is for:

- a CNAME to `<tunnel-id>.cfargotunnel.com` **must** be proxied - a tunnel
  hostname does not work any other way;
- a record pointing at a reverse proxy you run yourself (nginx proxy manager,
  Caddy, Traefik) is usually meant to be **grey-clouded**, so that your proxy
  terminates the connection rather than Cloudflare.

Both are ordinary and deliberate. So whichever way a default went it would be
silently wrong for the other half of the records, and the tunnel half fails
nastily: the hostname resolves, serves nothing, and reads as a broken tunnel
rather than a wrong record. There is no default because there is no answer that
holds for both, and the op says so and shows both forms instead of choosing.

(A secondary point, not the reason: an unproxied record publishes the origin
address, which `dns-proxy off` asks for `--force` before doing. That matters
less here, because grey-clouding is usually the intent rather than a slip.)

By the letter of the rule at the top of this file, changing the signature of an
existing command is breaking and therefore major. It ships as a patch
deliberately: `dns-set` has existed only since 1.4.0, released the same day.

A full pass over the two brokers with shellcheck and by hand. Nothing was
broken in a way that lost data, but four things were wrong:

- **The `--force` retry hint did not requote arguments.** `${ARGS[*]}` joins on
  spaces, so a value that contains one - `rename mesh laptop "my new name"` -
  printed as three arguments, and pasting the offered line would have run a
  different command than the one it was offered for. A confirmation step whose
  printed command does something else is worse than none. Each argument is now
  requoted, embedded single quotes included.
- **The audit log did not record `--force`.** A destructive command that was
  refused and one that was carried out logged identically, and telling those
  apart afterwards is most of what that log is for.
- **Cloudflare's zone substring fallback was a no-op.** It re-ran the same exact
  query with `match=any`, which only says whether filters are ANDed or ORed;
  the zone list has no "contains" parameter at all. Matching now happens here,
  so `records exampl` finds `example.com` as the comment always claimed.
- **`dns-set` could create an exposed record with no confirmation**, while
  `dns-proxy off` demanded `--force` for the identical exposure. Proxying is now
  a required argument for A, AAAA and CNAME rather than defaulting to off.
  Neither default is safe: off publishes the origin address, and on is mandatory
  for a CNAME to `<tunnel-id>.cfargotunnel.com`. There is no safe default, so
  there is no default.

Also hardened `_tls_pin`, whose last statement was a test that returns 1 when no
certificate could be read. Every existing caller guards it with `|| true`, so
nothing was failing - but a future one that forgot would have aborted a whole
registration under `set -e` over an outcome that is normal.

<a id="v1-5-0"></a>

## 1.5.0 (2026-08-27)

Follow-ups to 1.4.0, from putting both integrations in front of a real account.

### NetBird Bring Your Own Proxy

BYOP makes NetBird an ingress path as well as an overlay: a service can be
published under a domain you own, terminated by a reverse proxy you run, and
forwarded to a peer over WireGuard.

New read ops `proxies`, `services`, `service` and `domains` report the clusters
and how many proxies are live, what is published through them, and the apex
domains. `summary` gains proxy and service lines, and stays silent when BYOP is
not in use rather than printing a reassuring zero. Creating and editing a
service stays dashboard work.

`services` reports exposure as **public** or **mesh-only**. That is the detail
most easily misread from the dashboard: a mesh-only service has a real domain
and a real certificate and is deliberately not on the internet.

Because ingress can now be either path, `network-diag` asks both NetBird and
Cloudflare before concluding a service is unpublished, and `cloudflare-ops`
notes that a service missing from `tunnel-show` may simply be published through
NetBird instead.

A management server older than 0.72 answers 404 on every path under
`/api/reverse-proxies`. The named BYOP ops say so plainly and exit clean, rather
than relaying a bare HTTP 404; `summary` simply omits its BYOP lines. `hh
netbird get` still reports the 404 verbatim, because someone typing a path by
hand wants to know exactly what came back.

`hh netbird get` now refuses the `proxy-tokens` endpoints. A proxy access
token's plaintext is shown once at creation and registers a proxy against the
whole account; NetBird's docs do not say whether the list endpoint returns it,
and that is not a thing to establish by trying it with a live credential. This
is the same guard `hh-cloudflare` carries for the tunnel token - one place in
each API where "it can only issue a GET" stops being a sufficient safety
argument.

### Cloudflare account resolution

The first real token to meet this broker could not resolve an account, and the
message it got back was true but useless: "the token works, but it cannot see
any Cloudflare account". The token was fine.

`GET /accounts` lists accounts only when the token carries **Account Settings:
Read**, and a token scoped to Cloudflare Tunnel and Access - exactly what `hh
add-cloudflare` tells you to create - does not carry it. Cloudflare answers 200
with an empty list rather than an error, so the broker relayed "no accounts",
which is never true of a working token.

Resolution now falls back to the zone list, where every zone carries the account
it belongs to. Zone: Read is already required for the DNS ops, so this works on
the narrower token at no extra cost. Failing both, the error names the two real
fixes - grant Account Settings: Read, or set `ACCOUNT=` in the registry entry -
and points out that the zone-scoped ops need neither.

New `hh cloudflare account` reports which account an alias resolves to and
whether that came from the cache or from Cloudflare just now. The failure was
hard to see precisely because every account-scoped op failed identically and
none said what account it was looking for.

The registration prompt lists Account Settings: Read with an explanation of what
it is for, and registration now resolves the account while the operator is still
at the keyboard rather than on some later call.

### Documentation

Both capability catalogs now open with a **model section** - what the objects
are and how they relate - ahead of the command list. The catalogs described what
each op returns and the skills described when to reach for one, but neither said
what a group or a tunnel actually *is*, which left the domain knowledge to be
inferred.

For NetBird that means stating outright that policies name groups and never
individual peers, so access is granted by moving a peer between groups rather
than editing a rule; that a connected peer may still be allowed to reach
nothing; and that revoking a setup key does not remove the peers enrolled with
it.

For Cloudflare it means separating three layers that get conflated: a hostname
is published only when an ingress rule AND a CNAME to
`<tunnel-id>.cfargotunnel.com` both exist, Access sits in front of a hostname
independently of how it is served, and turning a proxied record dns-only
publishes the origin address in a way no later change undoes.

### Capability boundaries

Five of the seven capability catalogs had no section saying what their platform
CANNOT tell you. Only `unifi.md` and `firewalla.md` did, and that section is the
most direct guard against overclaiming: it is where "the VM is running" gets
separated from "the service is up". All seven now have one.

`proxmox.md` also gains the two model traps that produce confidently wrong
answers: VMs and containers share one id space cluster-wide, so `qm` and `pct`
are not interchangeable views of the same thing; and most commands are
node-scoped, so a guest you cannot find in a cluster is usually on another node
rather than gone.

`ops/CLAUDE.md` now states that the three integrations are not fenced equally.
UniFi and Firewalla cannot write at all; NetBird and Cloudflare can, behind a
broker that refuses destructive ops without `--force`; and `hh run` on a shell
host can do anything, fenced only by the permission prompt and by the
"(confirm)" marks in the catalogs, which are instructions to the model rather
than enforcement. Assuming that machinery is uniform is how a shell host gets
treated more casually than the integrations that are actually the safer ones.

### Fixes

- `op_summary` and `op_account` in `hh-cloudflare` called `_account` inside a
  command substitution, so the account name it resolved was discarded with the
  subshell and the summary line printed a bare id for a name that had just been
  looked up successfully.
- `cmd_netbird`'s inline usage still listed the `policy` op, missed when the
  read ops were renamed in 1.4.0 to avoid prefix-matching the write ops.

<a id="v1-4-0"></a>

## 1.4.0 (2026-08-27)

Two new networking integrations, and the first two that can change something.

**NetBird mesh - `hh netbird`.** HomelabHero could already reach hosts over the
mesh; it could not see the mesh itself except by asking one peer
(`hh run <alias> "netbird status"`), which is one peer's opinion and is
unavailable exactly when it matters - when the host you would ask is the host
that is down. This asks NetBird's management API instead.

Reads: `summary ping info peers peer groups networks routers resources policies
policy-show dns keys posture events traffic get`. `hh netbird summary` names
offline peers and how long they have been gone, peers waiting on approval, and
peers running an older agent than the rest of the fleet - the last being the
most common cause of a mesh that works unevenly, and invisible from any one
peer. Built on `/api/networks` rather than the Routes resource NetBird has
deprecated.

Writes (Admin service-user token only): `rename approve ssh expiration
group-add group-rm policy-enable policy-disable key-create key-revoke rm-peer
rm-policy rm-group`.

**Cloudflare - `hh cloudflare`** (also `hh cf`). Same problem at the other end:
`cloudflared tunnel list` on a host tells you nothing when that host is down.

Reads: `summary ping info zones records tunnels tunnel-show access-apps get`.
`tunnel-show` prints the hostname-to-service ingress table, which is usually the
answer to "why does this name not reach my service", and says so plainly when a
tunnel is locally managed and its ingress lives in a file on the host instead.

Writes (Edit token only): `dns-set dns-proxy dns-delete tunnel-route
tunnel-unroute purge access-revoke`. `dns-set` creates or updates in one op and
expands a bare label against the zone.

### The write model

UniFi and Firewalla remain read-only by construction and are not changing. A
router is the one device whose failure takes away the access you would need to
fix it. An overlay network and a DNS zone are not like that, so these two can be
changed - under fences that are part of the design, not conventions:

- **No generic write path.** Reads keep their `get` escape hatch, because a GET
  nobody anticipated is still only a GET. Writes have no equivalent: every one
  is a named op with a method and path hardcoded in the broker, so an endpoint
  nobody wrote an op for cannot be written to.
- **The verb is never derived from input.** `_read` hardcodes GET; each write
  wrapper hardcodes its own verb and passes it as a literal that is re-checked
  against an allowlist.
- **Destructive ops refuse without `--force`**, printing exactly what they would
  have done. That refusal is the confirmation step, and it works in a
  non-interactive session where a y/N prompt would not.
- **Self-inflicted outages get a louder refusal**: removing the command center's
  own NetBird peer, or repointing a DNS record that currently points at it.
- **Two things are refused outright.** `hh netbird key-create` will not run
  without a terminal, because NetBird returns a setup key's plaintext exactly
  once. `hh cloudflare get` refuses the endpoints that return a tunnel token.
  Both would otherwise put a live credential into a transcript.

A read-only credential is fully supported for both - the registry records what
each token may do, and a read-only alias refuses every write immediately without
making a request.

### Also in this release

- `hh list` gains an ACCESS column saying whether each entry is `shell`,
  `read-only`, or `READ/WRITE`.
- Platform detection is keyed off `PLATFORM` throughout. It previously
  identified UniFi by `AUTH=apikey`, which was unambiguous while UniFi was the
  only credentialled API host and would have matched three things once NetBird
  and Cloudflare arrived.
- `hh repin` now also covers a self-hosted NetBird management server presenting
  its own certificate, and explains itself instead of erroring on platforms that
  have no pin to refresh.
- No read op is a prefix of a write op, in either integration. Claude's
  permission rules match on a command prefix, so allow-listing `hh cloudflare
  dns` would have silently granted `dns-set`, `dns-proxy` and `dns-delete`. The
  read ops affected were renamed (`records`, `tunnel-show`, `access-apps`,
  `policy-show`); the older names still work when typed, they are simply not
  allow-listed.
- The agent permission set allows the read ops of both integrations and leaves
  every write op to prompt. `hh add-netbird` and `hh add-cloudflare` are denied
  outright, like the other registration commands.
- `network-diag`, `unifi-ops`, `firewalla-ops` and the capability catalogs no
  longer say the mesh and tunnels are invisible, because they are not. New
  skills `netbird-ops` and `cloudflare-ops`, new catalogs
  `capabilities/netbird.md` and `capabilities/cloudflare.md`.

<a id="v1-3-3"></a>

## 1.3.3 (2026-08-25)

The 1.3.2 transition works as intended now, rather than flattening local edits
once on the way in.

### Fixed

- The shipped-file baseline is seeded by the installer, so the update that
  introduces it no longer resets your edits. 1.3.2 put that seeding in
  `hh-update`, which cannot work and never once did: `hh-update` pulls and then
  runs the installer, and the installer is what replaces `hh-update`, so during
  the very update that first needs a baseline the `hh-update` on the box is
  still the old one from before the code existed. Every box therefore took the
  fallback path - update applied, previous file saved as `<file>.bak-<stamp>` -
  which loses nothing but flattens every local edit once and leaves a backup
  beside every file that changed, edited or not.

  The seeding now lives in the installer, which IS already the new version at
  that point, and recovers the previous revision from `ORIG_HEAD` (set by the
  `git reset --hard` that `hh-update` just did). On a simulated 1.3.1 box with
  local edits: 16 untouched files updated silently, 1 genuine conflict kept with
  its `.upstream`, and no backups at all, where before every shipped file was
  replaced and backed up.

  If you already updated to 1.3.2, you have taken this hit and your baseline
  exists - nothing further to do, and your `.bak-` files can be deleted once you
  have re-applied anything you wanted. If you have not updated yet, the
  transition will be clean.

  Found by @bnaert, who verified the 1.3.2 behaviour on a real install and
  reported exactly what happened.

- The unreachable copy in `hh-update` is removed rather than left in place. Code
  that claims to do something it structurally cannot is worse than no code, and
  this is the second bug in a row caused by putting update logic where it could
  not run.

<a id="v1-3-2"></a>

## 1.3.2 (2026-08-24)

`hh update` no longer throws away your edits to the files it ships.

### Fixed

- Local edits to shipped files survive an update. The installer restored
  `.claude/` (every skill and `settings.json`), `capabilities/`, and `CLAUDE.md`
  from the shipped copy unconditionally on every run, and `hh update` re-runs
  the installer weekly by cron - so a renamed operator in a skill description,
  an environment note added to a capability doc, or a paragraph appended to
  `CLAUDE.md` was reverted, with no warning, no log line, and no backup. The
  only way to notice was to keep the ops brain in git and diff after every
  update.

  HomelabHero now keeps a pristine copy of what it last delivered, in
  `/etc/homelabhero/shipped/`, and compares three ways on each update, the way
  dpkg handles a config file: an untouched file takes the update silently; a
  file you edited where nothing new shipped is left alone silently; and a file
  you edited where a new version DID ship keeps your copy, writes the new one
  beside it as `<file>.upstream`, and names it in the update output. Nothing is
  overwritten without saying so, and nothing is deleted.

  On the first update after this change there is no pristine copy yet, so an
  edit cannot be told from an old version: that run still applies the update,
  but saves the previous file as `<file>.bak-<timestamp>` first, so even the
  one-time bootstrap loses nothing. Every run after it preserves in place.

  Reported by @bnaert, who lost work to this three times before identifying the
  cause.

### Added

- `CLAUDE.local.md`, a supported local layer for the ops brain. `CLAUDE.md`
  imports it and the installer never touches it, so anything in it survives
  every update by construction rather than by merge. It is the right home for
  your name, your house rules, and pointers to your own docs. Created empty on
  install if absent.

- `hh doctor` reports the ops brain: how many shipped files have local edits,
  whether any `.upstream` versions are waiting to be merged, and whether
  `CLAUDE.local.md` exists. Preserving an edit is only trustworthy if you can
  see that it happened without going through git history.

### Changed

- The shipped skills no longer hardcode a personal name. Their descriptions
  named one specific person, which was wrong for everyone else and made
  personalising 15 files the single most common reason to edit a shipped file
  at all - the top casualty of the bug above. They now say "the user", which
  reads correctly for everybody and triggers no worse. If you want Claude to
  use your name, say so in `CLAUDE.local.md`.

<a id="v1-3-1"></a>

## 1.3.1 (2026-08-21)

Firewalla aliases now mean one box.

### Fixed

- A Firewalla alias is pinned to a single box, and every per-box read is
  filtered to it. An MSP personal access token is scoped to an ACCOUNT, not to
  a box, and 1.3.0 filtered by nothing at all: on an account with more than one
  Firewalla, `devices`, `alarms`, `flows`, `bandwidth`, `rules`, `lists`, and
  `summary` returned every box's data merged into one table, with no column
  saying which row came from where. A device at another site appeared under an
  alias its owner would reasonably read as "my router". On a single-box account
  none of this was visible.

  `hh add-firewalla` now resolves the boxes the token can see and, when there is
  more than one, asks which the alias means, storing it as `GID=` in the
  registry entry. Registering a second box is another `hh add-firewalla` run
  with the same token and a different alias, and `hh firewalla <op> <alias>`
  picks between them. To change which box an alias reads:
  `hh rm-host <alias> && hh add-firewalla`.

  An entry registered under 1.3.0 has no pin. On a single-box account the broker
  resolves it on first use and caches it back, silently, because nothing about
  the answer was ever in doubt. On a multi-box account the per-box ops REFUSE
  and name the boxes to choose from, rather than guessing: a plausible table
  from the wrong site is worse than no table.

  Three ops stay account-wide on purpose and say so where it matters: `boxes`
  (which is how you find the other boxes, and which now marks the one an alias
  reads), `ping` (a connectivity check, which has to work before a pin exists),
  and `stats` (every supported type ranks boxes against each other).

  Reported, diagnosed, and tested against a live two-box account by @lesterktm.

### Changed

- `hh firewalla trends` says that it is account-wide. The trends endpoints
  filter by MSP group rather than by box, so the box pin cannot narrow them;
  rather than let an account-wide number pass as one box's, the output names the
  limit and points at the fix - put the box in an MSP group of its own, then
  read that group with `hh firewalla get '/v2/trends/flows' 'group=<id>'`. The
  README and the capability catalog say the same. Per-box numbers obtained this
  way sum back to the account-wide total (confirmed live by @lesterktm).

- The raw escape hatch expands `{gid}` in the path and in query values, so an
  ad-hoc query can scope itself the way the named ops do:
  `hh firewalla get '/v2/flows' 'query=box.id:{gid} total:>50MB'`.

- `hh repin` on a Firewalla explains that there is no TLS pin to refresh and
  points at re-registration if what was meant was changing the box.

<a id="v1-3-0"></a>

## 1.3.0 (2026-08-20)

Firewalla routers can be read the way UniFi consoles already could, and a
natively installed Claude Code survives the weekly update.

### Added

- Read-only Firewalla support. A Firewalla (Gold, Gold SE, Gold Plus, Purple,
  Blue Plus) registers with `hh add-firewalla` and is read with
  `hh firewalla <op>`: `summary`, `boxes`, `devices`, `device`, `alarms`,
  `flows`, `bandwidth`, `rules`, `lists`, `trends`, `stats`, `info`, `ping`,
  and a raw `get` escape hatch for any other MSP endpoint. It appears in
  `hh list` with platform `firewalla`, and `hh overview`, `hh inventory`,
  `hh test`, and `hh doctor` all include it. `hh run` refuses it and says why,
  the same as for a UniFi console.

  Firewalla ships no supported local API, so this reads Firewalla MSP -
  Firewalla's own management portal - over the internet, which means an MSP
  account is required and the integration goes down when your internet does.
  That makes it a poor first probe for "is the internet up" and a good one for
  everything else.

  It is read-only by construction: `hh-firewalla` issues HTTP GET and has no
  code path that can POST, PUT, PATCH, or DELETE. That guarantee carries more
  weight here than it does on UniFi. A UniFi API key is minted under a View Only
  admin, so the console refuses writes on its own; Firewalla MSP has no
  read-only token scope, so the token in the vault carries the account's full
  permissions and the GET-only broker is the only thing making it safe to hold.
  The token is stored in the vault where the agent user cannot read it and is
  passed to curl through a config file on stdin, never on the command line. The
  new `firewalla-ops` skill and `capabilities/firewalla.md` tell Claude the rule
  plainly, and tell it what to do instead when a change is genuinely needed.

  There is no TLS pin, unlike UniFi, and that is deliberate: pinning exists to
  make a self-signed LAN certificate trustworthy, and an MSP domain is a public
  host with a publicly trusted certificate, so ordinary CA verification applies
  and is the stronger check. Certificate verification is never disabled.

  Thanks to @lesterktm for the request and the research that started it.

### Fixed

- A native Claude Code install now survives, and is preferred. On some machines
  npm never resolves the platform-specific optional dependency that carries the
  actual claude binary (`@anthropic-ai/claude-code-linux-x64`): the install
  reports success, lands one package instead of two, and leaves a claude that
  cannot start, so the command center service crash-loops. Anthropic's native
  installer works on those boxes, but nothing here could see or keep its result.

  Two things blocked it. The generated systemd unit built its `PATH` from the
  nvm prefix alone, so a native claude in `~/.local/bin` was invisible to the
  service; that directory is now first on the unit's PATH, and on the PATH
  `hh doctor` and `hh login` use, so all three agree on which claude the box
  runs. And `hh update` re-runs the installer weekly, so the unconditional npm
  install recreated its bin link and clobbered any native install on every cron
  run - the same weekly-clobber dynamic the `--allow-scripts` fix had to solve
  one layer up. A working native claude now wins: the npm `claude-code` package
  is skipped entirely while one is present, and it keeps itself updated anyway.

  When there is no native install, the npm result is no longer taken on trust.
  The installer runs it, and if it cannot start, falls back to Anthropic's
  native installer, verifies that, and retires the broken npm copy so exactly
  one claude is left on the box.

  Thanks to @escrima76 for the detailed report.

### Changed

- `hh doctor` prints the path claude was resolved from next to its version.
  When an npm copy and a native copy disagree, which one the box actually runs
  is the first thing worth knowing.

<a id="v1-2-1"></a>

## 1.2.1 (2026-08-15)

Installs on TrueNAS 26 that died on the first line of setup now work.

### Fixed

- The installer no longer aborts when `no_new_privs` is set on the attaching
  shell alone. The preflight read the flag from `/proc/self/status` and stopped
  there, so a TrueNAS web shell or `lxc-attach` session - both of which set the
  flag per session, on containers whose PID 1 is clean - failed immediately
  after `Starting setup...`, with advice to recreate the container as
  privileged. That advice could not have worked: the flag was never a property
  of the container, and on TrueNAS 26 the ID Map Type is fixed at creation, so
  following it cost a full rebuild and changed nothing.

  The flag is now read from `/proc/1/status` and `/proc/self/status`
  separately, because the two mean different things. Set on PID 1, the whole
  container is constrained - including the command center service, which PID 1
  forks - and the install still stops with the privileged-recreate or
  run-in-a-VM advice, which applies there and only there. Set on the shell
  alone, the install continues when it is already root, since nothing has to
  escalate, and stops for a non-root user with the fix that actually works:
  get a shell from PID 1 with `systemd-run --pty --quiet /bin/bash`, or SSH in
  rather than attaching from the host UI. The flag is one-way and cannot be
  cleared, so such a shell has to be replaced, not repaired. If
  `/proc/1/status` cannot be read, the check says nothing rather than guessing.

### Changed

- The README names the web UI's port. It described the installer as finishing
  with "a browser link" without ever saying `3001`, so anyone who scrolled past
  the final banner had nothing to go back to. The address, the `PORT=` override
  in `/etc/homelabhero/cloudcli.env`, and the first-visit steps are now written
  out in the install section.

<a id="v1-2-0"></a>

## 1.2.0 (2026-08-05)

Your router joins the homelab. HomelabHero can now discover a UniFi console
during setup and read it over its local API, so the gateway stops being the one
piece of the network Claude has to guess about.

It is **read-only** and cannot be talked out of it. Reading the router is
enormously useful; letting an agent write to it is not, because the router is
the one device whose failure takes away the access you would need to fix it.

### Added

- `hh scan` looks for your router. Anything at the default gateway or at the
  `.1` of the subnet (`192.168.1.1`, `10.99.0.1`) is fingerprinted, and a UniFi
  console is identified by name and version through its unauthenticated status
  endpoint, falling back to its TLS certificate. The results table gained a
  `ROLE` column, and a found router is called out by name, since it is the one
  device nobody thinks of as "a server to add".
- `hh add-unifi` registers a UniFi console with an API key. Offered directly
  from `hh scan --add` and from step 10 of the installer, so the normal path is
  simply to accept it during setup. Operator- and shell-only, like password
  auth: an API key is a secret being typed, and a secret typed into a chat
  session has already been seen by the LLM.
- `hh unifi <op> [alias]` reads the console: `summary`, `health`, `devices`,
  `clients`, `networks`, `info`, `sites`, `device`, `stats`, `ping`, and a
  read-only `get` escape hatch for any other path under `/proxy/network/`
  (`{site}` and `{siteName}` are substituted for you). The alias may be omitted
  when only one console is registered, which is the usual case.
- `hh overview` and `hh inventory` include the console: WAN and internet health,
  LAN and WiFi status, adopted devices with firmware state, and client counts.
  `hh doctor` and `hh test` check it too.
- A `unifi-ops` skill and a `capabilities/unifi.md` catalog, plus gateway-first
  guidance in `network-diag` and `infra/network.md`. An offline switch or access
  point explains every host behind it, so checking the fabric first saves
  troubleshooting those hosts one at a time.
- `hh repin <alias>` re-pins a console's TLS public key after you legitimately
  change its certificate.

### Security

- **Read-only in three independent places.** The `hh-unifi` broker issues HTTP
  `GET` and has no code path that can `POST`, `PUT`, `PATCH`, or `DELETE`, so no
  prompt and no jailbreak can reconfigure the network through it. Registration
  tells you to mint the key under a **View Only** UniFi admin, so the console
  refuses writes on its own. The ops brain and the skill state the rule plainly
  and redirect to "tell the user what to change, then read it back to confirm".
- The API key never reaches the agent. It lives in the vault (mode 600,
  `hhvault`), and `hh-unifi` hands it to curl through a config file on stdin
  rather than a command-line header, so it never appears in `/proc`, which is
  world readable and would otherwise expose it to the very user the vault exists
  to keep it from.
- The console's TLS public key is pinned on first contact (trust on first use,
  like SSH's `accept-new`) and verified on every later call. A UniFi console
  ships a self-signed certificate, so ordinary CA validation cannot apply; a
  changed certificate now fails closed with instructions rather than quietly
  trusting a new identity.
- `hh-connect` refuses an API-key host with a pointer to `hh unifi`, and
  `hh-provision` refuses to register one at all, so there is no path from the
  chat to a stored credential.

### Fixed

- Registry values may now contain `=`. Both brokers split on the first `=` by
  hand instead of using `IFS='='`, which silently dropped a trailing `=` and so
  truncated the base64 padding of a pinned key into one that could never match.
- `hh scan` no longer aborts when the default route cannot be read. With
  `pipefail`, a missing `ip` or an LXC with no default route turned a lookup
  that is allowed to fail into a fatal one, and the scan produced nothing at
  all.

<a id="v1-1-1"></a>

## 1.1.1 (2026-07-27)

### Changed

- TrueNAS apps are formatted as a name/state/version table in `hh inventory`,
  the same treatment VMs and LXCs got in 1.1.0. They were still printing as raw
  JSON truncated at 3000 characters, so a box with a dozen apps produced an
  unreadable blob, and an empty app list printed a bare `[]`.

### Fixed

- An unreadable middleware response is now reported instead of silently
  producing an empty section. Previously any parse failure was swallowed, so a
  changed API shape would look identical to "nothing is running", which is the
  exact blind spot this reporting exists to remove. A namespace the running
  version does not have is still quiet, since that is normal and expected rather
  than a fault.

<a id="v1-1-0"></a>

## 1.1.0 (2026-07-27)

TrueNAS VMs and LXC containers now show up in the inventory, at parity with how
Proxmox guests have always been reported.

### Added

- `hh inventory` reports TrueNAS VMs and LXC containers. It previously listed
  pools, Docker containers, and apps, but no guests at all, so a VM or LXC on
  the NAS was invisible to every command that builds on inventory.
- Guest reporting covers all three TrueNAS virtualization backends, because the
  middleware namespace changed with the engine:
  - 24.10 and earlier: libvirt VMs only, `vm.*`
  - 25.04 (Fangtooth) and 25.10 (Goldeye): Incus for both VMs and LXC,
    `virt.instance.*`
  - 26: Incus removed, libvirt drives VMs and libvirt_lxc containers, `vm.*`
    again
  Both namespaces are queried and whatever answers is reported, so one binary
  works across all of them with no per-host configuration.
- Version-aware TrueNAS virtualization docs in `capabilities/truenas.md`,
  `infra/truenas.md`, and the `truenas-ops` / `truenas-middleware` skills,
  including a live `core.get_methods` probe so the method surface is read off
  the box rather than assumed.
- A documented gotcha for the 26 Incus-to-libvirt migration: orphaned LXCs and
  VMs that vanish from the UI while their zvols survive under the hidden
  `.ix-virt` dataset. The data is usually intact, so the guidance is to reattach
  the existing zvol rather than delete and rebuild.

### Changed

- TrueNAS guests are formatted as a name/type/state table instead of raw
  truncated JSON, matching the readability of the Proxmox `qm list` and
  `pct list` output:

      docker-vm              VM         RUNNING
      pihole-lxc             CONTAINER  STOPPED

- `hh inventory` section labels on TrueNAS: `# Containers` is now `# Docker`,
  and guests appear under `# VMs / LXCs`. The old label was ambiguous once LXC
  containers entered the picture, since it actually meant Docker.
- The `homelab-triage` skill runs `hh inventory` alongside `hh overview` in step
  one, and states that overview lists no guests on any platform. Previously a
  "state of the homelab" answer could report healthy while a VM or LXC was
  stopped, because overview covers vitals and pool health only.

### Notes

- `hh overview` is unchanged and remains a fast vitals sweep. Guest state comes
  from `hh inventory`.
- If TrueNAS 26 ships LXC under a namespace that is neither `virt.instance` nor
  `vm`, those containers will not be listed yet. Confirm the real name on a 26
  box with the `core.get_methods` probe documented in `capabilities/truenas.md`.

<a id="v1-0-0"></a>

## 1.0.0 (2026-07-18)

Initial release. One command turns a fresh LXC into a homelab command center:
Claude Code plus a web UI, preloaded skills for TrueNAS, Proxmox, Docker, and
networking, and a credential broker that connects to managed hosts over SSH
without exposing secrets to the agent.
