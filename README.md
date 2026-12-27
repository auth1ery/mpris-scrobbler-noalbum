# mpris-scrobbler

Is a minimalistic user daemon which submits the currently playing song to libre.fm and compatible services.
To retrieve song information it uses the MPRIS DBus interface, so it works with any media player that exposes this interface.

This fork removes the album requirement entirely so singles and browser players that omit album metadata (such as YouTube Music in Chromium/Helium) scrobble properly to last.fm and libre.fm.

In order to compile the application you must have a valid development environment containing pkg-config, a compiler - known to work are `clang>=5.0` or `gcc>=7.0` - and the build system `meson` plus `ninja`.

The compile time dependencies are: `libevent`, `dbus-1.0>=1.9`, `libcurl`, `json-c` and their development equivalent packages.

## Installing

You may need to install build dependencies first.

Arch Linux:
```bash
sudo pacman -S --needed base-devel meson ninja pkgconf dbus libevent curl json-c scdoc
```

Fedora:
```bash
sudo dnf install gcc meson ninja-build pkgconf-pkg-config dbus-devel libevent-devel libcurl-devel json-c-devel scdoc
```

Debian / Ubuntu:
```bash
sudo apt install build-essential meson ninja-build pkg-config libdbus-1-dev libevent-dev libcurl4-openssl-dev libjson-c-dev scdoc
```

Clone, build, and install:
```bash
git clone https://github.com/auth1ery/mpris-scrobbler-noalbum.git
cd mpris-scrobbler-noalbum
meson setup build/ --prefix=/usr
ninja -C build/
sudo ninja -C build/ install
```

Authenticate:
```bash
mpris-scrobbler-signon token lastfm
# Approve access in your browser, then run:
mpris-scrobbler-signon session lastfm
mpris-scrobbler-signon enable lastfm
```

(For ListenBrainz instead, run mpris-scrobbler-signon token listenbrainz and paste your user token).

Start and enable the service (assuming you have systemd):
```bash
systemctl --user daemon-reload
systemctl --user enable --now mpris-scrobbler.service
```

...and there you go!

For full documentation, refer to the official mpris-scrobbler docs at https://github.com/mariusor/mpris-scrobbler
