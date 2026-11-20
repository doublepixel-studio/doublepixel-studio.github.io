# Play Console form answers

Google Play's Data safety answers for the games on this site, as CSV. Play Console's Data safety page has
**Export to CSV / Import from CSV**; the file is validated on import (a bad value is refused with the exact question
id, and nothing is changed). The question ids are stable, so a file made from another game's export imports as is.
Older games keep theirs in `barsagivv/arclogic-studio/play-forms/`.

## data-safety-toyflyers.csv

Toy Flyers (`com.doublepixel.toyflyers`), 2026-11-09, matching
<https://doublepixel-studio.github.io/toyflyers/privacy-policy.html>. Made from Quack Blast's file (same 782 rows and
ids), with every answer set again. **Filed on 2026-11-10** through the API (`POST applications/<package>/dataSafety`,
HTTP 204). Play refused the first try with "You cannot answer PSL_HAS_OUTSIDE_APP_ACCOUNTS": when account creation is
OAuth that optional question must stay empty, so its value was removed from this file.

- Encrypted in transit: yes. Account creation: OAuth (optional Sign in with Google / Apple; the guest account is
  anonymous). Account deletion URL and data deletion URL: `toyflyers/delete-account.html`. Data sold: none.
- Collected only (Firebase is a service provider, not "shared"), not ephemeral:
  - Personal info: Name (the nickname, and the name Google or Apple shares): optional; App functionality, Account
    management. Email address (from Google or Apple): optional; Account management. User IDs (account id, friend
    code): required; App functionality, Account management.
  - Financial info: Purchase history (the store's transaction id, kept to prevent double use): optional; App
    functionality, Fraud prevention.
  - App activity: Other actions (cloud save, profile, trophies, arena, leaderboards, weekly league, friends, presence,
    race presses, shared replays): required; App functionality.
- Collected and shared (AdMob), required, not ephemeral; purposes Analytics, Fraud prevention, Advertising (collected
  and shared):
  - Location: Approximate location (AdMob, from the IP address).
  - App info and performance: Diagnostics.
  - App activity: App interactions (Firebase Analytics events, ad interactions).
  - Device or other IDs (advertising id with consent, Firebase app instance id, FCM device token): collected also for
    App functionality and Developer communications (push notifications).
- Not declared: crash logs (no crash reporter), precise location, contacts, messages (no chat: six preset emoji faces
  only), photos, files.

## data-safety-boltigo.csv

BOLTIGO (`com.doublepixel.boltigo`), 2026-11-20, the Google Play **closed-testing** build 0.16.2 (19): no ads, no
purchases, no analytics, no push messaging (Firebase Cloud Messaging not packaged), no free-text names. Matches
<https://doublepixel-studio.github.io/boltigo/privacy-policy.html> and `boltigo/delete-account.html` (published
2026-11-20). Made from Toy Flyers' file (same 782 rows and ids) with every answer set again. **Filed on 2026-11-20** through the API (HTTP 204). Play
required `PSL_ACM_SPECIFY` (the description of the "Other" account creation) on the first try.

- Encrypted in transit: yes. Account creation: **Other** (the game creates an anonymous Firebase Authentication account
  automatically; treated as an account under Play's account-deletion policy). Account deletion URL and data deletion
  URL: `boltigo/delete-account.html`; in the game: Settings > Your online data > Delete my online data (deletes the data
  and the Firebase account; the server keeps nothing linked to it). `PSL_HAS_OUTSIDE_APP_ACCOUNTS` left empty.
- Collected only (Firebase is a service provider), not shared, not ephemeral, required:
  - App activity: Other actions (Daily Reward claims, challenge attempts and results, leaderboard entries): App
    functionality.
  - Device or other IDs (the anonymous Firebase Authentication ID; the IP address Firebase Authentication logs for
    abuse prevention; the App Check / Play Integrity attestation of the copy): App functionality; Fraud prevention,
    security, and compliance.
  - App info and performance: Diagnostics (the Firebase SDK user agent: OS version, device model and brand, installer,
    SDK versions): App functionality.
- Not collected: name or any free text, email, location, push tokens, crash logs, purchase history.
- Sources checked 2026-11-20: firebase.google.com/docs/android/play-data-disclosure (App Check, Authentication, Firebase
  user agent; no Installations ID in this build), developer.android.com/google/play/integrity/terms (Data safety).
- A version that adds ads, purchases, push, names or analytics needs a new file (and policy) first.
