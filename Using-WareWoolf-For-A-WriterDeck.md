WareWoolf runs happily on a desktop computer, but it was built for a writerDeck: a machine that does nothing but write. That is why it works without a mouse, why it can email drafts to you, and why on Linux it carries the few pieces of an operating system a writer still needs when there is no desktop behind it.

This page explains what a writerDeck is, what WareWoolf gives you on one, and then, in two ways, how to turn a Raspberry Pi into a device that boots straight into WareWoolf. The quick way is a script that does every step for you. The long way lists every command so you can do it by hand, understand what the script did, or fix it when something goes wrong.

## What Is a writerDeck?

A writerDeck is a device dedicated specifically and solely to writing. Technically, a typewriter is an analog writerDeck. But usually we mean some sort of computerized word processor, such as the Astrohaus Freewrite or the Alphasmart Neo, to name two of the most popular mass-produced versions. But these tend to be either too expensive or too limited for many writers, so many of us build our own.

The term "writerDeck" comes from "cyberDeck". People argue over what counts as a cyberDeck, but in practice it basically means "a weird cobbled together computer, usually without a mouse and usually homemade, often with a retro-futuristic, cyberpunk vibe." So a writerDeck is just a cyberDeck dedicated to writing.

For more on writerDecks, see <https://www.writerdeck.org>.

## Why Would Anyone Want One? Why Not Just Use a Computer?

One major reason is distraction. If your writing machine is also your video watching machine, you may find it difficult to get much writing done. When you use a writerDeck, you can only do one thing: write.

A second reason is pleasure. If a significant focus of your life is on writing, and much of your day is spent writing, then having a beautiful, dedicated device for doing it is very nice!

A third reason is because they are fun to design and build.

## What WareWoolf Does for a writerDeck

On a machine with no desktop, WareWoolf's menu *is* the machine's interface. These are the pieces that exist for that situation. Most of them are Linux-only, because on Windows and Mac you already have a desktop for all of this.

| Feature | Where | What it is for |
| --- | --- | --- |
| Full-screen kiosk window | Automatic on Linux | WareWoolf fills the screen with no title bar or borders, so a bare window manager is all it needs underneath. |
| [Wi-Fi Manager](Wi‐Fi-Manager) | Tools > Wi-Fi Manager (Ctrl+W, Linux only) | Turn Wi-Fi on and off, see your connection and IP address, and join a new network with a password. Needs NetworkManager; see below. |
| [Battery Display](Battery-Display) | File > Settings > Display Battery Charge (Linux only) | A small charge readout in the corner, turning red below 10%. |
| File > Reboot | File menu (Linux only) | Restart the machine from inside WareWoolf, after the usual unsaved-changes prompt and auto-backup. See the end of this page. |
| [File Manager](File-Manager) | File > File Manager (Ctrl+Shift+F) | Rename, move, copy, delete and unzip files without a desktop file browser. |
| [Send Via Email](Send-Via-Email-Function) | File > Send via Email (Ctrl+Alt+E) | Back up a chapter, the compiled book, or the whole zipped project to your inbox at the end of a session. |
| [Shortcut Helper](Shortcut-Helper) | Ctrl+H | Rebind any shortcut, including the odd keys a home-built keyboard sends. |
| Check For Updates | Help > About | On Linux this hands you the new .deb to install yourself; see "Updating WareWoolf" below. |

## What You Need

* A Raspberry Pi 3, 4, 5, Zero 2 W, or any other 64-bit Pi. WareWoolf's current releases are 64-bit only. (A 32-bit Pi can still run v2.3.1, the last release with an armv7l build.)
* A microSD card, a screen, and a keyboard.
* **Raspberry Pi OS Lite (64-bit)**, Bookworm or newer. "Lite" means no desktop, which is the point. Bullseye works too but does not come with NetworkManager, which the Wi-Fi Manager needs; the script and the manual steps both cover that.
* A network connection during setup, to download packages and WareWoolf. Wi-Fi configured in the Imager is fine.
* Optional but very handy: a second computer to SSH in from, so you can paste commands instead of typing them at the Pi.

The same recipe works on any Debian-family machine with no desktop, such as an old laptop with Debian installed and the desktop task left out. The only Pi-specific parts are `raspi-config` and the Imager, and the script falls back to the plain Debian way when `raspi-config` is not there.

## The Basic Approach

**OS with no desktop** + **display server** + **window manager** + **your app** = a single-app device.

In this case, that means:

```
Raspberry Pi OS Lite + Xorg + Matchbox + WareWoolf
```

Xorg draws to the screen. Matchbox is a tiny window manager whose only job here is to give WareWoolf's window the keyboard. WareWoolf is started as the *last* thing X runs, so when you close it, X exits too, and you are back at a console (or the machine turns itself off, if you prefer).

## The Quick Way: The Setup Script

The WareWoolf repository includes [`scripts/setup-writerdeck.sh`](https://github.com/brsloan/warewoolf/blob/main/scripts/setup-writerdeck.sh), which does every step in the manual section below.

### 1. Install Raspberry Pi OS Lite

Use the [Raspberry Pi Imager](https://www.raspberrypi.com/software/). Choose **Raspberry Pi OS Lite (64-bit)**. In the Imager's settings (the gear, or "Edit Settings" when asked), set a username and password, your Wi-Fi network, and enable SSH. Write the card, put it in the Pi, and boot.

### 2. Log in

Either at the Pi's own keyboard, or from another computer:

```sh
ssh yourname@raspberrypi.local
```

### 3. Download the script and read it

```sh
curl -fsSLO https://raw.githubusercontent.com/brsloan/warewoolf/main/scripts/setup-writerdeck.sh
less setup-writerdeck.sh
```

(Press `q` to leave `less`.) Reading the source is the only real check on a script you are about to give `sudo` to. Nothing the script prints about itself, including the dry run below, can substitute for it, because a script that meant you harm would print whatever you wanted to hear. This one is a few hundred lines with comments on every step, and it is short on purpose.

### 4. Preview it on your machine

```sh
bash setup-writerdeck.sh --dry-run
```

Once you trust the script, this shows what it will do on *this* machine: which architecture it detected, which release it will fetch, what it will write to `~/.xinitrc` and `~/.bash_profile` with your username filled in, and whether it thinks a desktop is installed. It changes nothing, and it runs on any machine, so you can see the plan on your laptop first. It is a preview, not a proof: it is the script describing itself.

### 5. Run it

```sh
bash setup-writerdeck.sh
```

Run it as your ordinary user, not with `sudo`; it asks for your password itself where it needs root. Installing Xorg on a fresh Lite image is the slow part, several minutes on an older Pi.

### 6. Reboot

```sh
sudo reboot
```

The Pi comes back up, logs you in, and opens WareWoolf. That's it.

### Options

| Option | Effect |
| --- | --- |
| `--poweroff-on-exit` | Shut the machine down when you close WareWoolf, instead of dropping to a console. |
| `--keep-cursor` | Leave the mouse pointer visible. By default it is hidden, since a writerDeck rarely has a mouse. |
| `--network-manager` | Install NetworkManager and switch to it, so the Wi-Fi Manager works on Bullseye. Not needed on Bookworm or newer, which already use it. |
| `--deb PATH` | Install a .deb you already have instead of downloading the latest release. Use this when the Pi has no internet, or for an older version. |
| `--version 3.0.0` | Download a specific release instead of the latest. |
| `--no-autologin` | Do not set console autologin. You will type your username and password at each boot before WareWoolf opens. |
| `--reboot` | Reboot as soon as it finishes. |
| `--dry-run` | Print the plan and change nothing. |
| `--force` | Carry on even though a desktop appears to be installed. See the warning below. |

For example, a deck that turns itself off when you close the app, on an older Bullseye image:

```sh
bash setup-writerdeck.sh --poweroff-on-exit --network-manager --reboot
```

### What it changes

* Installs the `xorg`, `matchbox-window-manager`, `x11-xserver-utils`, and `curl` packages, and the WareWoolf .deb.
* Sets console autologin for your user (the same as `raspi-config` > System Options > Boot > Console Autologin).
* Writes `~/.xinitrc`. Any existing one is copied to `~/.xinitrc.bak-DATE` first.
* Adds a block to `~/.bash_profile` between the lines `# >>> warewoolf writerdeck >>>` and `# <<< warewoolf writerdeck <<<`. Anything else in that file is left alone, and running the script again replaces only that block.
* With `--network-manager`, installs `network-manager` and switches the Pi to it.

### Undoing it

Delete the marker block from `~/.bash_profile`, delete `~/.xinitrc`, and set `raspi-config` > System Options > Boot back to "Console" (no autologin). WareWoolf, Xorg and Matchbox can be removed with `sudo apt-get remove warewoolf xorg matchbox-window-manager` if you want them gone.

> [!WARNING]
> The script is for a Pi OS **Lite** image. It stops if it finds a desktop or a display manager installed, because on a desktop image the display manager owns the screen and the console-autologin approach fights it. If you want a single-app device, start from a Lite image rather than forcing it.

## The Long Way: Every Command, By Hand

This is exactly what the script does, in the same order, with what each step is for and how to check it worked. Do these at the Pi's keyboard or over SSH, logged in as your ordinary user.

### 1. Install the OS

Write **Raspberry Pi OS Lite (64-bit)** to the card with the Raspberry Pi Imager, setting your username, password, Wi-Fi and SSH in the Imager's settings. Boot the Pi and log in.

If you skipped the Imager settings, you can do the same things afterwards:

```sh
sudo raspi-config
```

System Options > Wireless LAN for Wi-Fi, and Interface Options > SSH to turn SSH on.

### 2. Update the package lists

```sh
sudo apt-get update
```

### 3. Install Xorg, Matchbox, and xset

```sh
sudo apt-get install -y xorg matchbox-window-manager x11-xserver-utils
```

`xorg` is the display server plus its drivers and `startx`. `matchbox-window-manager` is the window manager. `x11-xserver-utils` provides `xset`, used below to stop the screen from blanking. This is the slow step: a Lite image has almost none of the dependencies, so expect several minutes and a few hundred megabytes.

Check:

```sh
which startx matchbox-window-manager xset
```

should print three paths.

### 4. Install WareWoolf

WareWoolf is not in the Debian or Raspberry Pi repositories, so you install its .deb file directly. Get the current one from the [releases page](https://github.com/brsloan/warewoolf/releases): the file named `warewoolf_<version>_arm64.deb` for a 64-bit Pi, or `_amd64.deb` for an ordinary PC.

To download it on the Pi itself, ask GitHub for the latest release and pull out the arm64 asset's address:

```sh
DEB_URL=$(curl -fsSL https://api.github.com/repos/brsloan/warewoolf/releases/latest \
  | grep -o '"browser_download_url": *"[^"]*_arm64\.deb"' \
  | sed 's/.*"\(https[^"]*\)"/\1/')
echo "$DEB_URL"
curl -fL -o /tmp/warewoolf_arm64.deb "$DEB_URL"
```

Or download it on another computer and copy it over:

```sh
scp warewoolf_3.0.0_arm64.deb yourname@raspberrypi.local:/tmp/
```

Then install it with `apt-get` rather than `dpkg`, so the dependencies WareWoolf needs are installed with it. The path must start with `/` or `./`, or apt will look for a package called that instead:

```sh
sudo apt-get install -y /tmp/warewoolf_arm64.deb
```

Check:

```sh
which warewoolf
```

should print `/usr/bin/warewoolf`.

### 5. Log in automatically at boot

Without this, every boot stops at a login prompt and you have to type your username and password before anything else happens. The original version of this page left this step out, and it is the most common reason "it boots to a login prompt instead of the app."

On a Pi:

```sh
sudo raspi-config nonint do_boot_behaviour B2
```

`B2` is "Console Autologin", the same thing as `sudo raspi-config` > System Options > Boot / Auto Login > Console Autologin.

On a plain Debian machine with no `raspi-config`, this is what that option does underneath, with your own username in place of `yourname`:

```sh
sudo systemctl set-default multi-user.target
sudo mkdir -p /etc/systemd/system/getty@tty1.service.d
sudo tee /etc/systemd/system/getty@tty1.service.d/autologin.conf > /dev/null <<'EOF'
[Service]
ExecStart=
ExecStart=-/sbin/agetty --autologin yourname --noclear %I $TERM
EOF
```

### 6. Tell X what to run: `~/.xinitrc`

When you run `startx`, X reads `~/.xinitrc` and runs it. When the last command in it finishes, X exits. So the file starts the window manager in the background, runs WareWoolf in the foreground, and cleans up when WareWoolf closes.

Create the file:

```sh
cat > ~/.xinitrc <<'EOF'
#!/bin/sh
# Keep the screen from blanking or sleeping while you sit and think.
xset s off
xset s noblank
xset -dpms

# A window manager, so WareWoolf's window gets focus and the keyboard.
matchbox-window-manager &
wm_pid=$!

# WareWoolf, full screen, until you exit it (File > Exit, or Ctrl+Shift+X).
warewoolf

# Then take the window manager down with it, so X exits instead of
# leaving an empty black screen.
kill "$wm_pid"
EOF
```

If you would rather the machine turned itself off when you close WareWoolf, add one more line at the end:

```sh
echo 'systemctl poweroff' >> ~/.xinitrc
```

`systemctl poweroff` (rather than `sudo shutdown`) works without a password because you are logged in at the machine's own console, which is exactly the case systemd allows it for. But think twice before adding it: if WareWoolf ever fails to start, the machine will power itself off a moment after every boot, and you will have to SSH in quickly or edit the card on another computer to fix it. Leaving it out means closing WareWoolf drops you to a shell prompt instead, which is the safer place to be while you are still tinkering. File > Reboot inside WareWoolf covers the restart case either way.

Now test it, at the Pi's keyboard (not over SSH):

```sh
startx
```

WareWoolf should open full screen, alone, with no desktop. Close it (Ctrl+Shift+X) and you should be back at the prompt.

### 7. Start X at login: `~/.bash_profile`

`~/.bash_profile` runs every time you log in. This block runs `startx` only when you are logging in at the first console of the machine itself, so an SSH login still gives you a normal shell:

```sh
cat >> ~/.bash_profile <<'EOF'
# >>> warewoolf writerdeck >>>
if [ -z "$DISPLAY" ] && [ "$(tty)" = /dev/tty1 ]; then
    startx -- -nocursor
    echo
    echo "WareWoolf has closed. Type startx to open it again,"
    echo "sudo poweroff to shut the machine down, or exit to log out."
fi
# <<< warewoolf writerdeck <<<
EOF
```

`-- -nocursor` hides the mouse pointer. If you do use a mouse, write `startx` on its own instead.

Notice that `startx` is *not* run with `exec`, as older versions of this page had it. With autologin on, `exec startx` means that closing WareWoolf ends your login, the console logs you straight back in, and WareWoolf reopens: an app you can never get out of. Without `exec`, closing WareWoolf leaves you at a shell prompt, and `exit` from that prompt is what logs you out and reopens the app.

### 8. Reboot

```sh
sudo reboot
```

The Pi should boot, log you in, and open WareWoolf.

### 9. NetworkManager, for the Wi-Fi Manager

WareWoolf's Wi-Fi Manager talks to NetworkManager through `nmcli`. Raspberry Pi OS **Bookworm** (October 2023) and newer use NetworkManager already, so there is nothing to do. Check:

```sh
systemctl is-active NetworkManager
```

If that prints `active`, you are done. On **Bullseye**, which uses `dhcpcd` instead, install NetworkManager and switch to it:

```sh
sudo apt-get install -y network-manager
sudo apt-get install -y --only-upgrade raspi-config
sudo raspi-config nonint do_netconf 2
```

`do_netconf 2` is Advanced Options > Network Config > NetworkManager in the `raspi-config` menus, and needs a recent enough `raspi-config` to have that option, hence the upgrade line first. Switching network stacks may drop an SSH session and forget the Wi-Fi password, so do this last, at the Pi's keyboard if you can, and reconnect afterwards through WareWoolf's own Wi-Fi Manager.

## Living With It

### Getting to a terminal

Everything on the Pi is still there behind WareWoolf. To reach it:

* **Close WareWoolf** with Ctrl+Shift+X, and you land at a shell prompt on the console (unless you chose poweroff-on-exit). `startx` reopens WareWoolf.
* **SSH in** from another computer.

### Rebooting and shutting down

On Linux, the File menu ends with a **Reboot** item (it isn't there on Windows or Mac, where you already have a desktop to do it from). On a writerDeck that boots straight into WareWoolf, this is usually the only way to restart the machine without leaving your manuscript for a terminal.

It behaves exactly like Exit, except that the machine comes back: if you have unsaved changes you are asked about them first, and if you have auto-backup switched on, the backup runs before anything shuts down. There is no keyboard shortcut for it, on purpose.

If your system refuses the reboot, some setups only allow it for an administrator, WareWoolf will tell you what it said rather than appearing to do nothing.

To shut down rather than reboot, either set up poweroff-on-exit as above, or close WareWoolf and type `sudo poweroff`.

### Updating WareWoolf

The Check For Updates button in Help > About tells you when a new version is out. On Linux it cannot install it for you, so: close WareWoolf, and at the console (or over SSH) download the new .deb and install it the same way as in step 4:

```sh
curl -fL -o /tmp/warewoolf_arm64.deb "$(curl -fsSL https://api.github.com/repos/brsloan/warewoolf/releases/latest | grep -o '"browser_download_url": *"[^"]*_arm64\.deb"' | sed 's/.*"\(https[^"]*\)"/\1/')"
sudo apt-get install -y /tmp/warewoolf_arm64.deb
startx
```

Or run the setup script again: it reinstalls the latest release and leaves everything else as it was.

### Email passwords on a deck

A Lite image has no keyring service, so WareWoolf has nowhere secure to hand your Gmail app password to. When you save it, tick **Protect With Passphrase?** in the Send dialog, as the [Send Via Email](Send-Via-Email-Function) page explains. WareWoolf will ask for the passphrase once per session.

### Screen blanking

The `xset` lines in `~/.xinitrc` stop X from blanking the screen after ten minutes of sitting still. If you would like it to blank, to save a battery, delete those three lines, or set your own timeout with `xset s 600` for ten minutes.

## Troubleshooting

**It boots to a login prompt, not WareWoolf.** Autologin is not set. Do step 5 of the long way, or `sudo raspi-config` > System Options > Boot / Auto Login > Console Autologin.

**It logs in but just sits at a shell prompt.** The `~/.bash_profile` block is missing or not running. Check `cat ~/.bash_profile`, and that you are on the first console (`tty` should print `/dev/tty1`). If you have a `~/.profile` but Bash is finding a `~/.bash_profile` you did not expect, remember Bash reads only the first of `~/.bash_profile`, `~/.bash_login`, `~/.profile` that exists.

**`startx` gives a black screen and returns.** Run `cat ~/.local/share/xorg/Xorg.0.log | grep EE` for X errors. If X starts but WareWoolf does not, SSH in from another computer and run `DISPLAY=:0 warewoolf` to see what it prints. A "sandbox" error means the Chromium sandbox could not start; that should not happen on Pi OS, but `sudo chmod 4755 /usr/lib/warewoolf/chrome-sandbox` is the standard fix.

**WareWoolf closes and immediately reopens.** `~/.bash_profile` has `exec startx` in it. Remove the `exec`, as in step 7.

**The machine turns off right after booting.** `~/.xinitrc` has `systemctl poweroff` at the end and WareWoolf is failing to start. SSH in (quickly) or mount the card on another computer and remove that line, then find out why WareWoolf is not starting as above.

**The Wi-Fi Manager says nmcli is not installed, or shows nothing.** NetworkManager is not running. See step 9.

**File > Reboot says "Interactive authentication required."** systemd is not treating your login as a local session, which usually means you started X from somewhere other than the console autologin, such as over SSH. Reboot from the console, or from WareWoolf once you have booted normally.

**The mouse pointer is showing.** Add `-- -nocursor` after `startx` in `~/.bash_profile`.

**The keys on my keyboard are not what WareWoolf expects.** Open the Shortcut Helper (Ctrl+H) and rebind them; it accepts whatever key names or codes a custom keyboard sends.

**Something else went wrong.** Welcome to tinkering with Linux. The [WareWoolf issue tracker](https://github.com/brsloan/warewoolf/issues) and [writerdeck.org](https://www.writerdeck.org) are both good places to ask.
