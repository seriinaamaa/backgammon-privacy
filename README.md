# Backgammon — Privacy Policy

The published privacy policy for the Android app **Backgammon: Voice Chat & Play**
(`com.asdev.backgammon`), served by GitHub Pages.

**Live:** https://seriinaamaa.github.io/backgammon-privacy/

## What Google Play needs

Paste these into Play Console:

| Play Console field | URL |
|---|---|
| Privacy policy | `https://seriinaamaa.github.io/backgammon-privacy/` |
| Data deletion | `https://seriinaamaa.github.io/backgammon-privacy/#data-deletion` |

Both point at the same page — the deletion instructions live under the
`#data-deletion` anchor.

## Editing it

`index.html` is the whole site: one self-contained file, no build step and no
dependencies. Edit it on github.com (open the file, press `.` or click the
pencil) or locally, then commit to `main` — Pages redeploys within a minute or
so.

When you change anything of substance, update the date in **two** places so
they stay in step:

- the `Last updated` line in the masthead, near the top of the page
- the same date in the `<footer>` at the bottom

## Keeping it truthful

The policy describes what the app actually does, so it has to be revisited when
the app changes. Things that would make it wrong today:

- **Adding an analytics, ads, or crash-reporting SDK.** The policy states plainly
  that there are none.
- **Turning on Sign in with Apple** (`--dart-define=SUPABASE_APPLE_SIGN_IN=true`).
  Apple sign-in is described nowhere in this policy; the app currently builds
  with it off.
- **Adding real-money purchases.** The policy says coins cannot be bought.
- **Adding push notifications.** The policy says reminders are scheduled
  on-device and no device token is collected.
- **Changing what account deletion removes**, which is enumerated in the
  deletion section.

The contact and deletion-request address is **mustafaaa.dev@gmail.com**.
