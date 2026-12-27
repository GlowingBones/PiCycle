# PiCycle

Turns a Raspberry Pi Zero 2 W into a USB keyboard, USB drive and USB network device at the same time, controlled from a web page. This repository is public.

## Before you change something

- `install.sh` does everything: it writes the USB setup script, the services and the web server, and copies `assets/index.php` (the web page) into place.
- `install - Backup.sh` is a spare copy. Do not edit it.
- Target: Raspberry Pi Zero 2 W with Raspberry Pi OS Lite 64-bit. Check other boards or versions against Raspberry Pi's own documentation.
- The three USB functions share limited USB hardware. After changing one, all three must be tested together.
- `bash -n install.sh` checks for typing errors only. It does not prove the installer works. The owner tests on the real device.
- Never run `install.sh` on anything except the Pi. It changes boot files.
- The web page address over USB is `http://10.55.0.1/`. Other parts depend on it.
- Keep the notice that keystroke features are for systems you own or may test.

## Owner's rules

- Do only what was asked. If you see another problem, report it and leave it alone.
- Never guess. Find the real cause and check official docs for the exact version or hardware in use. Say what you are not sure about.
- Do not repeat a fix that already failed.
- Say "fixed" or "tested" only after you ran it. Say plainly what you did not test.
- Do the work yourself. Ask the owner only for sign-ins, payments, hands-on hardware or a real choice. When he must do a step, check first that it still needs doing, then give a direct link to the exact page and short numbered steps.
- Never put passwords, keys, tokens or personal details in this repository.
- Keep reports short and in plain English. No filler.
