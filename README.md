# Remotes

A connection manager for Windows: RDP, SSH and SQL Server connections in tabs, with all your servers in one list.

- [Install](#install)
- [Updates](#updates)
- [Linked machines](#linked-machines)
- [Sync between machines](#sync-between-machines)

## Install

**Stable:** download [Remotes-win-Setup.exe](https://github.com/Lv100Luca/remotes-releases/releases/latest/download/Remotes-win-Setup.exe) and run it. It installs for your user, no administrator rights needed, and starts Remotes.

**Nightly:** newest features first, may have more bugs. On the [releases page](https://github.com/Lv100Luca/remotes-releases/releases), open the newest pre-release with `nightly` in its version and run `Remotes-nightly-Setup.exe`.

Running one Setup over the other switches channel. Your servers and settings stay.

## Updates

Remotes updates itself. It checks after start and every 4 hours, downloads in the background, and shows "Update x.y.z" in the status bar. Click it to restart into the new version, or it is used on the next start.

To check by hand: the three dots at the bottom of the sidebar > About Remotes > Check for updates.

## Linked machines

One machine shows another machine's servers and connects to them through it. For example, your laptop reaches office servers through your desktop PC. Experimental: a later version may ask you to link again.

You need [Tailscale](https://tailscale.com/download) on both machines, same account, and Remotes running on the machine that shares.

1. On the machine with the servers (DESKTOP): Preferences > Linked machines, turn on "Share this machine's servers", click "Copy link".

   ![Sharing turned on](releases-readme/guide-linked-share.png)

2. On the other machine (LAPTOP): Preferences > Linked machines, paste the link under "This machine shows", click Link.
3. DESKTOP's servers show in the sidebar as a space named DESKTOP. Open one as usual: Remotes connects through DESKTOP.

The link holds a secret code, so send it only to yourself. Saved passwords are not shared. Linking is one way: to see LAPTOP's servers on DESKTOP, link the other way too.

Each server has a Connect setting (Edit > Connect): Auto (directly, else through a linked machine), Directly, or Through a named machine.

## Sync between machines

Sync keeps one list of servers on all your machines. A small sync server on a machine that is always on holds the list. Every Remotes keeps a full copy that also works offline.

You need [Tailscale](https://tailscale.com/download) on every machine, same account, and one always-on machine for the sync server (Windows, or Linux x64 with systemd).

### 1. Install the sync server

Windows, in PowerShell as administrator:

```powershell
irm https://github.com/Lv100Luca/remotes-releases/releases/latest/download/install.ps1 | iex
```

Linux:

```sh
curl -fsSL https://github.com/Lv100Luca/remotes-releases/releases/latest/download/install.sh | sudo sh
```

It installs a service that starts on boot and updates itself, and prints a join link:

```text
Join link for a new machine (works until 2026-12-04 09:00, or until the next link):

  remotes://sync/100.x.y.z?code=XXXX-XXXX-XXXX-XXXX&fp=FINGERPRINT&name=myserver
```

Nightly: `curl -fsSL https://github.com/Lv100Luca/remotes-releases/releases/latest/download/install.sh | sudo sh -s -- --channel nightly` (Windows: `& ([scriptblock]::Create((irm https://github.com/Lv100Luca/remotes-releases/releases/latest/download/install.ps1))) -Channel nightly`) installs and follows the newest nightly or stable release.

A link works for 24 hours on any number of machines. For a new one, run `remotes-sync link` on the sync server (administrator or `sudo`).

### 2. Join

1. In Remotes: Preferences > Sync, paste the link, click Check.
2. Remotes shows how many servers you will have after joining. Click Join.

   ![Joined](releases-readme/guide-joined.png)

3. Repeat on each machine. A joined machine can also hand out a link with "Copy join link".

Servers on both sides are kept once. Changes arrive within 5 minutes, or at once with "Sync now". To stop: Preferences > Sync > Leave. Your servers stay.

### If something goes wrong

| Remotes says | Do this |
| --- | --- |
| Can't reach myserver. | Turn on Tailscale here and on the sync server, and check the server is on. |
| myserver refused the connection. | Start the service: `Start-Service RemotesSync` (admin) or `sudo systemctl start remotes-sync`. |
| Join code is wrong or expired. | Get a new link with `remotes-sync link`. |
| The sync server is older than this app. | Run `remotes-sync update now` on the sync server. |

---

Remotes is proprietary. The released builds are free to use.
