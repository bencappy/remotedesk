# RemoteDesk

Lightweight, end-to-end encrypted remote desktop for macOS and Windows.

Each command installs RemoteDesk if needed (no admin rights), then runs it.

## Share this computer (host)

**Mac** (Terminal)

```sh
curl -fsSL https://github.com/bencappy/remotedesk/releases/latest/download/install.sh | sh -s -- host
```

**Windows** (PowerShell)

```powershell
& ([scriptblock]::Create((irm https://github.com/bencappy/remotedesk/releases/latest/download/install.ps1))) host
```

The host prints a command to run on the other computer. Treat it like a password.

## Connect (viewer)

Paste the command the host printed, then open the `http://127.0.0.1:...` address
it shows. Check that the 6-digit security code is the same on both computers
**before** typing `y` on the host.

## Good to know

- **Network:** works between different networks. Both computers connect out to a
  small relay, which only passes along encrypted data and cannot see your screen
  or input. It has a daily traffic limit.
- **Other ways to connect:** add `--listen :8443` to the host command to skip the
  relay on a network you share, or run your own `relay-linux` and add
  `--relay host:port --relay-fingerprint <hash>`.
- **Time limit:** a printed command works once, for 10 minutes.
- **Mac hosts:** allow your terminal app under System Settings > Privacy &
  Security > Screen Recording and Accessibility, then restart it.
- **Unsigned:** the programs are not signed by Apple or Microsoft, so your system
  may warn about them. The installers verify a SHA-256 checksum.
- **Uninstall:** delete `~/.local/bin/peer` (Mac) or
  `%LOCALAPPDATA%\Programs\RemoteDesk` (Windows).
