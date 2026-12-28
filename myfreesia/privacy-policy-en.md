# My Freesia Privacy Policy

**Last updated: 2026-12-29**
**Effective date: 2026-10-27**

**Rewarded-ad amendment notice (2026-11-03):** The advertising provisions in §12 apply from 2026-11-03. Ads are shown only after confirming you are 16 or older and completing any required consent steps.

**Android version notice (2026-11-17):** We added how the Android version distributed on Google Play handles purchases (Google Play Billing) and notifications (on-device only) to §2.2, §3.4, §3.5, §4, §5 and §6.

**Tape rolls and ad rewards notice (from the tape roll update; effective on its release date):** We added tape rolls, which let you use tape on the page by length (cm). The remaining length of your tape rolls and the records of tape you receive and use are saved to your account (§3.10), and tape roll purchases were added to §3.4. If you are 16 or older and choose to, you can watch a rewarded ad to get tape; information in that case is handled as described in the new §12. When you delete your account, your tape records are deleted as well (§6).

**Calendar marks notice (from the calendar marks update; effective on its release date):** We added a feature for stamping marks you create onto calendar dates. Each mark's name, shape and color and the dates you stamp are synced to your account in the same way as your other planner records (§3.1), and are deleted when you delete your account (§6). Starting with the period log update, new marks can no longer be created; marks you already made are kept as they are.

**Period log notice (from the period log update; effective on its release date):** We added a feature for recording period days on the calendar with a heart and seeing the next expected date. When you are signed in, records are kept on the server only after being encrypted on your device, and the key exists only on your device and in your recovery code, so not even we can see the dates (§3.11). They are deleted when you delete your account (§6).

**Usage time stats notice (from the usage time stats update; effective on its release date):** To improve the app and produce usage time statistics, the app sends our server the times it was open on screen, grouped by a random number (plus your account identifier if you are signed in) (§3.6). We never send your name, email or anything you write. You can turn it off in **Settings > Usage time stats**, and records are deleted automatically after 1 year (§6).

**Pet notice (from the pet egg update; effective on its release date):** The pet's currency is now called petals instead of carrots, and we added eggs that hatch into an animal based on how often you do planner activities (§3.3). People 16 or older can also choose to watch a rewarded ad on the pet screen (§12). We are also correcting our earlier statement that a signed-in user's pet growth is stored only on the device. Since the November 2026 update it has also been stored on our server so your pet carries over when you change devices, and it is deleted when you delete your account (§6).

**AI chat with your pet notice (from the AI chat update):** We are adding a feature where artificial intelligence (AI) answers as your pet, based on what you wrote in your diary. Only if you separately agree, your conversation and diary content are sent to OpenAI in the United States, and we ask for one more separate consent for period records (§3.12, §5.1). You can keep using every other feature without agreeing. For people who signed up before 2026-12-29, the feature opens from 2027-01-28. We may open it earlier for people who have asked to try it first; the app still asks them for the same consent.

**Notice period change (from 2027-01-28):** We are shortening the advance notice for changes that work against you from 30 days to 7 days, and will ask for your separate consent before starting a new third-party sharing or overseas transfer (§10).

**Ads discontinued (2026-11-16):** Starting with the update that removes ads, the app no longer requests ads and no longer includes the Google AdMob SDK or Google's consent tool (UMP). Sticker sets can be tried free for 24 hours, once per set, without ads. While you use an earlier version that offers ads, the advertising provisions in §12 continue to apply.

> This is a translation. If it differs from the Korean version, the Korean version prevails.

---

## 1. Overview

My Freesia (마이 프리지아, "the app") is a planner for your to-dos, schedule, challenges and
mandala charts, together with your daily mood and diary. The app complies with the Personal
Information Protection Act of Korea and other applicable laws, and collects only what it needs to
provide the service.

This policy explains what information the app collects and why, where and how long it is kept, and
how you can delete it.

## 2. Sign-in and guest mode

### 2.1 Guest mode ("Browse")

If you use the app as a guest without signing in, **your planner records are not stored on our server.** Everything you
write stays on this device only and is removed when you delete the app or reset the device. Syncing
between devices is not available in guest mode. Guests can buy Premium (§3.4); paid themes and stickers require
sign-in.

If you later sign in, the records on this device move into that account and are saved on the server.

### 2.2 Social sign-in

To keep your records across devices or to save purchased Premium to an account, sign in with one of the accounts below. Signing
in creates an account on our authentication server (Supabase Auth), and we receive the following from
the sign-in provider.

| Sign-in provider | What we receive |
|---|---|
| Apple (Sign in with Apple) | Apple user identifier, email address, name (only on the first sign-in, and only if you choose to share it). If you choose "Hide My Email", we receive only a **private relay address** created by Apple (@privaterelay.appleid.com). |
| Google | Google account identifier, email address, name, profile photo address (URL) |
| Kakao | Kakao account identifier, nickname. **We do not request your email or profile photo.** |

In the Android app, Google sign-in uses the device's Google account picker, Kakao sign-in uses the KakaoTalk app
(or the Kakao Account sign-in screen if KakaoTalk is not installed), and Sign in with Apple opens in a browser
window; we receive the same information listed above.

Under **Connected Accounts** in Settings you can link several social accounts to one account or unlink
them (at least one must remain). We receive the information in the table above for each account you link.

We use the email and name only to identify your account and show its connection status in Settings. We
do not use them for advertising or marketing, and we never show them to other users. The app has no
features for sharing records with other users.

**Revoking Sign in with Apple tokens:** if an Apple account is linked when you delete your account, the
app shows the Apple sign-in sheet once more, uses the one-time authorization code it returns to ask Apple
to disconnect the app (revoke the token), and then deletes the account. Neither the app nor our server
keeps Apple's tokens. If the revocation does not go through, for example because of a problem on Apple's
side or because you closed the sheet, the account is still deleted; in that case you can disconnect the app
yourself in iOS **Settings > Apple ID (your name) > Sign-In & Security > Sign in with Apple**. The **Android app** has no
Apple sign-in sheet, so it does not send a revocation request when you delete your account; you can
disconnect the app at https://account.apple.com under **Sign-In and Security > Sign in with Apple**.

## 3. Information we collect

### 3.1 Planner records you write

For signed-in users, records are saved on the device and also **synced to our server as a copy
(backup)**, so you can get them back after changing devices or reinstalling the app.

| Item | What is stored on the server |
|---|---|
| To-dos | Title, date, status (done, postponed, etc.), order, scheduled time |
| Events | Title, note, location, start and end time, color, repeat rule and repeat end date |
| Challenges | Title, length, reminder time, start and completion dates, sticker log (O, X or triangle per day) |
| Mandala charts | Board title, type and order; each cell's goal, note and progress |
| Notes | The day's one-line note (diary), weekly goals, daily challenge notes |
| Today's mood | Mood for each day (one of five levels) |
| D-days | Title, date, whether it is your featured D-day |
| Calendar marks (if created in an earlier version) | Each mark's name, shape and color, and the dates you stamped |
| Diary photo list | Identifiers of the photos attached to each day (the photos themselves: §3.2) |

These records are used only to provide the service (syncing across devices and backup). We do not read
them or use them for analytics or advertising (except to respond to lawful requests or to support
requests you make).

**Records you delete in the app:** when you delete a to-do, event, challenge, mandala chart, note, mood,
D-day or calendar mark, the server copy is not removed right away; it is **only marked as deleted**. This lets us
recover records lost to a device error or a faulty sync. Records marked as deleted are not shown in the
app, and they are **permanently deleted together with your account** when you delete it.

### 3.2 Diary photos

When you attach photos to a day's note (1 per day free, 3 per day with Premium), the app shrinks each
photo so its longer side is at most 1600 pixels, keeps it on this device and, if you are signed in,
uploads it to a **private storage area** on our server. Storage is separated by account so only you can
read and write your photos, and it cannot be opened through a public address.

The camera and photo library are used only when you tap to attach a photo, and the app does not access
any photos other than the ones you pick. When you delete a photo in the app, it is deleted from the
server as well.

### 3.3 Pet and petals

Planner activities such as completing to-dos or logging your mood earn **petals** (called carrots in earlier
versions), the pet's currency, which you can spend on pet features such as decorations for the yard or
hatching an egg right away. For signed-in users, petals are managed on the server to prevent abuse, and the
pet is synced to your account so it carries over when you change devices. We store:

- Petal earning and spending records: type of activity (for example, completing a to-do), amount earned
  or spent, what they were spent on, a key that prevents double crediting, the date on your device, and the
  time. When you get a decoration, which one.
- How decorations are arranged in your pet's yard
- Your pet's state: its name, animal and personality, growth points, when and how often you fed and petted it,
  your last visit, its condition after a long break, and the names and dates of pets you have been with
- Activity counts while an egg is incubating: the type and number of activities per day, and how many were in
  the morning or at night (the last 14 active days). These are used only to decide which animal hatches and
  are erased once it hatches.

We do not look at what you write in notes, which mood you chose, or your period records to decide the animal.
Petals are not sold for money and cannot be exchanged for cash.

### 3.4 Purchase information

In the iOS app, premium and paid themes are bought through the App Store. To confirm that a purchase made while signed in is
genuine, the app sends the transaction information signed by the App Store to our server, which checks
the signature against Apple's certificates and then stores:

- Product, product type (subscription, lifetime or item), platform, the store's original transaction
  number, purchase time, subscription expiry time, and environment (real purchase or test)

Tape rolls (consumables whose length goes down as you use them) are not stored in the record above; instead
we save one line in the tape records in §3.10 with the pattern, length received, transaction number and
time. Stores do not restore consumable purchases, so this record is the only basis for protecting your
remaining length. You need to sign in to buy tape rolls.

When you start a purchase, the app also passes **your account identifier in the app** to Apple to link
the payment to your account. To keep your entitlements accurate when a refund, renewal or expiry happens
outside the app, we receive **App Store Server Notifications** from Apple and update or remove the records
above. **The app never receives or stores card numbers or other payment details**; Apple handles them
directly.

**Premium bought without signing in:** the app unlocks Premium by checking only the store purchase records on your
device. It does not send payment information to our server or pass an account identifier to the store. If you later
sign in, the app sends the transaction information to our server to save the purchase to your account, and the
paragraphs above apply from then on.

**Android (Google Play Billing):** in the Android app, purchases go through Google Play Billing. When you
start a purchase, the app passes **your account identifier in the app** to Google to link the payment to
your account. The app sends the **purchase token** issued by Google to our server, which checks the
purchase with the Google Play Developer API and stores the same items listed above (the Google Play order
number is stored as the original transaction number; the purchase token itself is not stored). Refunds,
renewals and expiries are applied when we receive Google's **Real-time developer notifications** (through
Google Cloud Pub/Sub). Google handles payment details directly; the app never receives or stores them.

If you restore the same App Store or Google Play purchase on a different account, the entitlement moves to the account
that restored it (one purchase applies to one account only).

### 3.5 Notifications

- **Event reminders (server push):** when you set a reminder on an event, our server sends it directly
  through the Apple Push Notification service (APNs) so it arrives on time even if you haven't opened the
  app for a while. For this, the server stores your **device's push token** (with platform and whether it
  is a real or test environment) and the **reminders to send** (notification title, event title, time to
  send, time sent). We do not use Firebase or any other push service.
  - The push token is removed from the server when you sign out, and tokens that Apple reports as no longer
    valid are removed too.
  - Records of sent reminders are deleted automatically **30 days after they are sent**. When you edit or
    delete an event, its unsent reminders are changed or deleted as well.
  - If you turn off notification permission on your device, Apple does not issue a token and server push
    is not used.
- **Challenge reminders and all other notifications** are **local notifications** scheduled on your
  device and do not go through our server. In guest mode, event reminders are local notifications too.
- **The Android app does not use server push.** All notifications, including event reminders, are
  scheduled on your device, so no push token or reminder is stored on our server.

### 3.6 Information collected automatically

- **Access logs** — when the app talks to our server, access and error records such as IP address,
  request time and account identifier are kept in the logs of our server provider (Supabase). They are
  used only for security and troubleshooting and are deleted automatically when the provider's log
  retention period ends.
- **Optional rewarded ads:** Starting with the tape roll update, the app again includes the Google AdMob SDK and Google's consent tool (UMP). Ads are requested only when someone 16 or older chooses to watch one to get tape or use a pet feature; see §12 for how that information is handled. We do not use any other third-party app analytics or crash-reporting service.
- **Usage time records** — to improve the app and produce usage time statistics, the app sends our server
  the start and end time of each stretch it is open on screen, along with the device type (iOS or Android)
  and app version. These records are grouped by a random number the app creates on this device, plus your
  account identifier if you are signed in. Guests (including users under 14) are recorded the same way. We
  never send your name, email, a hardware device identifier or anything you write in the app. Turn off
  **Settings > Usage time stats** to stop sending them; records not yet sent are deleted as well.

### 3.7 Information stored only on your device

The following stays **on this device only** and is never sent to our server.

- **App lock passcode:** the four-digit passcode is not stored as is; only a transformed value (hash) is
  kept in the device Keychain.
- **Face ID / Touch ID / Android biometrics:** iOS or Android handles authentication. The app never
  accesses or stores face, fingerprint or other biometric data; it only learns whether authentication
  succeeded.
- **Data for Home Screen and Lock Screen widgets:** today's to-do titles, today's mood and your featured
  D-day are placed in a shared storage area on the device reserved for the app (App Group) so the widget
  can read them. If you add a widget, this content is shown on your Home Screen or Lock Screen and may be
  seen by anyone who can see your device.
- **Focus timer records, app settings such as theme, font and time zone, and scheduled local
  notifications**
- **Sign-in state:** your sign-in session is kept securely in the device Keychain.
- **Period record key:** the key that encrypts your period records is kept only in the device Keychain (iOS) or Keystore (Android) (§3.11).

### 3.8 Export and sharing

The monthly **PDF diary** and **monthly recap card** are created on your device and go only where you
choose on the share sheet (Messages, Save to Files, etc.). The app does not send their contents to our
server. The recap card contains only your mood distribution and record counts, never your diary notes or
photos.

### 3.9 Looking up outside information

- **Public holidays:** to show holidays on the calendar, the app looks up Google Calendar's public holiday
  calendars. It sends no records or account information, only the country and year requested.
- **PDF fonts:** the first time you create a PDF diary in Japanese or Chinese, the app downloads a font
  file from Google Fonts.

In both cases your device's IP address may reach Google as part of the connection.

### 3.10 Tape roll records (when signed in)

When you use tape rolls, we save the following to your account. We use it only to keep your remaining
length after reinstalling or changing devices, and to enforce the ad reward limit and match purchases and
refunds.

- Pattern, change in length (cm), reason (welcome gift, ad reward, purchase, refund or use), a key that
  prevents the same event from being recorded twice (the store transaction number for purchases, the ad
  transaction number sent by Google for ads, and a random value created by the app for use), time, and for
  ad rewards the date on your device (the basis for the limit of 3 per day)

The tape you stick on the page itself (position and shape) is saved with your planner records, like other
stickers. Length used while offline is noted on this device until it is sent to our server. Guests cannot
use tape rolls, and Premium users do not use up length, so no use records are kept for them.

### 3.11 Period log (end-to-end encrypted)

When you mark a period day on the calendar with a heart, the record is first saved on this device. The next
expected date is also calculated only on this device, from your past records.

- **Guests:** records stay only on this device and are never sent to the server.
- **When signed in:** so you can get your records back on a new device, they are **encrypted on this device first**
  and kept on the server as a single block. The server stores only the ciphertext (your daily records and edit
  times, encrypted with AES-256-GCM), the random value used for encryption, a fingerprint that tells keys apart, a
  format number and the time it was last saved.
- The key that decrypts it exists only in this device's Keychain (iOS) or Keystore (Android) and in the **recovery
  code** shown to you; it is never sent to the server. This means neither we nor our server provider can see your
  period dates. If you lose your recovery code, your records cannot be restored on a new device, and we cannot
  recover them for you.
- As an exception, if you separately agree to let **AI chat with your pet** use your period records and you ask about
  your period, the dates are decrypted on this device and pass through our server to OpenAI while the answer is made
  (§3.12). Even then, our server does not store them.
- Period records are not used for notifications, ads or analytics, and are not synced along with your other planner
  records.
- In **Settings > Cycle log** (“Period log” in earlier versions) you can turn the feature off (your records are kept), or use **Delete all** to
  erase the records on this device and on the server. After Delete all, only a ciphertext with no records remains on
  the server, and it is deleted when you delete your account.

### 3.12 AI chat with your pet

Your pet's answers are made by artificial intelligence, not a person. They can be wrong, and they do not replace
advice from professionals such as doctors or lawyers.

- **Consent:** We ask for your consent the first time you use it. You can withdraw it at any time in **Settings >
  AI pet chat**, and nothing is sent after that.
- **What is sent:** what you say and your recent messages from that day; your pet's name, kind and personality; your app
  language; and the parts of your notes, moods, to-dos, events, challenges, mandala charts, D-days and goals needed
  for the answer. Photos, your email and your account identifier are not sent. If something you wrote includes a name
  or contact details, those may be sent along with it.
- **Period records:** only if you separately agree, and only when you ask about your period, the recorded dates and
  the next expected date are sent. This is sensitive health information, so it is off by default.
- **Purpose:** only to make the answer and to block harmful questions and answers. It is not used for ads, and OpenAI
  does not use it to train AI.
- **Storage:** our server does not store the conversation or the diary content sent, and the conversation disappears
  when you close the app. Only if you turn on **Keep my chats**, your last 100 chats (500 with Premium) are saved **on this device only**; chats about periods, or where support lines appeared, are not saved. They are erased when you turn it off, delete your account, or remove the app. We store the date, time and result of each chat (answered, blocked, chats added) to count
  daily chats, and the time you agreed and the name of the AI model to confirm your consent.
- **Reports:** if you report an answer, only that question and answer are stored on our server for us to review.
- **When you may need help:** if something looks dangerous, such as talk of hurting yourself, we show helplines. We do
  not automatically contact any other organization.

## 4. Permissions

| Permission | Why we need it | If you decline |
|---|---|---|
| Notifications | Sends event and challenge reminders | You won't receive reminders |
| Camera | Takes a photo to keep with today's diary | Only taking photos is unavailable |
| Photo library | Chooses a photo to keep with today's diary | Only picking from your library is unavailable |
| Face ID (iOS) / biometrics (Android: fingerprint or face) | Unlocks the app lock with biometrics (if you turn on app lock) | You unlock with the four-digit passcode |
| Alarms & reminders (Android) | Delivers event and challenge reminders at the exact time you set | Reminders may arrive a few minutes late |

The Android app uses the system photo picker to choose photos and your device's camera app to take them,
so it does not ask for photo library or camera permission.

**You can use the app even if you decline every permission**; only the related feature stops working. The
app does not ask for location, contacts, calendars, health data or ad tracking permission.

## 5. Third-party processing

We **do not sell your information**. Information for optional rewarded ads may be sent to Google as described in §12; we do not otherwise provide your information to third parties (except when an investigative agency or
similar authority requests it through lawful procedures). We entrust processing to the companies below
only as far as needed to run the service.

| Processor | What they do | Privacy policy |
|---|---|---|
| Supabase Inc. | Authentication; storing planner records, diary photos, petal records and pet state, purchase verification records, push tokens and reminders; running server functions | https://supabase.com/privacy |
| Apple Inc. | Sign in with Apple, token revocation on account deletion, delivering push notifications (APNs), App Store payments and server notifications | https://www.apple.com/legal/privacy/ |
| Google LLC | Google sign-in (if you choose it), public holiday lookup, fonts for PDFs, Google Play Billing and Real-time developer notifications (Android); optional AdMob rewarded ads (§12) | https://policies.google.com/privacy |
| Kakao Corp. | Kakao sign-in (if you choose it); unlinking the app from your Kakao account when you delete your account | https://www.kakao.com/policy/privacy |
| OpenAI OpCo, LLC | Making answers and checking for harmful content in AI chat with your pet (if you agree) | https://openai.com/policies/data-processing-addendum/ |

### 5.1 International transfers

Some processors handle personal information outside Korea. As required by law, we disclose the following.

| Recipient | Country | Items transferred | When and how | Retention |
|---|---|---|---|---|
| Supabase Inc. | Republic of Korea (stored in the Seoul region). The processor is a US company and may process or access data from outside Korea when needed to run server functions or handle incidents | Account identifier, sign-in provider information (email, name, profile photo address, nickname), planner records (including notes, mood, D-days and calendar marks), encrypted period records (which neither we nor the processor can open), diary photos, petal records and pet state, purchase verification records, push tokens and reminder content, access logs | Whenever you use the app, over an encrypted connection | Until you delete your account (except as noted in §6) |
| Apple Inc. | United States | (With Apple sign-in) sign-in authentication requests, token revocation request on account deletion, push tokens and reminder content (notification title, event title), account identifier on purchase | On sign-in, deletion, notification and purchase, over an encrypted connection | Per each company's policy |
| Google LLC | United States | (With Google sign-in) sign-in authentication information; IP address when looking up holidays or fonts; (Android purchases) account identifier and purchase token | On sign-in, lookup and purchase, over an encrypted connection | Per each company's policy |
| OpenAI OpCo, LLC | United States and others (a US company that may process data on servers in other countries) | (If you agree) the conversation, pet details and diary content in §3.12; (if you separately agree) period dates and expected date | Each time you talk to your pet, over an encrypted connection | Up to 30 days; longer if needed by law or for safety |

No overseas transfer for AI chat takes place if you do not agree or if you withdraw your consent in Settings. In that
case only AI chat is unavailable.

For the other transfers, if you do not want your information transferred abroad, you can use guest mode (nothing is stored on the
server) or delete your account. In that case syncing between devices and purchases that require sign-in are not available.

## 6. Retention and deletion

- Account information and records synced to the server (including records you deleted in the app that are
  only marked as deleted) are kept **until you delete your account**.
- When you delete your account, your account information on the server (including linked social accounts),
  to-dos, events, challenges, mandala charts, notes, moods, D-days, calendar marks, encrypted period records, diary photos and their list, petal
  records, pet state and yard layout, tape roll records, purchase verification records, push tokens and reminders are **all deleted
  immediately**. Records left on this device are deleted as well.
- Diary photos you delete in the app are deleted from the server as well.
- Records of sent event reminders are deleted automatically 30 days after they are sent.
- Usage time records (§3.6) are deleted automatically after 1 year. When you delete your account, its usage
  time records are deleted immediately as well.
- AI chat counts and the questions and answers you report are deleted automatically after 90 days. Consent records are
  kept until you withdraw your consent or delete your account. When you delete your account, all of these are deleted
  immediately.
- Access logs are deleted automatically when the server provider's log retention period ends. A record of
  the account deletion (such as the deleted account's identifier) may remain in these logs until then.
- The payment history itself is kept by Apple or Google, whichever processed the payment, under its own
  policies and applicable law.
- Guest-mode records and information stored only on the device are deleted when you delete the app or use
  **Reset All Data** in Settings.
- Electronic files are deleted in a way that cannot be recovered.

## 7. Your rights

You can do the following at any time.

- **Access and correct** — you can view and edit all your records directly in the app.
- **Delete** — delete your account and your records on the server in **Settings > Delete Account**. If you
  have already removed the app, you can ask by email as described in
  [Delete your account](account-deletion-en.md).
- **Withdraw consent** — turn off permissions in your device settings, sign out, or delete your account.
- You can also exercise these rights by emailing us below. We will reply with the result within **10 days**
  of receiving your request.

## 8. Children under 14

My Freesia does not accept sign-ins (account creation) from children under 14. Before signing in, you are
asked to confirm that you are 14 or older. The answer stays on your device and is never sent to our server.
If you answer that you are under 14, you cannot sign in and can use the app only in guest mode, which stores
no planner records on our server. Guest records exist only on your device, so they are lost if you delete the app or
change devices.

If we nevertheless learn that personal information of a child under 14 was collected, we will delete it
without delay. A guardian can ask us to delete it by emailing us below.

## 9. Security

- All communication with our server is encrypted (HTTPS).
- The database uses row-level security (RLS) so **each user can access only their own records**. Purchase
  verification records and petal records cannot be changed by the app directly; they are written only
  through server functions.
- Diary photo storage is private, and only you can access your account's folder.
- Your sign-in session and app lock passcode are kept in the device Keychain.
- Period records are sent to the server only after being encrypted on your device (end-to-end encryption), and the key is never sent to the server (§3.11).
  Dates sent with your separate consent in AI chat are an exception, described in §3.12.

## 10. Changes to this policy

If this policy changes, we will let you know through an in-app notice or an update at least 7 days before the
change takes effect. Before using information we already have for new purposes, or starting a new third-party sharing
or overseas transfer, we will ask for your separate consent, and we will not use your information for that purpose
unless you agree. Until 2027-01-28, changes that work against you are announced 30 days in advance.
However, when we add a new feature and it stores new items only when you use that feature, the change applies
from that update, and we announce it at the top of this policy and in the update notes.

## 11. Contact

- Privacy officer: Hyeongseop Lee, Representative of 그이어 (GoWeAre)
- Email: go.we.are.official@gmail.com
- Response time: within 10 days of receipt

## 12. Optional rewarded ads (from the tape roll update)

This section applies from the tape roll update. The sticker trial ads in versions from 2026-11-03 to
2026-11-16 ended with the update that removed ads; while you keep using one of those versions, §12 of the
policy in effect at that time applies.

### Who and when

Ads are requested only when someone **16 or older** who is **signed in** taps “Watch an ad for 50 cm” on a
tape roll or one of the “Watch an ad” buttons on the pet screen (hatch now, new egg, call back; from the pet
egg update), or the button in AI chat that lets you watch an ad to talk more. The first time you tap one, we ask you to confirm that you are 16 or older. We do not collect your
birth date; only your selected age range is saved on this device. If you choose under 16, no ads are
requested, and you can correct a mistaken selection under **Age for optional ads** in Settings. You can use
basic features and buy tape rolls without watching ads, and you can use petals for the pet features instead.
You can watch up to 3 tape ads per day (by your device's date).

### Reward verification (server-side verification)

Google, not the app, confirms whether you watched the ad to the end. For this, when an ad is requested the
app includes **your account identifier in the app** (a random ID created when you signed in, not your email
or name) and **the chosen pattern and your device's date** in the ad request sent to Google. When you finish
the ad, Google signs these values together with the ad transaction number and sends them to our server,
which checks the signature and then adds 50 cm to that account's tape records (§3.10). Pet ads carry
only your account identifier and a value marking them as pet ads. Our server does not add that confirmation
to your account records, though it may remain in access logs.
AI chat ads carry only your account identifier, a value marking them as AI chat ads and your device's date; once
confirmed, we add chats to that account. Your conversation and diary content are never sent to the ad company.

### Advertising data and purposes

Google may process your IP address and the approximate location inferred from it, device/app/developer
identifiers, ad views and interactions, crash/performance diagnostics, and the reward verification values
above, for ad delivery, measurement, troubleshooting and fraud prevention. The app does not ask for
permission to access the advertising identifier (IDFA).

The app requests non-personalized ads; these still involve the processing described above. Planner content,
moods, diaries, photos and social sign-in information such as your email or name are not included in ad
requests. The ad SDK may use local storage and similar technologies for ad delivery and consent management.

### External processing and controls

Before requesting ads, Google UMP checks your consent status and shows a choice screen where required. You
can change related choices under **Ad privacy options** in Settings (shown only when needed, depending on
your region and consent status); the available options vary by region and device settings. Declining ads
does not affect basic features or the tape and Premium you have bought.

Google LLC receives the information above over encrypted connections and may process it on servers in the
US and other countries. Retention and deletion follow Google's policies and your consent and settings;
deleting your account in the app does not necessarily delete all of Google's advertising records. Tape
records on our server are deleted when you delete your account (§6).

- [Google Privacy Policy](https://policies.google.com/privacy)
- [How Google uses information from apps using its services](https://policies.google.com/technologies/partner-sites)
