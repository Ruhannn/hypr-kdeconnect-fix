# hypr-kdeconnect-fix

Use your phone as a touchpad and keyboard on Hyprland through KDE Connect.

**What changed in this fork:** [Upstream](https://github.com/gfhdhytghd/hypr-kdeconnect-fix)
provides the mouse and keyboard bridge. This fork restricts it to the native
KDE Connect daemon at `/usr/bin/kdeconnectd`. A matching app ID alone is not
enough. Deskflow, KeePassXC and other clients cannot use this backend.

After [building](#build) and [configuring the portal](#portal-configuration),
pair your phone and open **KDE Connect → your computer → Remote input**.
Swipe to move the pointer, tap to click, or tap the keyboard icon to type.
There is no separate permission prompt. Only pair devices you trust.

KDE Connect already uses `org.freedesktop.portal.RemoteDesktop` for remote
mouse and keyboard input on Wayland. Some compositor-specific portal backends
expose screenshots, screencast, and global shortcuts, but not RemoteDesktop
input. This bridge fills that one missing portal backend interface and injects
events through `zwp_virtual_keyboard_manager_v1` and
`zwlr_virtual_pointer_manager_v1`.

This is a compatibility shim, not a compositor plugin. It was written for
Hyprland, but the core requirement is protocol support; it can also work on
wlroots or protocol-compatible compositors such as sway, river, Wayfire, labwc,
phosh, niri, and Umbriel when their portal routing is configured.

## Status

Implemented:

- relative pointer motion
- absolute pointer motion
- pointer button events
- smooth and discrete scrolling
- keyboard keycode input
- keyboard keysym input with Shift/AltGr resolution through `xkbcommon`
- Keyboard input through the KDE Connect lookup keymap
- libei `ConnectToEIS` sender clients through a minimal `libeis` bridge

Not implemented:

- touchscreen events
- InputCapture/share-input-devices edge capture
- a permission dialog

KDE Connect 26.04+ prefers `ConnectToEIS` on Wayland. This bridge accepts that
path and translates incoming libei pointer, scroll, and keyboard events into the
same virtual-input backend used by the RemoteDesktop `Notify*` methods.

KDE Connect 26.04 and 26.08 type text by looking each character up in the
keymap of the EIS keyboard and sending only the keycode they find, without
modifiers. For KDE Connect sessions the bridge therefore advertises a lookup
keymap in which uppercase letters, AltGr symbols, Latin-1, Latin Extended-A,
common punctuation, Greek, Cyrillic, currency signs and part of Latin
Extended-B each sit on their own key, and turns those keys back into the right
characters. libei limits keyboards to 768 keycodes, so characters outside that
set (for example CJK or emoji) still cannot be typed from these KDE Connect
versions. This fork also uses the keymap on newer KDE Connect versions, so
those character limits apply there too. This avoids a KDE Connect 26.12 issue
where an empty EIS text event disconnects both the keyboard and pointer.

## Dependencies

Build-time:

- CMake
- a C++23 compiler
- Qt 6.5+ Core/DBus
- `pkg-config`
- `wayland-client` 1.20+
- `wayland-scanner`
- `xkbcommon` 1.5+
- system `libeis` 1.6+ and, when building tests, `libei` 1.6+ (optional)
- when suitable system libraries are unavailable: Meson 0.57+, Ninja, Python 3,
  and the Python `jinja2` module to build the bundled libei 1.6.0 submodule

Runtime:

- a Wayland compositor exposing `zwlr_virtual_pointer_manager_v1`
- a Wayland compositor exposing `zwp_virtual_keyboard_manager_v1`
- `xdg-desktop-portal`
- `libeis` when using the system-library build
- KDE Connect with its daemon installed at `/usr/bin/kdeconnectd`

On Arch-like systems the useful package set is roughly:

```sh
sudo pacman -S cmake gcc pkgconf qt6-base wayland libxkbcommon libei xdg-desktop-portal
```

Build this fork from source for the KDE Connect-only policy. The upstream
AUR package does not include this change.

## Build

Clone with submodules, or initialize them in an existing checkout:

```sh
git clone --recurse-submodules https://github.com/Ruhannn/hypr-kdeconnect-fix.git
cd hypr-kdeconnect-fix
# For an existing checkout:
git submodule update --init --recursive
```

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$HOME/.local"
cmake --build build -j"$(nproc)"
ctest --test-dir build --output-on-failure
cmake --install build
```

CMake prefers system libeis/libei 1.6+. If a required library is missing or too
old, it builds the pinned `third_party/libei` submodule with Meson and links it
statically. The bundled build does not install or replace system libraries and
does not require libsystemd/libelogind; upstream tools, documentation and tests
are not built. Our own tests remain enabled by default.

On Debian/Devuan, the additional bundled-build tools can be installed with:

```sh
sudo apt install meson ninja-build python3-jinja2
```

To force the bundled build even when suitable system libraries exist, add
`-DHKCF_USE_BUNDLED_LIBEI=ON` to the CMake configure command. After changing this
option or `BUILD_TESTING`, use a fresh build directory.

This installs:

- `~/.local/bin/hypr-kdeconnect-portal`
- `~/.local/share/xdg-desktop-portal/portals/hypr-kdeconnect.portal`
- `~/.local/share/dbus-1/services/org.freedesktop.impl.portal.desktop.hypr_kdeconnect.service`
- `~/.local/share/systemd/user/hypr-kdeconnect-portal.service`

The default build enables compiler/linker hardening on Linux, including PIE,
RELRO/BIND_NOW, stack protector, and fortify checks when the compiler supports
them.

The systemd user unit uses `RestrictNamespaces=true` and `SystemCallFilter=`
to limit namespace operations and system calls while preserving
[native client verification](docs/deskflow.md#native-client-refused-with-an-empty-app-id).

By default, the generated portal metadata is visible when `XDG_CURRENT_DESKTOP`
is one of `wlroots`, `Hyprland`, `sway`, `Wayfire`, `river`, `phosh`, `niri`,
`labwc`, or `umbriel`. If your compatible compositor uses a different desktop
id, set it at configure time:

```sh
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$HOME/.local" \
  -DHKCF_PORTAL_USE_IN='wlroots;Hyprland;sway;Wayfire;river;phosh;niri;labwc;umbriel;your-desktop-id'
```

## Portal Configuration

Configure `xdg-desktop-portal` to route only RemoteDesktop to this backend, while
leaving your normal portal providers in charge of screenshot, screencast, global
shortcuts, file chooser, and other interfaces.

Hyprland example: `~/.config/xdg-desktop-portal/hyprland-portals.conf`.
If you already have custom preferences, add only the RemoteDesktop line.

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.RemoteDesktop=hypr-kdeconnect
```

niri example:

```ini
[preferred]
default=gnome;gtk;
org.freedesktop.impl.portal.Access=gtk
org.freedesktop.impl.portal.Notification=gtk
org.freedesktop.impl.portal.Secret=gnome-keyring
org.freedesktop.impl.portal.RemoteDesktop=hypr-kdeconnect
```

For other wlroots/protocol-compatible compositors, keep your existing
`portals.conf` defaults and add only:

```ini
org.freedesktop.impl.portal.RemoteDesktop=hypr-kdeconnect
```

Reload user units and restart the portal frontend after changing metadata or
`portals.conf`:

```sh
systemctl --user daemon-reload
systemctl --user restart xdg-desktop-portal
```

If D-Bus already activated an older bridge process, stop the user unit first:

```sh
systemctl --user stop hypr-kdeconnect-portal.service
```

If it was started by plain D-Bus activation instead of systemd, verify the
binary path before killing it:

```sh
pid="$(busctl --user status org.freedesktop.impl.portal.desktop.hypr_kdeconnect 2>/dev/null | awk -F= '/^PID=/{print $2; exit}')"
if [ -n "$pid" ] && [ "$(readlink -f "/proc/$pid/exe" 2>/dev/null)" = "$HOME/.local/bin/hypr-kdeconnect-portal" ]; then
  kill "$pid"
fi
```

## Verification

Check that the public portal frontend exposes RemoteDesktop:

```sh
busctl --user introspect \
  org.freedesktop.portal.Desktop \
  /org/freedesktop/portal/desktop \
  org.freedesktop.portal.RemoteDesktop
```

Check direct virtual pointer injection. These commands will move the pointer in
the current Wayland session:

```sh
hypr-kdeconnect-portal --self-test-motion 120 0
hypr-kdeconnect-portal --self-test-absolute 1440 900
hypr-kdeconnect-portal --self-test-scroll 0 120
hypr-kdeconnect-portal --self-test-scroll-discrete 0 3
```

On Hyprland, you can also check that the compositor sees the virtual devices:

```sh
hyprctl devices | rg 'hypr-kdeconnect|virtual|unknown-device'
```

## How It Works

1. KDE Connect calls the public portal frontend at
   `org.freedesktop.portal.Desktop`.
2. `xdg-desktop-portal` reads `portals.conf` and forwards RemoteDesktop backend
   calls to `org.freedesktop.impl.portal.desktop.hypr_kdeconnect`.
3. This bridge accepts KDE Connect sessions from the portal frontend and starts
   virtual input devices.
4. If KDE Connect calls `ConnectToEIS`, libei events are received through
   `libeis` and translated to the same virtual input path.
5. If a client uses the older RemoteDesktop `Notify*` calls, those are handled
   directly.
6. Pointer events are sent through `zwlr_virtual_pointer_v1`.
7. Keyboard events are sent through `zwp_virtual_keyboard_v1`.

The protocol XML files are included in this repository and compiled with
`wayland-scanner`, so the build does not depend on a local compositor source
tree.

## Security Notes

Compositors that expose the virtual input protocols usually expose them to
trusted local Wayland clients. This bridge does not add a graphical permission
prompt on top of that, so it narrows the D-Bus attack surface instead:

- RemoteDesktop and Session methods are accepted only from the current
  `org.freedesktop.portal.Desktop` owner.
- Sessions are bound to that D-Bus sender and capped in number.
- At session start and EIS connection, the requesting process must run
  `/usr/bin/kdeconnectd` and own `org.kde.kdeconnect` or
  `org.kde.kdeconnect.daemon` on the session bus. This check also applies
  when the portal supplies an empty or `surface-transient` app ID.
- Notify calls are checked against the selected device mask and bounded before
  being forwarded to Wayland.

Use it as a local-session compatibility bridge. Do not install it system-wide on
multi-user machines unless that trust model is acceptable.

## Troubleshooting

If KDE Connect still does not move the pointer:

```sh
busctl --user status org.freedesktop.impl.portal.desktop.hypr_kdeconnect
journalctl --user _COMM=hypr-kdeconnect --since '10 min ago' --no-pager
```

Restart KDE Connect whenever `xdg-desktop-portal` or this backend was
(re)started after `kdeconnectd`. KDE Connect keeps its old RemoteDesktop session
handle and never recreates it, so remote input silently stops and
`xdg-desktop-portal` logs `g_hash_table_lookup: assertion 'hash_table != NULL'
failed` for every movement:

```sh
kquitapp6 kdeconnectd || pkill -x kdeconnectd
kdeconnectd >/dev/null 2>&1 & disown   # or reopen KDE Connect / log in again
```

Then reopen Remote Input on the phone and move your finger once to create a
new session. If it still fails, collect both sides:

```sh
journalctl --user _COMM=hypr-kdeconnect --since '10 min ago' --no-pager
QT_LOGGING_RULES='kdeconnect.plugin.mousepad.debug=true' kdeconnectd
```

If the RemoteDesktop interface is missing from the public frontend, check:

```sh
cat ~/.config/xdg-desktop-portal/hyprland-portals.conf
ls ~/.local/share/xdg-desktop-portal/portals/hypr-kdeconnect.portal
systemctl --user restart xdg-desktop-portal
```

If an old binary keeps running after reinstall:

```sh
systemctl --user stop hypr-kdeconnect-portal.service
pid="$(busctl --user status org.freedesktop.impl.portal.desktop.hypr_kdeconnect 2>/dev/null | awk -F= '/^PID=/{print $2; exit}')"
if [ -n "$pid" ] && [ "$(readlink -f "/proc/$pid/exe" 2>/dev/null)" = "$HOME/.local/bin/hypr-kdeconnect-portal" ]; then
  kill "$pid"
fi
```

## Uninstall

```sh
rm -f ~/.local/bin/hypr-kdeconnect-portal
rm -f ~/.local/share/xdg-desktop-portal/portals/hypr-kdeconnect.portal
rm -f ~/.local/share/dbus-1/services/org.freedesktop.impl.portal.desktop.hypr_kdeconnect.service
rm -f ~/.local/share/systemd/user/hypr-kdeconnect-portal.service
systemctl --user daemon-reload
systemctl --user restart xdg-desktop-portal
```

Also remove the `org.freedesktop.impl.portal.RemoteDesktop=hypr-kdeconnect` line
from your portal configuration (`~/.config/xdg-desktop-portal/hyprland-portals.conf`
on Hyprland) before restarting the portal.
