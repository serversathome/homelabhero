# Installing and adding machines

How to get HomelabHero onto a box, how to keep it current, and the two ways to
register the machines it will manage.

[← back to the README](../README.md)

## Install and update

On a fresh Ubuntu 26.04 LXC, run one command. (The installer is Ubuntu/Debian
only: it uses `apt`, `systemd`, and `visudo`. It has not been tested on other
distros.) A new LXC usually has only a root user and no curl, so this installs
curl first (drop the `apt` part if you already have curl; add `sudo` in front of
`apt` if you run as a non-root user):

    apt update && apt install -y curl && \
      curl -fsSL https://raw.githubusercontent.com/serversathome/homelabhero/main/install.sh | bash

Then just answer the prompts. The script installs everything, walks you through
signing Claude in once, finds and adds your servers, and finishes by handing you
a browser link.

When it finishes, open the web UI in your browser on **port 3001**:

    http://<your-lxc-ip>:3001

The installer prints that exact address with the IP filled in as its last line.
(3001 is the default; if you changed `PORT=` in `/etc/homelabhero/cloudcli.env`,
use that port instead.) On your first visit, create your web login, open the
`homelab-ops` project, and, if it asks, click the gear icon and turn tools on.

From that point on you live in the web UI and talk to Claude in plain language
("how is everything doing", "what's running", "restart jellyfin"). You do not
need to remember any commands.

The `hh` commands (see the [command reference](commands.md)) still exist for
power users and are available in the web UI's built-in terminal, but the normal
experience is the browser.

### The port, and keeping the UI off the LAN

The web UI listens on port 3001 on every interface, over plain HTTP, because a
fresh LXC on a home LAN is the common case. Both are set in
`/etc/homelabhero/cloudcli.env`, which the installer never overwrites:

    PORT=3001
    HOST=0.0.0.0

Change either, then `sudo systemctl restart homelab-cc`. `HOST=127.0.0.1` binds
it to the LXC alone, which is the setting to use when something else terminates
TLS in front of it. Any reverse proxy works, with one requirement: the web
terminal and the chat both run over WebSockets, so the proxy must pass those
through (`proxy_http_version 1.1` plus the `Upgrade` and `Connection` headers
in nginx; Caddy and Traefik do it by default). If the LAN is not fully trusted,
put the UI behind TLS, a VPN such as the NetBird mesh, or a Cloudflare Access
policy; the web login alone is not a strong boundary.

### Updating to the latest code

You do not have to do anything. Updates arrive on their own: the weekly job runs
`hh update`, and you can run it yourself any time to force the latest right now:

    hh update

That is the one command. It pulls the latest HomelabHero, re-runs the installer
non-interactively to refresh everything (CLI and broker, skills, `CLAUDE.md`,
capability docs, Node/npm at the latest LTS, Claude Code and the claudecodeui
package, the service), then patches the OS and runs a health check. It is a
**reinstall, not a reconfigure** and fully idempotent: it keeps your users, your
credentials, your registered hosts (your `hh list` is left exactly as-is), and
your ops notes, and skips Claude sign-in if you are already signed in. See
[Staying up to date](updating.md#staying-up-to-date-with-homelabhero-itself)
for exactly what it does and does not touch.

If you are onboarding a box that predates self-update (no
`/etc/homelabhero/install.conf`), run the install one-liner once to enable it,
after which `hh update` maintains it:

    apt update && apt install -y curl && \
      curl -fsSL https://raw.githubusercontent.com/serversathome/homelabhero/main/install.sh | bash

To see which version you are on and what changed between releases:

    hh version

[CHANGELOG.md](../CHANGELOG.md) explains every release: what was added, what
changed, and anything worth knowing before you update.

### Using an API instead of a Claude subscription

The installer signs Claude Code in with a Claude subscription, but it can run
on an Anthropic API key or any Anthropic-compatible endpoint instead. Claude
Code applies the `env` block of the agent user's own `~/.claude/settings.json`
to every session (the web UI, its terminal, and `hh login`), and HomelabHero
never writes that file, so the setting survives `hh update`. As root on the
LXC:

    sudo -u hhagent mkdir -p ~hhagent/.claude
    sudo -u hhagent tee ~hhagent/.claude/settings.json >/dev/null <<'EOF'
    {
      "env": {
        "ANTHROPIC_BASE_URL": "https://your-endpoint.example.com",
        "ANTHROPIC_AUTH_TOKEN": "your-token",
        "ANTHROPIC_MODEL": "your-model",
        "ANTHROPIC_DEFAULT_OPUS_MODEL": "your-model",
        "ANTHROPIC_DEFAULT_SONNET_MODEL": "your-model",
        "ANTHROPIC_DEFAULT_HAIKU_MODEL": "your-model"
      }
    }
    EOF
    sudo chmod 600 ~hhagent/.claude/settings.json
    sudo systemctl restart homelab-cc

For a plain Anthropic API key, the `env` block is just
`"ANTHROPIC_API_KEY": "sk-ant-..."`. If the file already exists, add the
`env` block to it rather than replacing it. Do this before the installer
reaches step 9 (or re-run it afterwards) and it skips the sign-in step.

The three `ANTHROPIC_DEFAULT_*_MODEL` lines matter on a custom endpoint: the
web UI always asks for a model by alias (`opus`, `sonnet`, `haiku`), and these
say what each alias means there. Without them an alias resolves to a built-in
Claude model ID your endpoint may not serve. The Haiku one is also what
background tasks use (it replaces the deprecated `ANTHROPIC_SMALL_FAST_MODEL`).
On Anthropic's own API with a plain key, leave all four out.

Things to know:

- **OpenAI-compatible servers** (Ollama, vLLM, LM Studio, OpenRouter's OpenAI
  API) are not Anthropic-compatible on their own. Put a translating proxy such
  as [LiteLLM](https://docs.litellm.ai/) in front and point
  `ANTHROPIC_BASE_URL` at the proxy. Anthropic does not support running
  Claude Code against non-Claude models through any gateway, so this is at
  your own risk: expect some features to be missing, and take problems to the
  proxy or the model, not to Claude Code.
- **The model matters.** The skills, `CLAUDE.md`, and the permission rules are
  written for and tested with Claude. The credential boundary does not depend
  on the model (the vault is unreadable by the agent user whatever runs as
  it), but how well another model follows the skills and sticks to `hh run`
  is on that model.
- **The token is readable by the agent user**, the same as the subscription
  token in `~hhagent/.claude/.credentials.json` is. Use a key you can revoke
  and, where the provider allows it, cap its spend.
- To go back to a subscription, remove the `env` entries, restart
  `homelab-cc`, and run `hh login`.

## Discovery (point and click)

`hh scan` sweeps your subnet (auto-detected, or pass a CIDR) for live management
endpoints and guesses what each is (Proxmox on 8006, SSH on 22, and so on), marking
which are already registered. `hh scan --add` turns that into a picker: choose the
numbers you want and it walks you through registering each, pre-filling the address
and platform.

It also looks for your **router**. Anything sitting at your default gateway or at
the `.1` of the subnet (`192.168.1.1`, `10.99.0.1`, and so on) gets fingerprinted,
and a UniFi console is identified by name and version:

    #    IP               OPEN PORTS           GUESS            ROLE      REGISTERED?
    1    10.99.0.1        22,80,443            unifi            gateway   new
    2    10.99.0.20       22,443               truenas?/linux   -         registered

    Found your router: a UniFi OS console running Network 9.0.114 at 10.99.0.1

Pick it during install (step 10) or any time after, and it registers with an API
key instead of SSH. This is the [UniFi integration](integrations/unifi.md).

## Adding servers from the UI

You do not have to shell in to add machines. Just ask Claude in the browser, e.g.
"add my TrueNAS at 10.0.0.20". Claude runs `hh provision`, which registers the
host and generates a keypair in the vault, then hands you the public key to paste
into the target's admin UI (TrueNAS user SSH keys, Proxmox authorized_keys, a
Linux authorized_keys, or a MikroTik's `/user ssh-keys import`). No password
ever passes through the chat, and the agent never sees the private key.
`hh test <alias>` confirms it once the key is installed. Password-based
onboarding stays in the shell-only `hh add-host` for an admin, since a password
cannot be handled safely in an LLM session.

Something not working? See [troubleshooting](troubleshooting.md).
