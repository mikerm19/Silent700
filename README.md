# TI Silent 700 Model 707 Linux Dial-In Setup (Ubuntu Server + mgetty)

## Hardware Overview
* **Terminal:** Texas Instruments Silent 700 Model 707 (internal 300-baud Bell 103 modem, 7E1 framing, 80-column thermal printer)
* **PBX:** Avaya BCM50 analog station ports
* **Host Modem:** External RS-232 USRobotics 56K modem (hardware DSP) connected via FTDI USB-to-RS232 adapter (`/dev/ttyUSB0`)

---

## 1. `mgetty` & Modem Initialization (`/etc/mgetty/` & `systemd`)

### `/etc/systemd/system/mgetty@ttyUSB0.service`
Configures `systemd` to run `mgetty` at `57600` bps DTE speed and restart automatically on hangup.

```ini
[Unit]
Description=External Modem Getty on %I
After=systemd-user-sessions.service

[Service]
ExecStart=/usr/sbin/mgetty -D -s 57600 -x 5 %I
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```

### `/etc/mgetty/mgetty.config` (`ttyUSB0` section)
* `init-chat`: Loads dumb-terminal defaults (`&F0`), locks the RS-232 DTE speed at `57600` bps (`&B1`), forces Bell 103 (`B1`) at `300` bps (`&N1`), disables V.42/MNP error correction (`&M0`) and hardware flow control (`&K0`), tracks carrier detect (`&C1`), hangs up on DTR drop (`&D2`), and lets `mgetty` answer `RING` manually (`S0=0`).
* `autobauding no`: Prevents `mgetty` from dropping the USB serial port speed from `57600` to `300` bps upon seeing `CONNECT 300`.
* `fido no`: Suppresses `mgetty`'s default `**EMSI_REQA77E` FidoNet handshake banner on connect.
* `term dumb`: Prevents `bash` and CLI tools from sending ANSI screen-clearing or cursor-positioning escape codes to the thermal printer.

```text
port ttyUSB0
  speed 57600
  data-only yes
  modem-type data
  autobauding no
  fido no
  term dumb
  issue-file /etc/issue.silent700
  init-chat "" ATZ OK AT&F0 OK AT&B1B1&N1&M0&K0&C1&D2S0=0 OK
```

---

## 2. 7E1 Parity & Carriage-Return (`0x8D`) Handling

Because the Silent 707 transmits **7E1** (7 data bits + even parity) while the external USR modem passes **8N1** bytes to Linux, characters with an odd number of `1` bits—including Return (`0x0D` → `0x8D`)—arrive with bit 7 set (`0x80`).

### `/usr/local/bin/login-7e1.sh`
Strips the 8th parity bit (`istrip`) and maps Carriage Return (`icrnl`) before `/bin/login` runs so password entry succeeds.

```sh
#!/bin/sh
stty cs8 -parenb istrip icrnl -ixon -ixoff -crtscts cols 80 rows 24
exec /bin/login "$@"
```

### `/etc/mgetty/login.config`
Comment out `/AutoPPP/` and set the default `*` catch-all entry to invoke `/usr/local/bin/login-7e1.sh`:

```text
* - - /usr/local/bin/login-7e1.sh @
```

### `/usr/local/bin/tty7e1`
Because GNU `readline` inside `bash` resets `termios` and clears `istrip` on every prompt (causing Return to arrive as `0x8D`), this PTY bridge puts `/dev/ttyUSB0` in raw mode, strips bit 7 (`b & 0x7F`) from every incoming byte (`0x8D` → `0x0D`), and bridges I/O into a clean 8N1 `bash` pseudo-terminal (`TERM=dumb`).

```python
#!/usr/bin/env python3
import os, pty, select, sys, tty, termios

fd = sys.stdin.fileno()
old = termios.tcgetattr(fd)
try:
    tty.setraw(fd)
    pid, master = pty.fork()
    if pid == 0:
        os.environ["TERM"] = "dumb"
        os.execvp("/bin/bash", ["/bin/bash", "--noprofile", "--norc", "-i"])
    while True:
        r, _, _ = select.select([fd, master], [], [])
        if fd in r:
            data = os.read(fd, 256)
            if not data:
                break
            os.write(master, bytes(b & 0x7F for b in data))
        if master in r:
            try:
                out = os.read(master, 256)
                if not out:
                    break
                os.write(fd, out)
            except OSError:
                break
finally:
    termios.tcsetattr(fd, termios.TCSADRAIN, old)
```

### `/etc/profile.d/silent700.sh`
Automatically wraps any dial-in shell session on `/dev/ttyUSB0` inside `/usr/local/bin/tty7e1` and adds `/usr/games` to `PATH`.

```sh
export PATH="$PATH:/usr/games"
if [ "$(tty)" = "/dev/ttyUSB0" ] && [ -z "$TTY7E1" ]; then
    export TTY7E1=1
    exec /usr/local/bin/tty7e1
fi
```

---

## 3. Teletype News Wire & Output Pacing (`/usr/local/bin/wire`)

Streams headlines from `68k.news` with character pacing (`0.045s` per character), a `0.25s` carriage-return slew delay on `\n`, 72-column wrapping, and ASCII-only filtering so long text blocks never overrun the Silent 707's mechanical printhead carriage return or modem buffer.

```python
#!/usr/bin/env python3
import urllib.request, re, html, textwrap, datetime, time, sys

def teleprint(text=""):
    for ch in text + "\n":
        sys.stdout.write(ch)
        sys.stdout.flush()
        time.sleep(0.25 if ch == "\n" else 0.045)

def parse_stories(page):
    heads = re.findall(r"<h3\b[^>]*>(.*?)</h3>", page, flags=re.IGNORECASE | re.DOTALL)
    out = []
    for h in heads:
        clean = re.sub(r"\s+", " ", html.unescape(re.sub("<[^>]+>", "", h))).strip()
        if clean:
            out.append(clean)
    return out

now = datetime.datetime.now().strftime("%Y-%m-%d %H:%M")
teleprint(f"\n=== 68K TELETYPE WIRE ({now}) ===")

home_html = urllib.request.urlopen("http://68k.news", timeout=10).read().decode("utf-8", "ignore")
all_stories = parse_stories(home_html)

sections = [
    ("US TOP NEWS",   all_stories[:5]),
    ("TECHNOLOGY",    all_stories[18:22]),
    ("ENTERTAINMENT", all_stories[22:26]),
]

for label, stories in sections:
    teleprint(f"\n--- {label} ---\n")
    for i, s in enumerate(stories, 1):
        teleprint(textwrap.fill(f"{i}. {s.encode('ascii', 'ignore').decode()}", 72))

teleprint("\n=== END OF TRANSMISSION ===\n")
```
