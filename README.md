# Backgammon — Privacy Policy

The published privacy policy for the Android app **Backgammon: Voice Chat & Play**
(`com.asdev.backgammon`), served by GitHub Pages.

**Live:** https://seriinaamaa.github.io/backgammon-privacy/

## What Google Play needs

Paste these into Play Console:

| Play Console field | URL |
|---|---|
| Privacy policy | `https://seriinaamaa.github.io/backgammon-privacy/` |
| Delete account | `https://seriinaamaa.github.io/backgammon-privacy/delete-account.html` |

The deletion URL is a page of its own rather than an anchor on the policy,
because Play requires that link to name the app or developer, feature the
request steps prominently, and state what is deleted or kept. A dedicated page
satisfies all three without a reviewer having to scroll.

## Editing it

Three files, no build step and no dependencies:

| File | What it is |
|---|---|
| `index.html` | the privacy policy |
| `delete-account.html` | the account deletion instructions |
| `style.css` | shared styling for both pages |

Edit on github.com (open the file, press `.` or click the pencil) or locally,
then commit to `main` — Pages redeploys within a minute or so.

When you change anything of substance, update the date in the masthead and the
`<footer>` of whichever page you touched, so the two stay in step.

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
