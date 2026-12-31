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
- Only you see your cards. The exception is decks you publish yourself:
  everyone signed in to Learno can see them.
- You can delete your account and all related data in the app or
  [on request]({{ '/en/delete-account/' | relative_url }}).

## What we collect and why

**Account.** Email and password (stored only as a hash). With Google
sign-in — the email and name of your Google account. Why: signing in and
syncing between devices.

**Profile and settings.** Name, username, avatar (an emoji or a photo you
upload), the background of your profile (a built-in picture or a photo you
upload), profession if you enter it, and study settings:
daily goal, desired retention, new words per day, theme, reminder time. Why: running the app and
keeping the same settings on all your devices.

**Study data.** Decks and cards (words, translations, examples,
transcriptions), review history (rating, time, algorithm parameters) and
statistics (streak, number of reviews, words learned, retention rate). Why:
scheduling reviews and syncing.

**Social features** — only if you use them: friends and friend requests,
nudges and high fives from friends, shared streaks and challenges, the
activity feed, difficulty votes on cards from content packs.

**Community decks** — only if you use them. When you publish a deck, a copy is
made on the server: title, description, emoji, level, language, words,
translations, transcriptions, parts of speech and examples. We also store
which other people's decks you added (to count downloads honestly), your
reports (about what, reason, comment, date) and the list of people you
blocked. Why: showing decks, handling reports and keeping unwanted people away
from you.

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
Claude model) and the answer comes straight back to you. A message to the
assistant goes together with the last messages of that conversation, the
titles of your decks, your streak and the number of cards due today. Your
email and name are not attached to the request.

**Checking profile photos.** Before anyone else can see a new photo or
background of your profile, AI checks it: the picture is sent through our
server to Anthropic with the number of your account, without your name or
email. A picture with nudity, violence, symbols of hatred or self-harm is not
saved; only the reason and the number of the account stay in the technical log
of our server, for a few days.

**Reports about AI answers.** If you report an answer of the assistant or a
word explanation, we receive that answer, your question, the reason and your
comment. Why: to look into it and make the AI answers better.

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
  Others see only the decks you publish yourself.
- **Everyone signed in to Learno** can see the decks you published: the title,
  description, cards, number of downloads and your username as the author.
  Your progress, tags, pictures and other decks are not visible to them. You
  can unpublish a deck at any time; copies people have already added stay with
  them.
- **Other Learno users.** Anyone who types your exact username can find
  you and see your name, username and avatar, so they can send a friend
  request. Everyone who opens your profile sees its background. Your study statistics (streak, number of reviews and words
  learned, retention rate) are visible only to friends by default. If you
  turn on "Public profile" in settings, all signed-in users can see them,
  and you can be found by the start of your username. A person you blocked
  can't find you in search or send you a request.
- **Your friends.** They also see your activity feed, shared streaks and
  challenges, and on the weekly leaderboard how many days you studied this
  week and how many reviews you did. You can leave the leaderboard in
  Friends → Leaderboard; then you are on nobody's board.
- **We** read a published deck when somebody reports it, to decide whether it
  breaks the [community rules]({{ '/en/community-rules/' | relative_url }}). The author is not told who reported it.
  We read an AI answer and your question to it only if you reported that answer
  yourself.

## Who we share data with

Only services the app cannot work without. They process data on our behalf:

| Service | What it does | Where |
|---|---|---|
| Supabase | Database, sign-in, avatar storage | Singapore |
| Anthropic | Processing AI requests, checking profile photos | USA |
| Google (Firebase, Google sign-in) | Push notifications, crash reports, sign-in | Global |
| PostHog | Anonymous usage statistics | USA |

We do not sell data or share it with advertisers. We disclose data only when
the law requires it.

## How long we keep data

As long as your account exists. When you delete your account, we delete it
and all related data from our servers. Firebase keeps crash reports for up to
90 days, PostHog keeps statistics for up to 1 year. Anthropic keeps requests for a limited time under its own terms and
does not use data from our app to train its models.

The words of a deck you unpublish are deleted at once. If somebody reported
it, a hidden copy is kept for up to 90 days so that the report can be handled.
A deck hidden for breaking the rules is visible only to you until you
unpublish it; after that its words are deleted in 90 days, and a note that it
broke the rules remains. Reports are deleted a year after the decision, reports
about AI answers 90 days after they were sent.

Data on your device is removed together with the app.

## How to delete your account and data

- **In the app:** Profile → Settings → Account → Delete account.
- **Without the app:** see the [account deletion page]({{ '/en/delete-account/' | relative_url }}).

## Security

Data travels only over encrypted connections (HTTPS). Access rules on the
server let each user read only their own data, published decks and what they
may see as a friend. Keys for third-party services are kept on the server, not
in the app.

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
