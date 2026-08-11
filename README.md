# Blink releases

Built artefacts for **Blink**, the Designally break reminder. This repository holds
no source code. The application lives in the private repo `designally-co/blink`.

It is public for one reason: the Tauri updater fetches `latest.json` over plain
HTTPS with no Authorization header, so a private repository could never serve it.
Exposure is safe. The app is inert without a Designally employee account, and the
only credential inside the bundle is the Supabase anon key, which is public by
design and carries no write access.

## Download

**[Download Blink for Mac](https://github.com/designally-co/blink-releases/releases/latest/download/Blink.dmg)**
(Apple Silicon: M1, M2, M3, M4)

Install instructions, including the Gatekeeper step, are at
<https://hr.designally.co/hr/my-blink>.

## First open needs one extra step

Blink is ad-hoc signed and **not notarised**, so macOS blocks the first launch and
says it cannot be opened. That is expected, not a virus warning.

1. Open the `.dmg` and drag **Blink** into Applications.
2. Open Blink once. It will be blocked.
3. Go to **System Settings, Privacy and Security**, scroll to Security, and click
   **Open Anyway** next to Blink.

You only do this once. Sign in with your Friday HR email and password; there is no
separate account.

## Stable URLs

These never change between releases, so nothing that links here needs editing:

| | |
|---|---|
| Installer | `releases/latest/download/Blink.dmg` |
| Updater manifest | `releases/latest/download/latest.json` |

Asset names are fixed for that reason. The bundler emits version-stamped names such
as `Blink_1.1.0_aarch64.dmg`; they are renamed on upload.

## Platforms

Apple Silicon only. There is no Intel Mac or Windows build yet, and `latest.json`
deliberately lists no entry for them: advertising a platform we have not built would
hand someone a file that cannot run.
