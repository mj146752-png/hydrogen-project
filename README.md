# Hydrogen Project 3.0

A private links vault, guarded by **Tidegate**. Everything lives in one HTML file, and only devices the owner approves can open it.

## Getting in

1. Open the site.
2. If your device is new, type your name and the password, then press **Request access**.
3. Tell the owner the **Device ID** shown at the bottom of the panel.
4. Once the owner approves it, the vault opens by itself. After that, just type the password.

The password alone isn't enough. A device has to be on the whitelist too, and each device can only be approved once.

## What's inside

- **The vault:** your links, opened with a mechanical vault animation. You can mark favorites and search them.
- **Hide link addresses:** links can open in a tab whose address bar shows `about:blank`.
- **My GitHub:** download the latest Hydrogen straight from this repo. Tidegate checks the file before you can download it.
- **Updates:** new versions arrive on their own. If one doesn't, reload, or use **My GitHub** to download the latest.

## How Tidegate protects it

- **Whitelist only.** Each device has its own key that can't be copied to another device.
- **Encrypted.** Links are encrypted before they reach the database, so the database only ever holds scrambled data.
- **Sealed code.** The page's code is locked. If anyone changes or removes part of it, the page refuses to run.
- **Genuine copy check.** Each version's fingerprint is saved in the database, so an overwritten copy gets caught.
- **Lockdown.** If Tidegate can't reach its database, everyone is sent back to the locked vault until it's back. The construction crew keeps you company meanwhile.

## If something goes wrong

Tidegate shows an error code so you know what happened.

| Code | What it means | What to do |
|---|---|---|
| TG-E1xx | A part of the page is missing | Re-download the file from this repo |
| TG-E2xx | The page didn't start properly | Reload. If it keeps happening, re-download |
| TG-E601 | Tidegate's seal is broken (the file was changed) | Use the original file from this repo |
| TG-E610 | Extra code was added to the page | Use the original file from this repo |
| TG-E701 | The file doesn't match the genuine copy | Use the original file from this repo |
| TG-G01 / G02 | GitHub couldn't be reached, or its hourly limit was hit | Wait a bit and try again |
| TG-G10 | No Hydrogen file was found in the public repos | The owner needs to upload it |
| "Can't reach its database" | The database is down or your internet is off | Check your Wi-Fi and wait. It retries by itself |
| "Can't confirm this device" | Your browser is blocking storage (often private browsing) | Use a normal window |

## For the owner

- Only the database settings line at the top of `hydrogen_project.html` may be edited. Changing anything else breaks Tidegate's seal.
- Upload new versions with a new build number, never over an old one.
- Keep two-step verification on for your GitHub and Firebase accounts.

---

Guarded by Tidegate.
