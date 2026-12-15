# lidmon

Laptop lid + external monitor handling for X11, the way Windows does it. No saved profiles: it works with whatever monitor you plug in.

| Lid    | External monitor | Result                                             | Mode       |
|--------|------------------|----------------------------------------------------|------------|
| open   | connected        | both on, external is primary (extended desktop)    | `extend`   |
| closed | connected        | internal panel off, everything on the external     | `external` |
| any    | none             | internal panel only (closed: logind suspends)      | `internal` |

It re-applies on every lid switch and monitor hotplug, and calls an optional hook so your window manager can move workspaces, restart bars, set the wallpaper, etc.

## Requirements

- X11 with `xrandr`
- `libinput` (lid events) and `udevadm` (hotplug events, part of systemd)
- Read access to the lid input device: add yourself to the `input` group (`sudo usermod -aG input $USER`, then log in again). Without it hotplug still works, lid changes are ignored.

## Install

```sh
git clone https://github.com/d093w1z/lidmon
install -Dm755 lidmon/lidmon ~/.local/bin/lidmon
```

## Usage

```
lidmon [options] apply|watch|status

  apply    set the layout for the current lid/monitor state, then exit
  watch    apply now, then again on every lid switch or monitor hotplug
  status   print lid state, outputs and the mode apply would pick

  -i, --internal OUTPUT   internal panel (default: first connected eDP*/LVDS*/DSI*)
  -p, --position POS      external relative to internal in extend mode:
                          left-of | right-of | above | below (default: right-of)
  -H, --hook CMD          run after every apply as: CMD MODE INTERNAL EXTERNAL
```

Start it from your WM's autostart, e.g. in `bspwmrc` or `~/.xinitrc`:

```sh
lidmon watch --position left-of --hook ~/.config/lidmon/hook &
```

Starting `watch` again replaces the running instance, so it's safe in a WM config that is re-run on restart. The external monitor is the first connected output other than the internal one.

### Hooks

The hook runs after every layout change, with the mode, the internal output and the external output (empty in `internal` mode) as arguments. [`examples/bspwm-hook`](examples/bspwm-hook) moves bspwm desktops between monitors. Start long-running programs from the hook detached (`setsid -f ...`): stopping `lidmon watch` stops its whole process group.

## Lid closed and suspend

lidmon only arranges displays; suspend is up to systemd-logind. With its defaults (`HandleLidSwitch=suspend`, `HandleLidSwitchDocked=ignore`) closing the lid with an external monitor connected keeps the laptop running, and closing it without one suspends. Check what logind thinks:

```sh
busctl get-property org.freedesktop.login1 /org/freedesktop/login1 org.freedesktop.login1.Manager Docked
```

**KVM switches / unplugging with the lid closed:** the moment the monitor goes away logind is no longer "docked", so it suspends, and plugging the monitor back in can't wake the laptop. To keep it running while on AC power, lock instead of suspending (on battery it still suspends):

```sh
sudo mkdir -p /etc/systemd/logind.conf.d
printf '[Login]\nHandleLidSwitchExternalPower=lock\n' | sudo tee /etc/systemd/logind.conf.d/lid.conf
sudo systemctl reload systemd-logind
```

`lock` needs a locker that follows logind's lock signal (e.g. `xss-lock`); use `ignore` if you don't want it to lock.

## Login screen (LightDM)

The login screen runs on its own X server, where `lidmon watch` isn't running yet. Some external monitors (USB display adapters in particular) stay off there, so with the lid closed you get no picture at boot or after signing out. Have LightDM apply the layout before it shows the greeter:

```sh
sudo install -Dm755 lidmon/lidmon /usr/local/bin/lidmon
sudo mkdir -p /etc/lightdm/lightdm.conf.d
sudo tee /etc/lightdm/lightdm.conf.d/20-lidmon.conf <<'EOF'
[Seat:*]
display-setup-script=sh -c 'XDG_RUNTIME_DIR=/run timeout 15 /usr/local/bin/lidmon apply; exit 0'
EOF
```

- The script runs as root: use a root-owned copy, not one in your home directory, and re-install it when you update lidmon.
- Keep the `exit 0`: LightDM stops the display if the script fails.
- It runs once per login screen, so lid or monitor changes made there only take effect after you log in.

## Conflicts

Don't run another tool that also rearranges outputs on hotplug, or they will fight. autorandr's packaged udev rule does this; disable it with `sudo systemctl mask autorandr.service`.
