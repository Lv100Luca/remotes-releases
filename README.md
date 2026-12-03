# Remotes

> No stable release yet. Until the first one, the download links below do not work: get a build from the [pre-releases](https://github.com/Lv100Luca/remotes-releases/releases).

Remotes is a connection manager for Windows: RDP, SSH and SQL Server connections in tabs, with all your servers in one list. Passwords stay in Windows Credential Manager or 1Password, never in Remotes' own files.

This page covers installing Remotes, updates, where your data lives, and the features that span more than one machine.

## Contents

- [Install](#install)
- [Updates](#updates)
- [Where your data lives](#where-your-data-lives)
- [Linked machines](#linked-machines)
- [Connect: directly or through a linked machine](#connect-directly-or-through-a-linked-machine)
- [Sync between machines](#sync-between-machines)
- [License](#license)

## Install

Remotes runs on Windows (x64). There is no published build for macOS.

### Stable

Download one of these:

- [Remotes-win-Setup.exe](https://github.com/Lv100Luca/remotes-releases/releases/latest/download/Remotes-win-Setup.exe): the installer. Run it. It installs for your user into `%LOCALAPPDATA%\Remotes` without asking anything, adds Remotes to the Start menu and starts it. No administrator rights needed.
- [Remotes-win-Portable.zip](https://github.com/Lv100Luca/remotes-releases/releases/latest/download/Remotes-win-Portable.zip): no installer. Unzip it anywhere and run `Remotes.exe`. A portable copy does not update itself.

### Nightly

Nightly builds come from the newest code, once a night when something changed. They get new features first and may have more bugs.

1. Open the [releases page](https://github.com/Lv100Luca/remotes-releases/releases).
2. Find the newest release marked Pre-release whose version has `nightly` in it.
3. Download `Remotes-nightly-Setup.exe` from its Assets and run it.

The same install switches channel: run `Remotes-nightly-Setup.exe` over a stable install to get nightlies, and `Remotes-win-Setup.exe` over a nightly install to go back to stable. Your servers and settings stay.

### Experimental builds

An experimental build is for trying one feature before it is finished. It is called `Remotes-exp-<feature>-Setup.exe` and is on the [releases page](https://github.com/Lv100Luca/remotes-releases/releases) as a pre-release, when one exists.

It installs as a separate app, "Remotes Experimental (<feature>)", next to your normal Remotes. Both can be installed and open at the same time.

- It keeps its data in its own folder, `%APPDATA%\Remotes-Experimental-<feature>`.
- Its first start copies your servers and preferences from the normal app. After that the two do not share changes. Linked machines and sync are not copied: set them up again in the experimental app if you want them there.
- It can use the passwords the normal app saved, but never changes them. Passwords you save in the experimental app stay with it.
- It updates only to newer builds of the same feature, never to stable, nightly or another feature.
- The window title and the sidebar say "Experimental" with the feature name.

To remove it, uninstall "Remotes Experimental (<feature>)" in Windows Settings > Apps. Your normal Remotes is not touched.

## Updates

Remotes installed with a Setup.exe updates itself. A portable copy does not.

1. 30 seconds after start, and then every 4 hours, Remotes checks for a newer version of its channel (stable, nightly or the experimental feature).
2. It downloads the new version in the background. Your sessions keep running.
3. The status bar shows a button "Update x.y.z".
4. Click it to restart into the new version now. If sessions are open, Remotes asks first: "Restart to update?" with "The open session will close. Remotes starts again with the new version." If you do not click it, the next start of Remotes uses the new version.

To check by hand: click the More button (three dots) at the bottom of the sidebar, then About Remotes, then "Check for updates". You should see one of:

| About Remotes says | Means |
| --- | --- |
| Remotes is up to date. | Nothing newer on your channel. |
| Downloaded x.y.z. Restart from the pill in the status bar. | Click "Update x.y.z" in the status bar. |
| Not installed by Setup.exe, so this build does not update. | A portable copy. Download a new zip by hand, or install with Setup.exe. |
| Check failed: ... | No internet, or GitHub could not be reached. Remotes tries again later. |

"Releases" in the same dialog opens the releases page with the notes for each version.

## Where your data lives

Remotes keeps its data in `%APPDATA%\Remotes` (type that into the Explorer address bar to open it). An experimental build uses `%APPDATA%\Remotes-Experimental-<feature>`.

| File | Holds |
| --- | --- |
| `remotes.json` | Your spaces, folders, servers and databases. |
| `preferences.json` | Your settings from Preferences. |
| `links.json` | Linked machines, whether this machine shares, and the Connect setting per server. |
| `sync.json` | The sync server this machine joined, if any. |
| `known_hosts` | SSH host keys you accepted. |
| `logs` | RDP statistics logs, only if you start one from the statistics overlay. |

No password or other secret is ever written to these files. Secrets live in one of two places:

- Windows Credential Manager, for passwords you save in Remotes and for link codes. Preferences > Passwords > "View saved passwords" lists what Remotes keeps there.
- 1Password, as `op://` references. Remotes reads the secret with the 1Password app when you connect, and stores only the reference.

To back up your servers, copy `remotes.json`. To move to a new PC, [sync](#sync-between-machines) is easier.

### Uninstall

1. Open Windows Settings > Apps > Installed apps.
2. Find Remotes, click the three dots, then Uninstall.

The data folder `%APPDATA%\Remotes` stays, so a new install starts with your servers. Delete the folder by hand if you want them gone. Saved passwords stay in Windows Credential Manager under names that start with `Remotes:`; remove them in Preferences > Passwords before you uninstall, or in Control Panel > Credential Manager > Windows Credentials.

## Linked machines

Linked machines is experimental: the page says so, how linking works and what it shares may still change, and a later version may ask you to link your machines again.

Linking lets one machine show the servers of another and connect to them through it. Example: your laptop can reach your desktop PC over Tailscale, but only the desktop can reach the servers at the office. Link the laptop to the desktop, and the laptop shows the desktop's servers and connects to them through the desktop. The servers themselves do not need Tailscale.

You need:

- [Tailscale](https://tailscale.com/download) on both machines, signed in to the same account.
- Remotes on both machines, both up to date. Remotes must be running on the machine that shares.

In the steps below, DESKTOP has the servers and shares them, and LAPTOP links to it.

### 1. Share on DESKTOP

1. Open Preferences (the sliders button at the top of the sidebar, or Ctrl+,), then Linked machines.
2. Turn on "Share this machine's servers". You should see the address of this machine and a link code.
3. Click "Copy link".

You should see:

![Sharing turned on, with the address, the link code and Copy link](releases-readme/guide-linked-share.png)

The copied link looks like `remotes://link/desktop?code=ABCD-EFGH-JKMN-PQRS`. It holds the link code: anyone with the link and access to your Tailscale network can see and reach the shared servers. Send it only to yourself, for example in a note to yourself.

If Windows asks whether Remotes may use the network, allow it.

### 2. Link from LAPTOP

1. Open Preferences > Linked machines.
2. Under "This machine shows", paste the link into the field "Tailscale name or a copied link". Both fields fill in. You can also type DESKTOP's Tailscale name and its link code by hand.
3. Click Link.

You should see DESKTOP in the list with the time of its last sync:

![DESKTOP linked on LAPTOP](releases-readme/guide-linked-machines.png)

In the sidebar, DESKTOP's servers show as a space named DESKTOP:

![DESKTOP's servers as a space on LAPTOP](releases-readme/guide-linked-space.png)

### 3. Connect

Open a server in the DESKTOP space as usual. Remotes connects through DESKTOP. The status bar shows the server's address and "through DESKTOP".

Linking is one way. For DESKTOP to show LAPTOP's servers too, do the same steps the other way round.

### What gets shared

| Shared | Not shared |
| --- | --- |
| Spaces and folders of the sharing machine | Saved passwords. On the other machine these servers ask for the password. |
| RDP and SSH servers in them | Databases |
| 1Password references (a short reference is made full with the space's default vault) | SSH key file paths |
| Host name, port and user of an SSH alias from `~/.ssh/config` | Servers the sharing machine shows from its own links. Links do not chain. |
| | Favourites and the Connect setting. These stay on each machine. |

- The DESKTOP space is read only on LAPTOP. Change its servers on DESKTOP. Edit on one of them opens only its Connect setting (see below).
- The list syncs when Remotes starts, right after linking, every 5 minutes, and when you click "Sync now".
- LAPTOP keeps a copy of the list, so the servers stay visible when DESKTOP is off. Connecting to them then fails with the reason.
- DESKTOP connects only to servers in its shared list. A linked machine cannot use it to reach any other address.
- Everything goes over Tailscale, which encrypts it. Remotes listens on port 47390 on the Tailscale address only.

### Stop sharing or unlink

- On DESKTOP, turn off "Share this machine's servers". Linked machines stop syncing and can no longer connect through it.
- On DESKTOP, "New code" makes the old code and every copied link useless. Linked machines must link again with the new link.
- On LAPTOP, click Remove next to DESKTOP. Its space goes away.

### If something goes wrong

| Remotes says | Do this |
| --- | --- |
| Tailscale is not connected. | Turn on Tailscale on this machine and sign in. |
| Can't use port 47390. Another program may have it. | Close the program that uses port 47390, then turn sharing off and on again. |
| Can't find desktop. | Check the name. Use the machine name shown in the Tailscale app, or copy the link again. |
| Can't reach desktop. or DESKTOP is offline. | Turn on DESKTOP, start Remotes there, and check that Tailscale is on at both ends. |
| DESKTOP is not sharing. Turn on sharing there. | On DESKTOP: Preferences > Linked machines, turn on "Share this machine's servers". |
| Link code for DESKTOP is wrong. Copy the link again. | DESKTOP has a new code. Click Remove, then link again with a new link from DESKTOP. |
| Remotes versions differ. Update both machines. | Update Remotes on both machines (About Remotes > Check for updates). |
| DESKTOP can't reach web01. | DESKTOP itself cannot reach the server. Check the server, or connect directly. |
| web01 refused the connection. | The server is reachable but the service on that port is not running. |
| DESKTOP no longer shares web01. | Click "Sync now" to update the list. |
| Not a Remotes link. Copy it again on the other machine. | Copy the whole link with "Copy link" and paste it again. |

## Connect: directly or through a linked machine

Once a machine is linked, every server has a Connect setting: how this machine reaches it. It shows only after you link a machine. The setting stays on this machine. It is never shared or synced.

Where to set it:

- Your own server: New host or Edit host (right-click > Edit, or F2), page Connection, section Connect. The section is folded and shows the current choice on the right. Click it to open it.
- A folder: right-click > Edit. The setting applies to every server in the folder that does not set its own.
- A server in a linked machine's space: Edit opens a small dialog "Connect to "<name>"" with only this setting.

![The Connect section in the host dialog](releases-readme/guide-connect.png)

| Choice | What it does |
| --- | --- |
| Auto | Tries the server directly first. If it does not answer within 1 second, connects through a linked machine that has it. |
| Directly | Never goes through another machine. |
| Through DESKTOP | Always goes through DESKTOP, also when this machine could reach the server. |
| Same as folder | Uses the setting of the folder above. Shows only when a folder above sets something. |

- Without a setting, your own servers use Auto, and a linked machine's servers go through that machine.
- A linked machine "has" a server when its shared list holds one with the same type, address and port. If both machines joined the same sync server, the linked machine counts as having all your servers.
- With several linked machines, Auto and the Through list follow the order on the Linked machines page.
- "Last session" under the section says how the last connect went, for example "through DESKTOP (10.0.0.5 did not answer directly)".
- If you remove a link, servers set to go through that machine fall back to their folder or the default.
- In the sidebar, a server set to go through a machine that is offline shows "DESKTOP offline" and is dimmed.

## Sync between machines

Sync keeps one list of servers on all your machines. A small sync server on a machine that is always on holds the list, and every Remotes app keeps a full copy that also works offline.

You need:

- [Tailscale](https://tailscale.com/download) on every machine, signed in to the same account.
- One machine that is always on for the sync server: Windows, or Linux (x64, with systemd).

In the examples below the sync server is called `myserver`, its Tailscale address is `100.x.y.z`, and the two machines that join are `LAPTOP` and `DESKTOP`. You will see your own names, addresses and codes.

### 1. Install the sync server

Do this once, on the machine that is always on.

#### Windows

Open PowerShell as administrator (Start menu, type PowerShell, right-click, Run as administrator) and run:

```powershell
irm https://github.com/Lv100Luca/remotes-releases/releases/latest/download/install.ps1 | iex
```

You should see:

```text
Downloading https://github.com/Lv100Luca/remotes-releases/releases/latest/download/remotes-sync-win-x64.exe
Remotes Sync is installed as a service (Windows service RemotesSync).
It starts on boot, restarts after a crash and keeps its data in C:\ProgramData\Remotes Sync.
It updates itself daily from stable releases (remotes-sync update off turns that off).

Join link for a new machine (works until 2026-12-04 09:00, or until the next link):

  remotes://sync/100.x.y.z?code=XXXX-XXXX-XXXX-XXXX&fp=FINGERPRINT&name=myserver

On that machine: Remotes > Preferences > Sync, paste the link, Join. It holds the join code: send it only to yourself.
```

The `remotes-sync` command works in PowerShell windows you open from now on, as administrator.

#### Linux

Run:

```sh
curl -fsSL https://github.com/Lv100Luca/remotes-releases/releases/latest/download/install.sh | sudo sh
```

You should see:

```text
Downloading https://github.com/Lv100Luca/remotes-releases/releases/latest/download/remotes-sync-linux-x64
Remotes Sync is installed as a service (systemd unit remotes-sync).
It starts on boot, restarts after a crash and keeps its data in /var/lib/remotes-sync.
It updates itself daily from stable releases (remotes-sync update off turns that off).

Join link for a new machine (works until 2026-12-04 09:00, or until the next link):

  remotes://sync/100.x.y.z?code=XXXX-XXXX-XXXX-XXXX&fp=FINGERPRINT&name=myserver

On that machine: Remotes > Preferences > Sync, paste the link, Join. It holds the join code: send it only to yourself.
```

### 2. Get a join link

The installer already printed one. A link works for 24 hours, or until you make the next one. To get a new one, run this on the sync server.

Windows (PowerShell as administrator):

```powershell
remotes-sync link
```

Linux:

```sh
sudo remotes-sync link
```

You should see:

```text
Join link for a new machine (works until 2026-12-04 09:00, or until the next link):

  remotes://sync/100.x.y.z?code=XXXX-XXXX-XXXX-XXXX&fp=FINGERPRINT&name=myserver

On that machine: Remotes > Preferences > Sync, paste the link, Join. It holds the join code: send it only to yourself.
```

Copy the line that starts with `remotes://sync/`.

### 3. Join from the first machine

1. Open Remotes, then Preferences > Sync.
2. Paste the link into "Join a sync server" and click Check.

   ![The join box with a pasted link](releases-readme/guide-join-link.png)

3. Remotes shows how many servers you will have after joining. Nothing has changed yet. "See details" lists which servers are on both sides and which are added.

   ![The join preview](releases-readme/guide-join-preview.png)

4. Click Join.

You should see the sync server with a green dot:

![Joined](releases-readme/guide-joined.png)

Servers that are on both sides (same type, address, port and user) are kept once, and their saved passwords stay.

### 4. Join from the next machines

1. On a machine that already joined: Preferences > Sync, click "Copy join link".
2. Send the link to the next machine (it holds the join code, so only to yourself).
3. On the next machine: Preferences > Sync, paste the link, Check, Join.

You should see every joined machine under Machines:

![Machines](releases-readme/guide-machines.png)

Do this once per machine. A link works for any number of machines until it expires or you make a new one.

### 5. Check that it works

1. Rename a server on one machine.
2. On another machine, click "Sync now" in Preferences > Sync. The new name shows up. Without "Sync now" it arrives within 5 minutes.

On the sync server you can list the machines.

Windows (PowerShell as administrator):

```powershell
remotes-sync machines
```

Linux:

```sh
sudo remotes-sync machines
```

You should see:

```text
Name     Id        Joined            Last sync         From
DESKTOP  03a381e1  2026-12-03 09:02  2026-12-03 09:07  100.x.y.z
LAPTOP   8aeba8b4  2026-12-03 09:00  2026-12-03 09:06  100.x.y.z
```

That is all. The rest of this section is optional.

### Optional: a public address

Machines join over Tailscale. After that, a machine can also sync over the internet without Tailscale, if the sync server has a public address. Easiest is to set this up right after step 1, before machines join.

Install again with a public port, here 443, and the name or IP address the internet reaches the sync server on.

Windows (PowerShell as administrator):

```powershell
& ([scriptblock]::Create((irm https://github.com/Lv100Luca/remotes-releases/releases/latest/download/install.ps1))) -Public myhome.example.com:443
```

Linux:

```sh
curl -fsSL https://github.com/Lv100Luca/remotes-releases/releases/latest/download/install.sh | sudo sh -s -- --public myhome.example.com:443
```

You should see the same lines as in step 1. The link now has `&public=myhome.example.com%3A443` in it.

Then allow incoming TCP on that port to the sync server:

- In your router: forward TCP port 443 to the sync server.
- On Linux, in the machine's firewall, for example: `sudo ufw allow 443/tcp`. On Windows the installer adds the firewall rule.

A machine that joined before keeps using Tailscale only. To add the public address there: Leave, then join with a new link from the sync server (step 2).

The public address only answers machines that joined: each machine has its own key, and a join link does not work there.

### Optional: remove a machine

In Remotes, on the machine itself: Preferences > Sync > Leave. It keeps its servers and stops syncing.

From another machine: Preferences > Sync, Remove next to the machine.

Or on the sync server (Linux: with `sudo`):

```powershell
remotes-sync remove DESKTOP
```

You should see:

```text
Removed DESKTOP. Its key no longer works; to sync again it joins with a new link.
```

A removed machine keeps its servers and can join again with a new link.

### Optional: updates

The sync server updates itself once a day. To update now (Linux: with `sudo`):

```powershell
remotes-sync update now
```

You should see:

```text
Up to date (0.1.6).
```

To turn the daily update off:

```powershell
remotes-sync update off
```

You should see:

```text
Automatic updates are off. remotes-sync update now updates once.
```

`remotes-sync update on` turns it on again. `remotes-sync status` shows the version, the addresses it listens on and the last update check.

### If something goes wrong

| Remotes or remotes-sync says | Do this |
| --- | --- |
| Can't reach myserver. | Turn on Tailscale on this machine and on the sync server, and check that the sync server is on. |
| myserver refused the connection. | The sync service is not running. On the sync server: `Start-Service RemotesSync` (PowerShell as administrator) or `sudo systemctl start remotes-sync`. |
| Join code is wrong or expired. | Get a new link (step 2) and paste that. |
| No longer on myserver. Your library stays. Paste a new join link to join again. | The machine was removed. Join again with a new link. |
| myserver has a different certificate. Join again with a new link. | The sync server was set up again. Click Leave, then join with a new link. |
| The sync server is older than this app. Run remotes-sync update now on it. | Run `remotes-sync update now` on the sync server. |
| Join over Tailscale, not the public address. | Turn on Tailscale on this machine for the join. |
| Tailscale is not connected. Connect it, then run remotes-sync link again. | Sign in to Tailscale on the sync server, then run `remotes-sync link`. |
| Run this as administrator or with sudo. | Windows: open PowerShell as administrator. Linux: put `sudo` in front. |

## License

Remotes is proprietary, all rights reserved. The released builds are free to use. The source may not be copied, modified or redistributed. Every package ships `LICENSE.txt`, `THIRD-PARTY-NOTICES.txt` and a `licenses` folder next to `Remotes.exe`, with the licenses of the open source parts it uses.
