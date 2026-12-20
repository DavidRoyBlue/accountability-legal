---
title: Accountability privacy policy
---

# Accountability privacy policy

*Effective December 20, 2026.*

Accountability is an app for Windows, Mac, iPhone, iPad and Android that makes the apps and sites you choose harder to reach, under commitments you set yourself, and lets a person you trust approve a way out. It is made by UGQC inc. ("we"). This policy says what the app reads on your devices, what it sends to us, who can see it, how long we keep it and how to have it deleted.

Questions, or a request about your data: **support@ugqc.ca**.

## What we never do

We do not sell your data, show ads, or use your data for advertising. There are no analytics or crash-reporting services in the apps. Nothing is shared with anyone you have not chosen, apart from the service providers listed below, who handle it only to run the app.

## Your account

- **Your email address** and **a name** (by default the part of your email before the @). You sign in with your email and a password, or with a link we email you.
- **Your settings**: your commitments (what they block, when, for how long, their allowances and way out), your focus hours, your emergency pass, and at Level 4 on Windows the name of the Focus account and the apps and folders it may use.
- **Your trusted person**, if you choose one: the name you give them, and their phone number or email address. They are asked to accept before anything is sent to them, and can stop text messages at any time by replying STOP.

## What each device reads, and what it sends

Every device you link gets its own key and sends us: its name (for example the computer's name, or the phone's model), its system and app versions, and whether each part of its protection is working (a "heartbeat"). A Windows PC and an Android phone also send an identifier that tells the same device apart when it is linked again; on Windows this is a scrambled form of the machine's own identifier.

**Windows and Mac.** The app reads which program is in front, the address in your browser's address bar, and whether a blocked program is running, so it can block what your commitments cover. It sends us the time you spend in each program and on each site, in five-minute blocks, and the time you spend watching each YouTube channel. A window's title is never sent. When a Windows PC meets a game program it does not recognise, it sends the program's file name, product name and publisher certificate, never its folder or who ran it. Windows also reads the time from public time services (drand), which see only the PC's internet address. On Windows at Level 4, it also manages a separate Windows account and its rules, from what you set in the app.

**Android.** The app uses Android's Accessibility service to see which app is in front, the address in the address bar of Chrome, Brave, Edge, Firefox, Firefox Focus, Samsung Internet, Opera and DuckDuckGo, where the YouTube links on a page lead, and what is on the screen in the YouTube app. It uses this to cover a blocked app with its own screen, to type a new address into the browser's bar to take you off a blocked page, to show a countdown when an allowance runs out, and to warn you when you open the settings that would turn it off while a commitment runs. If you turn on notification access, it also reads what the YouTube app and the browsers are playing (the title and the channel), to pause a blocked video; it reads no notification. It sends us the time you spend in each app, on each site in those browsers while a commitment runs, and watching each channel your rules name. If you turn on usage access, it reads Android's own record of your app time over the last seven days to show it to you; that record never leaves the phone. If you use the Guardian app, which is not on Google Play, the key it pairs with is kept with your account so a reinstalled Guardian pairs again. The app shows you each of these on a screen of its own, and asks for your agreement, before Android's setting opens.

**iPhone and iPad.** The app uses Apple's Screen Time. Apple does not let the app see which apps or sites you use; it sends us only the time spent on an allowance you use.

**On every device**, the app also sends us an event when it blocks something (the app, or the address of the page), when protection is turned off or tampered with, and when an allowance or an emergency pass is used. When you open a YouTube video in a browser, the device sends us the video's id, and we ask YouTube for its channel and title (see "YouTube" below).

## Who can see what

- **You** can see everything above, from any of your devices and the dashboard.
- **Your trusted person** can see: your name, your email address and your settings, the commitments that ask them, the requests they decide, your devices and whether their protection is working, and the events above (what was blocked, and when protection was off). They cannot see the time you spend in apps and sites, nor an allowance you use without asking them.
- When you send a request to your trusted person by text message or email, it contains your name, the commitment's title, what you ask to change and the reason you give.

## Service providers

| Provider | What it does | What it receives | Where |
|---|---|---|---|
| Supabase | hosts our database and server functions | everything above | Canada (Montréal) |
| Google Cloud Run | signs the Windows Level 4 policy | that device's policy and your account id | Canada (Montréal) |
| Twilio | sends and receives text messages to your trusted person | their phone number and the message | United States |
| Resend | sends email | the recipient's address and the message | United States |
| YouTube Data API (Google) | names a video's channel and title | the video's id, never who watched it | United States |

## YouTube

Accountability uses YouTube API Services to look up the channel and title of a YouTube video. We send YouTube only the video's id, and we keep the answer (the channel, the title, the category and the length) in a shared cache that is not linked to you. By using Accountability's YouTube features you agree to be bound by the [YouTube Terms of Service](https://www.youtube.com/t/terms). Google's handling of data is described in the [Google Privacy Policy](https://policies.google.com/privacy).

## How long we keep it

- Heartbeats: seven days.
- Everything else (your account, commitments, devices, events and usage): until you delete your account.
- On an Android phone, the time already sent is kept on the phone for two days, and Android's own record stays where Android keeps it.

## Deleting your account

You can delete your account in the app (Account › Delete account) or by writing to **support@ugqc.ca** from your account's email address; [how to ask, and what is deleted](delete-account.html).

When you delete it, your sign-in, your email address and your name, your notifications, your passkeys, your heartbeats and your usage are deleted at once. A commitment you made cannot be escaped by deleting your account: while one is still running, its devices keep enforcing it and your trusted person is still asked, so we keep what it needs (the commitment, its devices, its events, its requests and your trusted person's contact) until it ends by its own terms, and then delete them within the hour. A commitment with no end date keeps them until it is ended through its way out. Until then, signing in again with the same email address restores the account.

Text messages and emails already sent stay with Twilio and Resend under their own policies.

## Children

Accountability is for adults. It is not meant for children under 18, and we do not knowingly hold a child's data.

## Changes

If this policy changes, the new version is posted here with its date, and the app shows the new words before you agree to a permission again.

## Contact

UGQC inc. — **support@ugqc.ca**
