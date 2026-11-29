# Silent700

1. mgetty & Modem Initialization (/etc/mgetty/ & systemd)

• Created /etc/systemd/system/mgetty@ttyUSB0.service: Configured systemd to run /usr/sbin/mgetty -D -s 57600 -x 5 ttyUSB0 and restart automatically on hangup.
• Configured /etc/mgetty/mgetty.config for ttyUSB0:
	• init-chat "" ATZ OK AT&F0 OK AT&B1B1&N1&M0&K0&C1&D2S0=0 OK: Loads dumb-terminal defaults (&F0), locks the RS-232 DTE speed at 57600 bps (&B1), forces Bell 103 (B1) at 300 bps (&N1), disables V.42/MNP error correction (&M0) and hardware flow control (&K0), tracks carrier detect (&C1), hangs up on DTR drop (&D2), and lets mgetty answer RING manually (S0=0).
	• autobauding no: Prevents mgetty from dropping the USB serial port speed from 57600 to 300 bps upon seeing CONNECT 300.
	• fido no: Suppresses mgetty's default **EMSI_REQA77E FidoNet handshake banner on connect.
	• term dumb: Prevents bash and CLI tools from sending ANSI screen-clearing or cursor-positioning escape codes to the thermal printer.

3. 7E1 Parity & Carriage-Return (0x8D) Handling

Because the Silent 707 transmits 7E1 (7 data bits + even parity) while the external USR modem passes 8N1 bytes to Linux, characters with an odd number of 1 bits—including Return (0x0D → 0x8D)—arrived with bit 7 set (0x80).
• Login Wrapper (/usr/local/bin/login-7e1.sh & /etc/mgetty/login.config):
	• Set /etc/mgetty/login.config (* - - /usr/local/bin/login-7e1.sh @, with /AutoPPP/ commented out) to run stty cs8 -parenb istrip icrnl -ixon -ixoff -crtscts cols 80 rows 24 before /bin/login, stripping the 8th parity bit so password entry works.
• Interactive Shell PTY Bridge (/usr/local/bin/tty7e1 & /etc/profile.d/silent700.sh):
	• Because GNU readline inside bash resets termios and clears istrip on every prompt (causing Return to arrive as 0x8D), /etc/profile.d/silent700.sh intercepts logins on /dev/ttyUSB0 and launches /usr/local/bin/tty7e1.
	• tty7e1 puts /dev/ttyUSB0 in raw mode, strips bit 7 (b & 0x7F) from every incoming byte (0x8D → 0x0D), and bridges I/O into a clean 8N1 bash pseudo-terminal (TERM=dumb).

4. Networking & Teletype Output Pacing

• Character & Carriage-Return Pacing: Added teleprint() (0.045s per character, 0.25s delay on \n, 72-column wrapping, ASCII-only filtering) so long text blocks never overrun the Silent 707's mechanical printhead carriage return or modem buffer.
