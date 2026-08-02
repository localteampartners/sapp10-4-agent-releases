# sapp10-4 capture agent — downloads

Installer downloads and the auto-update feed for the **sapp10-4** scanner capture
agent. The source lives in a separate private repository; only release binaries
are published here, so `electron-updater` on an unattended box can reach them
without a credential.

## Install

Grab the latest **`sapp10-4-Agent-Setup-*.exe`** from
[Releases](../../releases/latest) and run it on the machine wired to the scanner.

The build is currently **unsigned**, so Windows SmartScreen warns on first run —
choose **More info → Run anyway**.

## Updating

The agent updates itself. It checks on a timer and installs only when it is safe
to do so: nothing uploading, no segment open, a near-empty queue, and inside a
quiet window (03:00–05:00 by default). A capture box should never restart
mid-transmission, so a pending update can sit for a day before it lands.

To force one, download the newest installer and run it over the top — the
installer stops a running agent and restarts it afterwards.

## What it does

Captures scanner audio 24/7, cuts it into individual transmissions with
voice-activity detection, and uploads them for transcription and summarizing.
It holds no API keys and makes no decisions; everything else happens server-side.

Files are the source of truth on disk — if the machine loses power mid-segment,
audio already captured is still delivered once it comes back.
