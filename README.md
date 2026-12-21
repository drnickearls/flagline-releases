# Flagline

Interoffice messaging for Windows PCs. Every workstation has a name and can join groups;
send to one workstation, a group, or **Everyone**. No server: PCs on the office network
find each other automatically.

This repository holds the public downloads. Get the latest files from
**[Releases](../../releases/latest)**, or see the website: https://drnickearls.github.io/flagline-releases/

| File | What it's for |
| --- | --- |
| `Flagline-Setup.exe` | Installing on a new PC. Run it once as administrator. |
| `Flagline.exe` + `version.txt` | The shared folder. Copy them there to update every PC. |
| `firewall.bat` | Only for installing without the installer. |

![Flagline sticky notes on a desktop](images/flagline-popups.png)

## What it does

* Incoming messages pop up as sticky notes that stay on top until they're right-clicked
  (which tells the sender "✓✓ seen"). Double-click a note to reply.
* **⚑ Urgent** messages appear big and red in the middle of the screen with a flashing border.
* **💬 Chat** windows for a quick back-and-forth.
* **🔒 Hidden details**: the note shows only the message; the details appear when it's clicked.
* **📎 Files**: send photos, scans, PDFs or any file (up to 25 MB) with a message; the file name
  and preview stay hidden until clicked.
* Quick-message buttons, groups, Do not disturb, and messages that wait for a PC that's off.
* Traffic on the network and each PC's 90-day history are encrypted with the office key.

## Install on a PC

1. Download `Flagline-Setup.exe` from the latest release, right-click it → **Run as
   administrator** (once per PC). It installs Flagline to `C:\Program Files\Flagline`, adds
   firewall rules that only let in traffic from the office network, adds a Start menu shortcut
   and an entry in **Installed apps**, then starts Flagline.
2. Open **⚙ Settings**: set the workstation name, its groups, the shared folder
   (e.g. `\\server\share\Flagline`) and the **Office key**. Use the same office key on every PC.

Flagline starts with Windows and sits in the system tray. Normal users can update the install
folder, so updates from the shared folder keep working without an administrator.

**Uninstall:** Settings → Apps → Installed apps → **Flagline** → Uninstall. It removes the
program, its firewall rules and its start-up entry, and asks whether to also delete that user's
history and settings.

**Without the installer:** put `Flagline.exe` and `firewall.bat` in the same folder the PC's
user can write to (e.g. `C:\Flagline\`), right-click `firewall.bat` → **Run as administrator**
once, then run `Flagline.exe` and set it up as in step 2.

## The shared folder

The **Shared folder** setting points every PC at one ordinary Windows network folder. Everyone
needs read access; only admins should be able to write to it, because every PC runs the
`Flagline.exe` it finds there. It holds `Flagline.exe` and `version.txt` (updates) and
`quick_messages.txt` (the office's quick buttons). PCs check it at start-up and every hour.
Messaging doesn't depend on it: messages go straight from PC to PC.

### Choosing the office key

The office key encrypts all Flagline traffic, so it is the lock on anything sent through Flagline.

* At least 16 characters. Best: 4–5 random, unrelated words.
* Not a name, birthday, the office name, or a password used anywhere else.
* Share it in person, not by email or text.
* Change it on every PC when someone who knew it leaves.

## Updating every PC

Copy the new `Flagline.exe` and `version.txt` from a release into the shared folder. Each PC
checks at start-up and every hour, swaps itself in and restarts. Open notes and waiting
messages are kept.

## Privacy

Flagline only talks to other PCs on the office network. Nothing is sent to the internet.
Without an office key set, a default key is used that is publicly known, so set your own.
