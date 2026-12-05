# Cibim privacy policy

*Effective 5 December 2026.* [Azərbaycanca](az.md)

Cibim is an app for keeping track of a household's spending and income. It is made by Fakhri Aliyev, an independent
developer. This page explains what Cibim does with your information. The short version: everything you enter stays on
your iPhone, there is no account and no server, and the developer never sees any of it.

## What Cibim does not do

- It has no sign-up, no account and no server of its own. Nothing you enter is sent to the developer.
- It has no ads, no analytics, no crash reporting and no tracking of any kind, and it contains no third-party code that
  sends data anywhere.
- It does not sell, share or rent any information, because it has none to give.

## What Cibim keeps on your iPhone

Everything below is stored only on your device, inside the app's own storage (shared with Cibim's home-screen widgets,
so they can show your balance and today's spending):

- your entries: amounts, dates, categories, shops, notes, who each expense was for;
- your accounts (including, if you type them in, a card's last four digits, so a bank message can be matched to the
  right account), their currencies and the exchange rates you type in, categories, people, debts, loans and payment
  reminders;
- photos you choose for people, picked from your photo library;
- items read from receipts you scan;
- bank messages you paste in or send from Shortcuts, until you confirm or skip them;
- your settings, such as theme, language and app lock.

Deleting Cibim deletes all of this from your iPhone.

One more thing is kept, in your iPhone's Keychain rather than the app's storage: the date you first used Cibim. It
exists so that people who used Cibim early can be recognised if paid features are ever added. It is a date and nothing
else, it is never sent anywhere, and because the Keychain outlives an app, it stays if you delete Cibim and install it
again.

## Backups

If you turn backups on, Cibim writes a backup file each night to a folder **you pick**, for example a folder in iCloud
Drive or on your iPhone. Cibim keeps the last seven there. The developer cannot see that folder. If the folder is in
iCloud Drive, Apple stores the file under [Apple's privacy policy](https://www.apple.com/legal/privacy/). You can turn
backups off and delete the files at any time.

## What Cibim sends over the internet

### Receipts

When you scan a receipt's QR code or type its fiscal ID, Cibim asks Azerbaijan's tax service
(`monitoring.e-kassa.gov.az`) for that receipt's picture. The request contains only the fiscal ID, the same request the
tax service's own website makes. No name, account, amount or anything else about you is sent. What the tax service does
with requests is covered by its own terms. If you choose to open the receipt on the tax service's website, it opens in
your browser.

### NurAI, the accountant (only if you set her up)

**Not in the App Store version for now.** In the version on the App Store, NurAI's AI features and hearing Azerbaijani with AI are switched off: no API key can be added, and nothing is sent to an AI provider. Her page shows only what your iPhone works out itself. The rest of this section describes them for when they return.

NurAI is an optional assistant that writes reports about your spending and answers questions about it. She works only
after you paste in **your own** API key from Anthropic (Claude), OpenAI (ChatGPT) or Google (Gemini) and agree to what
she sends. Then, each time you ask her something or she writes a report, Cibim sends a summary of your data straight
from your iPhone to the provider whose model you picked (`api.anthropic.com`, `api.openai.com` or
`generativelanguage.googleapis.com`), under your own account there: balances, planned payments, debts and loans, your budgets (each one's categories, limit,
what was spent and the alerts set), spending by
category for the last six months, the last 60 days of entries (amount, date, shop, category, account, who it was for,
labels and notes), the name and amount of bank payments waiting to be confirmed that hold a tax or commission or look like a
planned payment or debt being paid, the payments Cibim has learned to recognise, items from scanned receipts, what you asked her to remember, and the chat. If you also turn on her helper, receipt
photos you scan and voice sentences the phone misheard are sent to the helper's provider to be read. If **Smart
predictions with NurAI** is on (Settings > Quick add & templates) and the helper is set up, then when you pick a category
whose usual choices aren't clear yet, the category, the shop and amount typed so far, and your recent choices for that
category (sub-categories, who they were for, labels and shops, by name) are sent to the helper's provider so it can guess
who the entry is for and its labels; and for receipt lines Cibim couldn't place, the shop and those lines' names are sent so it can suggest what they are. Learning your usual choices without NurAI happens only on your iPhone and sends
nothing. Bank messages,
card digits and backups are never sent. The developer receives none of it. Each provider handles it under its own
privacy policy and API terms ([Anthropic](https://www.anthropic.com/legal/privacy),
[OpenAI](https://openai.com/policies/privacy-policy), [Google](https://policies.google.com/privacy)); their API terms
say API data is not used to train their models (for Google, on a paid key). Keys stay in your iPhone's Keychain and are
never in a backup. You can turn sending off, or
remove the key, in Settings > NurAI at any time.

### Hearing Azerbaijani with AI (only if you turn it on)

Not in the App Store version for now (see NurAI above).

The iPhone's own speech recognition has no Azerbaijani. If you turn on **Hear Azerbaijani with AI** in Settings > NurAI
and agree to what it sends, then each time you speak in Azerbaijani, to add an entry or to talk to NurAI, Cibim records what you say and sends
the short recording straight from your iPhone to Google (Gemini, `generativelanguage.googleapis.com`) or OpenAI
(`api.openai.com`), whichever you picked, under **your own** API key, to be written out as text. The names of your
accounts, shops, categories and people go with it, so they are spelled right. Cibim does not keep the recording: the
file is deleted from your iPhone as soon as the answer comes back, or the attempt fails, and the developer never
receives it. The provider handles the recording under its own privacy policy and API terms
([Google](https://policies.google.com/privacy), [OpenAI](https://openai.com/policies/privacy-policy)), which allow it
to keep what is sent for a limited time; their API terms say API data is not used to train their models (for Google, on
a paid key). It is off until you turn it on, asks before the first recording is sent and again if you pick the other
provider, and can be turned off at any time. Claude (Anthropic) is never sent a recording.

Nothing else in Cibim uses the internet.

## Camera, microphone, speech, Face ID and notifications

Cibim asks for these only when you use the feature that needs them, and you can say no or change your mind in the
iPhone's Settings at any time.

- **Camera**: to scan a receipt's QR code or take a photo of a receipt. The text is read on your iPhone by Apple's
  built-in text recognition. Only the items are kept; the photo is not.
- **Microphone and speech recognition**: when you add an entry by voice, Apple's speech recognition turns what you say
  into text to fill in the entry. Where your iPhone can do this on the device, it does. Otherwise Apple processes the
  audio under [Apple's privacy policy](https://www.apple.com/legal/privacy/). Cibim keeps no recording. When you talk
  to NurAI through her button, the same speech recognition turns your words into text, and that text is sent to her
  as a chat message, to the AI provider you agreed to, exactly like a message you type. Only if you turn on Hear
  Azerbaijani with AI (above) is what you say recorded, sent to the provider you picked and deleted.
- **Face ID or Touch ID**: when app lock is on. iOS does the check and only tells Cibim whether it passed. Cibim never
  receives your face or fingerprint data.
- **Notifications**: reminders you turn on, such as the evening reminder and payment reminders. They are scheduled on
  your iPhone; nothing is sent to a server.

## Exporting

When you export a CSV file, Cibim creates it on your iPhone and you choose where it goes: a folder, or an app you share
it with. What happens to it after that depends on where you send it.

## Children

Cibim is not aimed at children and collects no information from anyone.

## Changes

If this policy changes, the new version will be posted on this page with a new date. Since Cibim collects nothing,
a change could only be about a new feature, and it will say so here first.

## Contact

Questions about this policy can be asked by opening an issue at
[github.com/aliyevfexri/cibim-privacy/issues](https://github.com/aliyevfexri/cibim-privacy/issues).
