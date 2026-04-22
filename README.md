# chrome-personas

Isolated Google Chrome instances on KDE Plasma Wayland — one per dedicated Linux user, with a signed per-persona Web Store theme, a `[<Name>] ` window-title prefix, a tinted Chrome icon in the launcher, and opinionated privacy defaults.

![Three personas running side by side](screenshots/screen1.png)

```
  $ chrome-persona list
  NAME               COLOR    HEX       RUNNING  PIDS
  Untrusted          red      #7F4648   no       -
  Personal           yellow   #7F6B2E   no       -
  Work               blue     #3E5B7F   yes      48219,48231,48253
```

## What it does

Each persona runs as its own Linux user account, inside a `bubblewrap` sandbox, with a separate Chrome profile. From the main user's session you launch a persona window that:

- **runs as a different UID** — one Chrome profile can't read another's cookies, history, or `Downloads/` via the OS
- **has its own signed theme** from the Chrome Web Store, picked by color name, with a matching-color tinted Chrome icon in the launcher and taskbar
- **has its own window-title prefix** (`[Personal] YouTube` vs. `[Untrusted] YouTube`) so you never confuse which persona you're typing into
- **comes up with opinionated privacy defaults** — telemetry off, ads APIs off, third-party cookies blocked, notifications/geolocation/camera/mic blocked by default, autofill off, Safe Browsing on (configurable)
- **skips all first-run dialogs** — no sign-in prompt, no "make Chrome default", no data-sharing wizard

The main user's own Chrome is never touched.

## Requirements

- **KDE Plasma 6** (Wayland session)
- **Google Chrome** (`google-chrome-stable`) — tested against 147
- `bubblewrap` (bwrap), `acl` (setfacl), `sudo` (visudo), `systemd` (loginctl, systemctl --user), `util-linux` (runuser)
- `python3` — used to patch Chrome's Preferences file
- `ImageMagick` (`convert`) — used once at install to generate palette icons
- **Network** — on a persona's first launch Chrome downloads its theme CRX from `clients2.google.com`

GNOME and other Wayland compositors are untested; X11 is not supported (the sandbox binds the Wayland socket, not the X server).

## Install

```bash
git clone https://github.com/<user>/chrome-personas.git
cd chrome-personas
sudo ./chrome-persona install
```

`install` is idempotent. It copies itself to `/usr/local/bin/chrome-persona`, writes the sandbox launcher, systemd-user grant service, sudoers rule, and an `Untrusted` persona (red) by default.

## Quick start

```bash
# Add two more personas
sudo chrome-persona add Personal yellow
sudo chrome-persona add Work blue

# Launch (or use the .desktop entries in KDE's app launcher)
chrome-persona launch Personal
chrome-persona launch Work https://github.com

# Introspect
chrome-persona list
chrome-persona colors
```

Available colors: `red`, `yellow`, `blue`, `green`, `orange`, `purple`, `black`, `pink`, `gray`.

## Privacy configuration

`/etc/chrome-personas/privacy.conf` is a self-documenting `KEY=on|off` file. Edit a value, then apply:

```bash
sudo chrome-persona reseed Personal
# or to everything:
sudo chrome-persona reseed --all
```

Close the target persona's Chrome first — Chrome writes `Preferences` on exit and will clobber your change otherwise.

Defaults (`privacy.conf` after `install`):

| Setting | Default | What it controls |
|---|---|---|
| `TELEMETRY_METRICS` | off | Usage stats + crash reports to Google |
| `SPELLCHECK_SERVICE` | off | Typed text to Google for spellcheck |
| `SEARCH_SUGGEST` | off | Keystrokes to default search engine |
| `ALTERNATE_ERROR_PAGES` | off | Google fallback page on DNS errors |
| `TRANSLATE` | off | "Translate this page" bar |
| `PASSWORD_LEAK_DETECTION` | off | Saved passwords → Google pwned-password check |
| `NETWORK_PREDICTION` | off | DNS prefetch / preconnect |
| `SAFE_BROWSING` | **on** | Malware/phishing warnings (URL hashes → Google) |
| `PRIVACY_SANDBOX` | off | Topics / FLEDGE / Ad Measurement APIs |
| `BLOCK_THIRD_PARTY_COOKIES` | on | Block 3P cookies everywhere |
| `BLOCK_NOTIFICATIONS` | on | Default "block" for notification permission |
| `BLOCK_GEOLOCATION` | on | Default "block" for location permission |
| `BLOCK_CAMERA` | on | Default "block" for camera permission |
| `BLOCK_MIC` | on | Default "block" for microphone permission |
| `BACKGROUND_MODE` | off | Chrome lingering after last window closes |
| `AUTOFILL` | off | Form autofill, credit cards, saved-password service |

## Architecture (brief)

```
main user (seed, UID 1000)                 persona user (chrome-personal, UID 1005)
 │                                          │
 │  chrome-persona launch Personal          │
 │   └─ sudo -u chrome-personal ─────────▶  │
 │                                          │
 │                                          ▼
 │                                         chrome-bwrap    (bubblewrap sandbox)
 │                                          │
 │  /run/user/1000/wayland-0  ◀──(ACL)────  │  bind-mounted at /run/user/1005/wayland-0
 │                                          │
 │                                          ▼
 │                                         google-chrome-stable
 │                                          │  reads /opt/google/chrome/extensions/
 │                                          │    overlaid with Personal's theme ID
 │                                          │  reads ~/.config/google-chrome/
 │                                          │    (isolated, per-UID)
```

Key mechanisms:

1. **Socket ACLs.** A systemd-user service (`chrome-persona-grant.service`) runs `setfacl` on the main user's `wayland-0`, `pipewire-0`, and `pulse/native` so each persona UID can open them.
2. **bwrap sandbox.** Mount-namespaced view of the host: `/usr`, `/etc`, `/opt` read-only, persona `$HOME` writable, and a per-persona overlay on `/opt/google/chrome/extensions/` so each persona sees only its own theme.
3. **Chrome Web Store themes.** On first launch Chrome reads `/opt/google/chrome/extensions/<theme-id>.json` and fetches the signed CRX from Google. No local CRX signing needed.
4. **Window-title prefix.** A one-file content-script extension per persona, loaded via `--load-extension`, prepends `[<Name>] ` to `document.title` on every page.
5. **Launcher icons.** `install` runs ImageMagick to render a tinted silhouette of the Chrome logo per palette color at `/usr/local/share/chrome-personas/icons/<color>.png`, referenced by `Icon=` in each persona's `.desktop` file.
6. **Decoration layout.** Chrome's Wayland client-side-drawn frame reads button order from GSettings (`org.gnome.desktop.wm.preferences/button-layout`); persona users have an empty dconf DB, so `_add` writes that key via `gsettings set` against the persona's linger-started user-bus.

Full architecture notes and dead-end design decisions live in [CLAUDE.md](CLAUDE.md).

## Trust model

- A persona Chrome **can't read** the main user's files or any other persona's files through the OS (different UIDs, sandbox-isolated filesystem).
- A persona Chrome **can** talk to the Wayland compositor the same as any other client — it can see its own window's contents, request screenshots via `xdg-desktop-portal` if you install it, etc. This is not a compartment against a malicious compositor.
- A persona Chrome **has network access** (bwrap runs with `--share-net`). Network-level isolation (e.g., per-persona VPN) is out of scope.
- The main user can launch any persona via a sudoers NOPASSWD rule restricted to `/usr/local/bin/chrome-bwrap` for each persona UID. One-way: a persona user cannot execute anything as the main user.
- The main user is **fully trusted** by all personas — they can read the personas' profiles (`/home/chrome-*/`) as root. These are compartments against *websites you don't trust*, not against your own admin account.

## Command reference

| Command | Description |
|---|---|
| `chrome-persona install` | One-time setup. Creates `/etc/chrome-personas/`, generates palette icons, writes `chrome-bwrap`, installs the systemd-user grant service, and creates a default `Untrusted` persona (red). |
| `chrome-persona add <Name> <color>` | Create a persona. `color` must be one of the palette names. |
| `chrome-persona remove <Name>` | Kill any running Chrome for that persona, delete the Unix user, remove the sudoers entry and `.desktop` file. Prompts before wiping `/home/chrome-<name>`. |
| `chrome-persona list` | Show personas with color, hex, running state, and PIDs. |
| `chrome-persona launch <Name> [url…]` | Open Chrome as that persona. Does a one-time bootstrap (warmup + pref seeding + theme registration) on first launch. |
| `chrome-persona reseed <Name>\|--all` | Re-apply `privacy.conf` settings and regenerate the title-prefix extension. |
| `chrome-persona colors` | List the palette. |
| `chrome-persona version` | Print version. |
| `chrome-persona help` | Full help. |

## Troubleshooting

**"first launch for 'X' — bootstrapping profile… warmup did not create Preferences; theme will install on next launch"**
Headless-Chrome warmup failed (probably no network or Chrome taking too long). The theme will still install on the next real launch — just re-run the `launch` command.

**Chrome window only shows the close button, no minimize/maximize**
Persona's dconf DB is missing the button-layout key. Fix:
```bash
uid=$(id -u chrome-<name>)
sudo -iu chrome-<name> env \
  XDG_RUNTIME_DIR=/run/user/$uid \
  DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$uid/bus \
  gsettings set org.gnome.desktop.wm.preferences button-layout 'icon:minimize,maximize,close'
```
This is run automatically by `_add` and `reseed`, but a freshly-lingered persona's dbus daemon may not have activated the first time.

**`bwrap: Can't find source path /run/user/1000/wayland-0: Permission denied`**
The persona user doesn't have an ACL on the main user's Wayland socket. Run the grant script as the main user:
```bash
/usr/local/bin/chrome-persona-grant
```
The grant service only fires on `graphical-session.target`; a fresh `add` triggers it, but if it fails silently you may need to run it by hand.

**Theme didn't install (frame is still default gray)**
Chrome fetches the CRX on first launch. Requires network. Also: Chrome Web Store theme IDs sometimes get republished. If a theme vanishes, edit the `THEME_IDS` table in `/usr/local/bin/chrome-persona` and re-run `add` (or reseed).

**Title prefix doesn't appear on internal pages**
Chrome's content scripts don't run on `chrome://` or `chrome-extension://` URLs by design. The prefix is applied only to web content.

## Limitations

- KDE Plasma Wayland only. Other compositors are untested; X11 is not supported.
- One Chrome Default profile per persona (no profile switcher within a persona).
- System-wide Chrome policies in `/etc/opt/chrome/policies/managed/` apply to persona Chromes too — override them there, not per-persona.
- Themes must be Chrome Web Store entries available to the update server. Custom/self-signed themes aren't supported.

## Layout

```
chrome-persona    # the CLI (bash, ~850 lines)
CLAUDE.md         # architecture notes and dead-end design decisions
README.md         # this file
```

## License

TBD — pick something (MIT suggested) before publishing.
