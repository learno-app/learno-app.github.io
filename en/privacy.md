---
title: Learno Privacy Policy
lang: en
permalink: /en/privacy/
---

# Learno Privacy Policy

Effective {{ site.effective_date_en }} · [Русский]({{ '/ru/privacy/' | relative_url }}) · [Қазақша]({{ '/kk/privacy/' | relative_url }})

Learno is a vocabulary app with spaced repetition. This policy explains what
data the app collects, why, where it is stored and how to delete it. The data
controller is the developer of the Learno app. Contact:
[{{ site.contact_email }}](mailto:{{ site.contact_email }}).

## In short

- We collect only what the app needs to work: your account, your cards and
  review history, and your settings.
- We show no ads, sell no data and do not collect your location.
- You can delete your account and all related data in the app or
  [on request]({{ '/en/delete-account/' | relative_url }}).

## What we collect and why

**Account.** Email and password (stored only as a hash). With Google
sign-in — the email and name of your Google account. Why: signing in and
syncing between devices.

**Profile and settings.** Name, username, avatar (an emoji or a photo you
upload), profession if you enter it, and study settings: daily goal, desired
retention, new words per day, theme, reminder time. Why: running the app and
keeping the same settings on all your devices.

**Study data.** Decks and cards (words, translations, examples,
transcriptions), review history (rating, time, algorithm parameters) and
statistics (streak, number of reviews, words learned, retention rate). Why:
scheduling reviews and syncing.

**Social features** — only if you use them: friends and friend requests,
nudges and high fives from friends, shared streaks and challenges, the
activity feed, difficulty votes on cards from content packs.

**Technical data.** A push notification token (Firebase Cloud Messaging) and
the app's language, to deliver notifications in your language — for example,
when a friend nudges you or sends a friend request. A short record of which
friend notifications were sent (from whom, to whom, what kind, when), so each
one is sent once and no more than 30 a day. Crash reports (device model, Android and app versions,
a technical description of the error) via Firebase Crashlytics, to find and
fix bugs. A daily counter of your AI requests, for the daily limit.

**Anonymous usage statistics.** Via PostHog — which steps of the app people
go through (onboarding finished, session completed, card created), how many
cards and with what accuracy, without card text, your name or email. It helps
us see what to improve. Turn it off in Settings → Privacy.

**AI requests.** When you use AI features (word info, auto-translation, quick
add, the assistant), the text of the request — a word, a translation or your
message to the assistant — is sent through our server to Anthropic (the
Claude model) and the answer comes straight back to you. Your email and name
are not attached to the request.

**Microphone.** Used only when you tap the microphone button or turn on voice
activation in settings. Speech is recognized by your device's speech service
(usually Google). We do not record or store audio; only the recognized text
reaches the app.

**Contacts.** The app has no access to your address book. When you tap
"Invite from contacts", the system contact picker opens and the app receives
only the contact you pick (name and number) to personalize the invite. It is
never uploaded or stored.

**We do not collect:** location, advertising ID, browsing history, data from
other apps.

## Who can see your data

- **You.** Your cards, review history and settings are visible only to you.
- **Other Learno users.** Anyone who types your exact username can find
  you and see your name, username and avatar, so they can send a friend
  request. Your study statistics (streak, number of reviews and words
  learned, retention rate) are visible only to friends by default. If you
  turn on "Public profile" in settings, all signed-in users can see them,
  and you can be found by the start of your username.
- **Your friends.** They also see your activity feed, shared streaks and
  challenges, and on the weekly leaderboard how many days you studied this
  week and how many reviews you did. You can leave the leaderboard in
  Friends → Leaderboard; then you are on nobody's board.

## Who we share data with

Only services the app cannot work without. They process data on our behalf:

| Service | What it does | Where |
|---|---|---|
| Supabase | Database, sign-in, avatar storage | Singapore |
| Anthropic | Processing AI requests | USA |
| Google (Firebase, Google sign-in) | Push notifications, crash reports, sign-in | Global |
| PostHog | Anonymous usage statistics | USA |

We do not sell data or share it with advertisers. We disclose data only when
the law requires it.

## How long we keep data

As long as your account exists. When you delete your account, we delete it
and all related data from our servers. Firebase keeps crash reports for up to
90 days, PostHog keeps statistics for up to 1 year. Anthropic keeps requests for a limited time under its own terms and
does not use data from our app to train its models.

Data on your device is removed together with the app.

## How to delete your account and data

- **In the app:** Profile → Settings → Delete account.
- **Without the app:** see the [account deletion page]({{ '/en/delete-account/' | relative_url }}).

## Security

Data travels only over encrypted connections (HTTPS). Access rules on the
server let each user read only their own data and what they may see as a
friend. Keys for third-party services are kept on the server, not in the app.

When you set a new password, the app checks it against known data leaks
using the Have I Been Pwned service. The password itself never leaves your
device: only the first 5 characters of its SHA-1 hash are sent, with no
email or other data, and the comparison happens on your phone.

## Your rights

You can request a copy of your data, correct it, delete it or withdraw
consent — by no longer using a feature or by deleting your account. You can
export your cards to a file right in the app. Send requests to
[{{ site.contact_email }}](mailto:{{ site.contact_email }}); we reply within
30 days.

## Children

Learno is not intended for children under 13. We do not knowingly collect
their data; if we learn of such an account, we will delete it.

## Changes to this policy

We publish each new version on this page and update the date at the top. We
will tell you about significant changes in the app.

## Contact

Learno · [{{ site.contact_email }}](mailto:{{ site.contact_email }})
