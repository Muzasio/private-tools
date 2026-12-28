# port-control

**See every open port and the program behind it, and block it with one key.**

![port-control list of open ports](images/port-control.png)

## What is port-control?

It is hard to see which ports are open and who can reach them. port-control shows it in one live table in the terminal.

**Made with:** Rust, ratatui, nftables

## Features

- Port, program and who can reach it: this PC, local network or everyone
- Block or unblock a port with one key
- Start, stop and read logs of network services
- Finds Docker ports that go around the firewall
- One key removes everything it changed

## How to use it

1. Start it in a terminal.
2. Move to a port and press `i` for details.
3. Press `Enter` to block or unblock it.
4. Press `X` to undo all changes.

---

[← All tools](../README.md)
