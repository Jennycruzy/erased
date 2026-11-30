# Erased

**Make every company you forgot forget you, and prove they did.**

**Demo video (2:50):** [youtu.be/ccclWYaFk2M](https://youtu.be/ccclWYaFk2M) ·
**Live:** [forget-me-hybrid.web.app](https://forget-me-hybrid.web.app) ·
**Try it in 90 s:** [/judge](https://forget-me-hybrid.web.app/judge) ·
**Live run:** [/run](https://forget-me-hybrid.web.app/run) ·
**Evidence:** [/evidence](https://forget-me-hybrid.web.app/evidence) ·
**Install:** [Chrome Web Store](https://chromewebstore.google.com/detail/erased/egonbfigikkhgkhpplihdmldknhokegh) ·
**Downloads:** [Chrome extension zip](https://github.com/Jennycruzy/erased/releases/latest/download/erased-extension.zip),
[Android APK](https://github.com/Jennycruzy/erased/releases/latest/download/erased-android.apk)
([SHA-256](https://github.com/Jennycruzy/erased/releases/latest/download/SHA256SUMS.txt)), iPhone: [build it](#iphone)

Built with [Firebase AI Logic](https://firebase.google.com/docs/ai-logic) hybrid inference: Gemini Nano in Chrome
and on Android, Apple's on-device model on iPhone, and Gemini in the cloud only for public pages, or for one email
when you allow it.

**Measured on a real inbox:** 30 real deletion requests → 27 companies answered → 19 of them asked for one more step
first → Erased named each step and wrote the answer → **9 accounts are now deleted or gone**, 4 of which you can check
yourself in ten seconds. 5 more companies hold no account, and 7 were caught still sending marketing after the request.

**What it does that a request sender doesn't:**
- **Your inbox never leaves your device.** The list of every company you use is built `ONLY_ON_DEVICE`; it is never
  uploaded, not even to us.
- **It doesn't stop at "sent".** It reads each reply, names the one step the company put in your way, answers it
  with the law that backs you, counts down the legal deadline and writes the regulator complaint when it runs out.
- **It proves the end.** "Deleted" counts only when the company says so in its own words, or its own sign-in page no
  longer knows you. [Proof below](#proof-gone-in-their-own-words).

## The problem

Every sign-up leaves a copy of you behind. One real inbox (the maker's, 8,771 emails, counted on the device from
headers only on 19 Nov 2026) holds account emails from **845 companies**; **365** have not written in three years,
and **4** were breached *after* the sign-up (Substack, LinkedIn, Crunchyroll, Vimeo). The public
[Have I Been Pwned](https://haveibeenpwned.com/) catalogue lists **1,052 breaches and 17.9 billion breached
accounts**. It isn't one unusual inbox: a NordPass survey of 1,509 of its users (March 2024) found the average person holds
[**168 passwords for personal accounts**](https://www.globenewswire.com/news-release/2024/05/21/2885556/0/en/People-have-around-170-passwords-on-average-study-shows.HTML),
and that counts only accounts with a password, not the ones opened with "Sign in with Google".

The law already says you can make them delete it: GDPR and UK GDPR Art 17, California's CCPA, Canada's PIPEDA,
Nigeria's NDPA s.34. Almost nobody uses it. In 2025, 32 European data protection authorities reviewed how 764
organisations handle erasure, and found that "the majority of the enquired controllers had not received a single
request for erasure in the last two years"; where people do ask, it often ends with the regulator: at the Dutch and
Luxembourg authorities, erasure "requests account for around 19% of the total number of complaints received"
([EDPB, Feb 2026](https://www.edpb.europa.eu/system/files/2026-02/edpb_cef-report_2025_right-to-erasure_en.pdf), pp. 11 and 24). Three things stop people:

1. **You don't know who has your data.** Nobody remembers 845 sign-ups, and tools that find them for you usually
   want your whole inbox on their servers.
2. **The request stalls.** When we sent 30 real requests, **19 of the 27 companies that answered asked for one
   more step first**: sign in yourself, use our form, click a link, prove it's you, reply YES. Miss it and nothing
   happens.
3. **Nobody checks.** **7 of the 30 companies kept sending marketing or sign-up nudges after the request**
   (Codecademy, Grammarly, monday.com, Skillshare, Slack, Todoist, Zapier). "Deleted" is a promise you can't see.

## How Erased fixes it

| Step | What Erased does | Where it runs |
|---|---|---|
| **Find** | Reads welcome, verify, password-reset and receipt emails in Gmail and lists every company you hold an account with, and when you joined. | **Gemini Nano on your computer** (`ONLY_ON_DEVICE`). Your mail never leaves it. |
| **Flag** | Matches each company against the breach catalogue: red if it was breached after you joined, grey if it has been silent for 3+ years. | On your computer (bundled catalogue). |
| **Ask** | Writes the legal deletion (or stop-marketing) letter for the law where you live (for GDPR countries in Spanish, French or German where that is your language), to the right privacy team from a public directory of 2,189 companies; Gmail opens it and you press Send. | Directory built once in the **cloud** from public privacy pages (Gemini, URL context); matched on your computer. |
| **Coach** | Reads each reply, names the one step it asks for, quotes the sentence, and writes your answer, with the legal line that backs you. | **On the device** (Gemini Nano, or Apple's model on iPhone). Rules decide first. |
| **Prove** | Keeps watching: marketing after the request turns the company red, with a "stop now" letter and a dated complaint pack addressed to the right regulator (ICO, CNIL, the Irish DPC, the Dutch AP, the Garante, the AEPD, the CPPA, Canada's OPC or Nigeria's NDPC), with a link to its complaint page. | On the device. |

## Judges: 3 minutes, no install

| Time | Open | Press | What you should see |
|---|---|---|---|
| 0:00 | [/judge](https://forget-me-hybrid.web.app/judge) in desktop Chrome | **Read all 10** | Ten real company replies read in **your** browser. Each row says who read it (**Gemini Nano on this computer**, or Gemini in the cloud if your Chrome has no Nano), what it found and the sentence it points at, the decision, and ✓ against our hand label. On our M1 Mac with Nano: 10 of 10, about 3 s each. |
| 1:30 | Any row's answer card | **Copy the reply** / **Open it in Gmail** | The reply Erased writes for that company, with the law where it applies. Open *Your details*, pick another country and press **Read it** again: the legal line changes with the law. |
| 2:00 | [/run](https://forget-me-hybrid.web.app/run) | scroll | The 30 real requests: who replied, how fast, every hoop with the company's own words, and the 7 still emailing after the request. |
| 2:30 | [/evidence](https://forget-me-hybrid.web.app/evidence) | scroll | The measured accuracy on 66 hand-labelled replies, held-out results, and where every read ran. |

**10 more minutes:** install the [extension](https://chromewebstore.google.com/detail/erased/egonbfigikkhgkhpplihdmldknhokegh) on
your own Gmail, the [Android APK](https://github.com/Jennycruzy/erased/releases/latest/download/erased-android.apk) (tap *Try a real
reply*), or build the [iPhone app](#iphone). Steps under [Run it](#run-it).

**Judging criteria: where to look**

| Criterion | The short answer | See it |
|---|---|---|
| **Technological implementation** | Firebase AI Logic hybrid inference in four apps (extension, website, Android, iPhone) sharing one Coach. Private mail is read `ONLY_ON_DEVICE`; public privacy pages `ONLY_IN_CLOUD` with URL context; a company's reply `PREFER_ON_DEVICE` only if you allow it. App Check enforced, Remote Config, Firestore, Hosting, Test Lab. 247 tests. | [Built on Firebase](#built-on-firebase-every-piece-live) · [Why hybrid](#why-hybrid) · [Accuracy](#accuracy) |
| **Design** | A complete loop, not a demo: find every account, send the request, read the reply, answer the hoop, count the deadline, write the complaint, prove the end. A 90-second judge page with no install. | [/judge](https://forget-me-hybrid.web.app/judge) · [What you see](#what-you-see) |
| **Potential impact** | Real requests to real companies from a public inbox: 9 accounts now deleted or gone, 4 checkable by you in ten seconds; 66 real replies scored on real Samsung and Google phones (65/66, 63/66). A directory of 2,189 companies' deletion routes, each quoted from its own privacy page. | [Proof](#proof-gone-in-their-own-words) · [/run](https://forget-me-hybrid.web.app/run) · [/directory](https://forget-me-hybrid.web.app/directory) |
| **Quality of the idea** | Hybrid is the point, not a feature: the list of every company you use is the most private thing in your inbox, so it never leaves the device; the public law and privacy pages are where the cloud helps. | [The problem](#the-problem) · [How Erased fixes it](#how-erased-fixes-it) |

## Proof: gone, in their own words

We sent real deletion requests from a public demo inbox (`erased.demo.inbox@gmail.com`) and did not take our own
app's word for the results. This is what each company says now, copied word for word. Four of them you can check
yourself in ten seconds.

| Company | Result | In the company's own words | Check it yourself |
|---|---|---|---|
| **Zapier** | ✅ **Deleted** | *"No users exist with that email."* (Zapier's password-reset page, 27 Nov 2026) | [zapier.com/app/login/forgot](https://zapier.com/app/login/forgot), enter the demo address |
| **Medium** | ✅ **Account gone** | *"Sorry, we didn't recognize that email."* (Medium's sign-in page, 27 Nov 2026; the account signed up with Google on 19 Nov) | [medium.com/m/signin](https://medium.com/m/signin) → Sign in with email |
| **Asana** | ✅ **Deleted** | *"I can confirm that your Asana account associated with erased.demo.inbox@gmail.com has now been deleted."* (Asana Support, 23 Nov 2026) | [live run](https://forget-me-hybrid.web.app/run#proof) |
| **Skillshare** | ✅ **Deleted** | *"We have taken action per your request."* (Skillshare's Privacy Team, about its Deletion request, 28 Nov 2026) | [live run](https://forget-me-hybrid.web.app/run#proof) |
| **Wix** | ✅ **Account closed** | *"We've deactivated your account, you will no longer be able to log into your account."* Its data is *"deleted 7 days after receiving this message"* (Wix Customer Care, 23 Nov 2026) | [live run](https://forget-me-hybrid.web.app/run#proof) |
| **Grammarly** | ✅ **Deleted** | *"Your account has been deleted."* (Grammarly's own page after we pressed Delete Account, the step its reply asked for, 28 Nov 2026) | [screen recording, 36 s](https://github.com/Jennycruzy/erased/releases/download/v1.0/erased-grammarly-deleted.mp4) |
| **Airtable** | ✅ **Account gone** | *"Create your profile. Signing up as erased.demo.inbox@gmail.com."* (Airtable's sign-in page after we deleted the account, the step its reply asked for, 28 Nov 2026) | [airtable.com/login](https://airtable.com/login), enter the demo address · [deletion, 20 s](https://github.com/Jennycruzy/erased/releases/download/v1.0/erased-airtable-deleted.mp4) |
| **monday.com** | ✅ **Account gone** | *"We couldn't find this email."* (monday.com's sign-in page, 28 Nov 2026, two days after its privacy team wrote that our request was in progress) | [auth.monday.com/auth/login_monday](https://auth.monday.com/auth/login_monday), enter the demo address |
| **Substack** | ✅ **Deleted** | *"I've deleted your data and account per GDPR."* (Substack Standards & Enforcement, 28 Nov 2026, two days after we sent the "YES. I AGREE." that Reply Coach wrote for the step its first reply asked for) | [live run](https://forget-me-hybrid.web.app/run#proof) |
| **Kaggle, Spotify, SurveyMonkey, Typeform, Zoom** | ✅ **No account held** | Each wrote back that it holds no account for the address. | [live run](https://forget-me-hybrid.web.app/run) |

Zapier, Medium and Skillshare each put a step in front of deletion that only a person could pass: a fresh password
check that looped back to Google sign-in, a "verify you are human" page, and a captcha on the deletion form.
Reply Coach named each step, and all three were cleared on 27 Nov.

## No Gemini Nano on your laptop? Erased still works

Gemini Nano needs a strong computer, and many judges' laptops don't have it. That is exactly what hybrid inference is
for. In the extension's **You** tab ([Chrome Web Store](https://chromewebstore.google.com/detail/erased/egonbfigikkhgkhpplihdmldknhokegh), version 1.1.0), switch on **"If this computer has no on-device AI, let Gemini in the cloud read
companies' replies to my requests"**. Erased then reads each company's reply with Firebase AI Logic in
`PREFER_ON_DEVICE` mode: on Gemini Nano when this computer has it, otherwise in the cloud, following Remote Config's
model order. Every reply says which model read it: *Read by Gemini Nano on this computer* or *Read by Gemini in the
cloud (you allowed it)*. The switch is off unless you turn it on, and your inbox scan never leaves the computer.

**Tested on 27 Nov 2026** in Chrome with the on-device model switched off, on the real demo inbox: with the switch off
nothing was read; with it on, Gemini in the cloud read **11 of 12** real company replies, and Reply Coach named the
**same next step as on-device Gemini Nano for all 11**, including Asana's deletion confirmation.

## Use it on your own inbox

Anyone with Gmail can run Erased on their own mail, in Chrome on a computer: install the
[extension from the Chrome Web Store](https://chromewebstore.google.com/detail/erased/egonbfigikkhgkhpplihdmldknhokegh), open Gmail and press
**Scan my inbox**. Nobody types an email address into a website; Erased reads your own Gmail inside your own browser.

| What Erased does for you | Computer with Gemini Nano | Computer without Gemini Nano |
|---|---|---|
| Finds the companies that hold your data | Found, then each one proven by Gemini Nano from the email itself | Found from the emails' sender and subject, on the computer |
| Flags companies breached after you joined, and ones silent for 3+ years | Yes | Yes |
| Writes the legal deletion letter; Gmail opens it and you press Send | Yes | Yes |
| Reads each company's reply and names the next step (Reply Coach) | On the computer | Gemini in the cloud, when you switch it on in **You** |
| Watches for marketing after "deleted", and builds the complaint pack | Yes | Yes |

On a phone, the [Android app](https://github.com/Jennycruzy/erased/releases/latest/download/erased-android.apk) and the
[iPhone app](#iphone) read a company's reply you share or paste and give the next step. With nothing to install,
[/judge](https://forget-me-hybrid.web.app/judge) reads ten real replies, or one you paste, in your own browser.

## Built on Firebase, every piece live

| Firebase product | What it does in Erased | See it |
|---|---|---|
| **AI Logic, hybrid inference** | One SDK runs Gemini Nano in Chrome and on Android and Apple's on-device model on iPhone. Your inbox scan is read `ONLY_ON_DEVICE`; cloud Gemini reads public privacy pages (`ONLY_IN_CLOUD`, URL context), and companies' replies fall back to the cloud on a computer or phone without an on-device model if you allow it (`PREFER_ON_DEVICE`). | [/judge](https://forget-me-hybrid.web.app/judge) |
| **App Check, enforced** | Every Gemini call must carry a token and enforcement is on: calls that don't come from Erased are refused. reCAPTCHA Enterprise on the website; the extension and both phones take their token from it. | [/evidence](https://forget-me-hybrid.web.app/evidence) |
| **Remote Config** | One template sets the cloud model order and the rule timings for the extension, the website, Android and iPhone; each checks the values before use. | [`src/ai/remote.ts`](src/ai/remote.ts) |
| **Cloud Firestore** | The deletion directory, and anonymous "who actually deletes" counts with rules that allow one count per user, company and outcome. | [`firestore.rules`](firestore.rules) |
| **Authentication** | Anonymous sign-in for board counts: no account, nothing about you sent. | [`src/ai/board.ts`](src/ai/board.ts) |
| **Hosting** | The site, `/judge`, and `directory.json`, which every app downloads whole and matches on the device. | [forget-me-hybrid.web.app](https://forget-me-hybrid.web.app) |
| **Test Lab** | The Android app's tests, including its App Check and Gemini paths, run on Test Lab devices. | [CI](https://github.com/Jennycruzy/erased/actions) |

## What you see

| | |
|---|---|
| ![The Erased home page: a live inbox scan, 845 companies in one real inbox, breached after sign-up in red](docs/img/home.png) | ![The Try it page on Gemini Nano in Chrome on an Apple M1: 10 of 10 right, 10 of 10 read on the computer, 3.0 s median](docs/img/judge-nano.png) |
| **Home.** One real inbox, counted on the device: 845 companies, 4 breached after sign-up. | **Try it, on Gemini Nano** (Chrome 158, Apple M1, cloud box off): 10/10 right, 10/10 read on the computer, 3.0 s median. |
| ![Reply Coach on a real Substack reply: the sentence that asks for a step is highlighted, and the written YES is ready](docs/img/coach.png) | ![The Erased side panel in Chrome after scanning the demo inbox: 27 companies, and the companies still sending marketing listed first](docs/img/extension.png) |
| **Reply Coach** on Substack's real reply: the sentence that asks for a step, and the answer it writes. | **The extension** after scanning the demo inbox: 27 companies; what needs you first. |
| ![The Erased Android app](docs/img/android.png) | ![The Erased iPhone app](docs/img/iphone.png) |
| **Android** on a real Google Pixel 10 Pro: read by Gemini in the cloud in 2.5 s ([recorded run](https://github.com/Jennycruzy/erased/releases/download/v1.0/erased-real-pixel-10-pro.mp4)). | **iPhone** on a real iPhone 18 Pro: read by Gemini in the cloud through Firebase AI Logic in 6.6 s ([recorded run](https://github.com/Jennycruzy/erased/releases/download/v1.0/erased-real-iphone-18-pro.mp4)). |

## What happened when we used it

On 20 Nov 2026 we sent 30 real deletion requests from a public demo inbox. Erased read every reply on the device:

- **27 of 30 companies replied**, the median one within a minute.
- **19 of them asked for one more step before deleting anything**: sign in and delete it yourself (8), use our
  form (4), prove the request comes from you (3), reply YES (3), click a check-it's-you link (2), say what to
  delete (1). Reply Coach named each step and wrote the answer; we sent them from the demo inbox.
- **5 of the 10 companies whose own privacy page says to email them about your rights answered our email by
  telling us to sign in or use their form instead** (Airtable, Box, Figma, Loom, Slack); both sentences, from the
  page and from the reply, are on the [live run](https://forget-me-hybrid.web.app/run#said).
- **Most privacy pages never say when you will hear back.** Of 343 company privacy pages we read in full,
  286 (83%) give no time to answer, though GDPR and UK GDPR set one month and California 45 days.
  Every promise we did find, and every ID or sign-in-only demand, is quoted on the
  [directory](https://forget-me-hybrid.web.app/directory#promises).
- **Outcomes:** Zapier, Asana, Skillshare, Grammarly and Substack deleted the account, Wix closed it, Medium, Airtable and monday.com no longer recognise it, Canva scheduled the deletion, and 5 companies (Kaggle, Spotify, SurveyMonkey, Typeform, Zoom)
  said they hold no account for the address. [Proof above](#proof-gone-in-their-own-words).
- **7 companies kept sending marketing or sign-up nudges after the request**: Codecademy, Grammarly, monday.com,
  Skillshare, Slack, Todoist and Zapier. Erased caught each one, quoted the email, and wrote the "stop now" letter
  with the law that requires it (GDPR and UK GDPR Art 21(3), NDPA s.36). We sent Zapier's on 26 Nov.
- **Some put a person-only check in front of deletion**: Medium (a "verify you are human" page before sign-in),
  Skillshare (a captcha on its deletion form) and Zapier (a fresh password check inside a short time window, even
  when you are already signed in). All three were cleared on 27 Nov: Zapier's account is deleted, Medium's is gone
  and Skillshare wrote on 28 Nov that it has taken action on the deletion.

Every company, reply and quote is on the [live run](https://forget-me-hybrid.web.app/run).

## Why hybrid

| What | Where it runs | Why |
|---|---|---|
| Reading your emails (is this a real account? what did the company reply? what does it ask you to do? is this marketing?) | **On your device only** (`InferenceMode.ONLY_ON_DEVICE`) | The list of companies you use is private. It never leaves your computer or phone. |
| Companies' replies on a computer or phone with no on-device model | **Cloud, only if you switch it on** (`PREFER_ON_DEVICE`) | Your choice. Each reply says where it was read. The inbox scan never uses this. |
| Reading companies' public privacy pages to find how to ask for deletion | **Cloud** (`InferenceMode.ONLY_IN_CLOUD`, URL context) | The pages are public and long; the device can't fetch the web. Built once, shared with everyone. |
| Deadlines, request states, verdicts, every answer's wording | **Plain code** | The model only picks what was asked and points at the sentence. Rules decide. A model's quote counts only if it appears word for word in the email. |

## Four apps, one Coach

| | Model on the device | Cloud fallback | App Check |
|---|---|---|---|
| Chrome extension (`src/`) | Gemini Nano, `ONLY_ON_DEVICE` for the inbox scan | public pages; companies' replies with `PREFER_ON_DEVICE` if you allow it | reCAPTCHA Enterprise, via the website |
| Website `/judge` (`src/site/`) | Gemini Nano | Gemini, `PREFER_ON_DEVICE` (practice emails are public) | reCAPTCHA Enterprise |
| Android (`android/`) | Gemini Nano through ML Kit, `ONLY_ON_DEVICE` | Gemini, `PREFER_ON_DEVICE`, if you allow it | reCAPTCHA Enterprise, via the website |
| iPhone (`ios/`) | Apple Foundation Models (`SystemLanguageModel`) | Gemini through `geminiLanguageModel` (Firebase 13), if you allow it | reCAPTCHA Enterprise, via the website |

The phrase rules, the on-device prompt, every answer and the sample replies are exported once from
`src/core/coach.ts` (`npm run android:coach`) and shipped to both phones; CI on each platform checks the phone
against all 66 hand labels. The extension and the phones are not installed from a store, so Play Integrity and App
Attest cannot vouch for them: each takes its App Check token from the website's reCAPTCHA Enterprise check
(`/appcheck.html`, opened in a hidden frame or web view). No code is loaded from the web; only the token comes back.

## What's in it

**Extension (side panel, three tabs).**
- **Trail.** A timeline of every company by the year you joined (red: breached after you joined) above the list.
  Pages through the account-type mail in Gmail (welcome, verify, password reset, sign-in alerts,
  receipts) in your own browser and builds your data trail live: every company, when you joined, when they last
  wrote, a running count and a safety score.
- **Breach flags.** Every company is matched against the public [Have I Been Pwned](https://haveibeenpwned.com/)
  catalogue (1,052 breaches, bundled, matched locally); breaches that happened **after you joined** are marked red,
  and companies silent for 3+ years are marked unused.
- **Clean up.** Breached and unused companies are pre-selected. Choose *Delete me* or *Stop marketing* (keeps the
  account). The request is a fixed legal letter under GDPR, UK GDPR, CCPA, Canada's PIPEDA or Nigeria's NDPA with the legal deadline; Gmail opens
  with it addressed to the company's privacy team and you press Send. Companies that use a form get the letter
  copied and the form opened. For a company the directory doesn't know, *Find how to remove* sends only that
  company's name to cloud Gemini, which reads its public privacy page.
- **Watch.** Each request shows its deadline ring and state. *Check for replies* finds your sent copy and the
  company's replies by the request's reference, reads them with the on-device model (or, if you allowed it and this
  computer has none, with Gemini in the cloud), and watches for marketing
  after a confirmed deletion. Verdicts: **ERASED** (confirmed, then 30 quiet days) or **NOT ERASED** (marketing
  more than 3 days after "deleted"). Overdue requests get a follow-up letter; refusals, silence after the
  follow-up and broken promises get a printable **complaint pack**, built on the device with dated quotes.
- **Morning badge.** Once a day the icon shows how many requests need you.

**Public deletion directory.** `scripts/directory` builds it from public privacy pages: finds each company's
policy (a real headless browser for sites that block plain downloads), sends only the rights and contact
sections to cloud Gemini through Firebase AI Logic (`ONLY_IN_CLOUD`), and keeps a route or email only when the
sentence proving it is on the page word for word. Seeded from the Tranco top sites and every company in the
breach catalogue. Published as `directory.json` (the extension downloads it whole and matches on the device, so
not even your list of companies is sent) and to Firestore.

**Site** (`site/`, Firebase Hosting): `/judge` (Reply Coach on ten real replies in your own Chrome), the live
run, the directory, the anonymous "who actually deletes" board and the evidence page.

**Firebase.** AI Logic (hybrid: on-device for mail, cloud for public pages), App Check (reCAPTCHA Enterprise on
the website; the extension and phones take their token from it; no remote code), Firestore (directory; board counts with rules that allow one count per anonymous
user, company and outcome), Remote Config (cloud model order on all three platforms, the rule timings, directory location),
anonymous Auth for board counts.

## Accuracy

`evals/replies.json` holds 66 real replies from 30 companies to deletion requests sent from the public demo inbox,
labelled by hand with the next step each one asks for (staff names removed). `eval.html` in the extension scores
them on the device; `scripts/ci/nano-eval.sh` runs the same check unattended in Chrome on a Linux machine with
Gemini Nano and records the screen.

| Check (Apple M1, Chrome 158, `ONLY_ON_DEVICE`, unless the row says otherwise) | Right next step |
|---|---|
| Held out: 29 replies that arrived after the phrase rules were written (21 Nov 2026) | Nano alone 20/29 · rules alone 17/29 · rules + Nano 21/29 |
| Held out again: 3 replies after the second freeze (26 Nov 22:38 to 27 Nov 14:30 UTC), [results](evals/heldout-2/RESULTS.md) | Nano alone 3/3 (on the device) · cloud alone 2/3 · rules alone 2/3 · rules + Nano 2/3 |
| All 66, Nano alone | 51/66 on 27 Nov, 52/66 on 24 Nov (quote found in the email 64/66) |
| All 66, as shipped (rules updated after reading these, so in-sample) | 66/66 |
| Where it ran | 66/66 on the device, median 3.1 s per email |

| Phones (`PREFER_ON_DEVICE`, all 66 replies) | Right next step |
|---|---|
| Android on real phones (BrowserStack, 27 Nov, the app's own App Check): Samsung Galaxy S25, Google Pixel 10 Pro | rules + Gemini **65/66** (Galaxy S25) and **63/66** (Pixel 10 Pro) · Gemini alone 59/66 and 56/66 · read in the cloud by hybrid inference, 0.76 s median · [Galaxy S25 run](https://github.com/Jennycruzy/erased/releases/download/v1.0/erased-real-galaxy-s25.mp4) · [Pixel 10 Pro run](https://github.com/Jennycruzy/erased/releases/download/v1.0/erased-real-pixel-10-pro.mp4) · [`evals/real-phones-27nov.json`](evals/real-phones-27nov.json) |
| iPhone on a real phone (BrowserStack, 28 Nov, the app's own App Check): iPhone 18 Pro, iOS 27.2 | Substack's real reply read by Gemini in the cloud (`geminiLanguageModel`) in 6.6 s: right next step, reply written · [recorded run](https://github.com/Jennycruzy/erased/releases/download/v1.0/erased-real-iphone-18-pro.mp4) |
| Android, Firebase Test Lab | Gemini alone 58/66 · rules + Gemini 64/66 · 66/66 read in the cloud |

Known phrases decide first because they are exact; Nano decides when no known phrase matches, and only with a
sentence that is really in the email. Results: `evals/results-mac.json`.

## Android

`android/` is a phone app for the replies: share a company's answer to your deletion request from Gmail (or paste
it), and Erased reads it and shows the quickest lawful next step, with a ready reply when one is needed.

- **Same Coach as the extension.** `npm run android:coach` exports the phrase rules, the on-device prompt and every
  answer from `src/core/coach.ts` into `android/app/src/main/assets/coach.json`; CI fails if it is stale, and a
  JVM test checks the phone against all 66 hand labels in `evals/replies.json`.
- **Firebase AI Logic hybrid on Android** (`firebase-ai` + `firebase-ai-ondevice`): `ONLY_ON_DEVICE` with Gemini
  Nano through ML Kit by default; structured output through a KSP-generated schema (`@Generable`). The model answers
  with a sentence number, the app copies that sentence as the quote. On a phone without Gemini Nano you can switch
  on "let Gemini in the cloud read this one email" (`PREFER_ON_DEVICE`); otherwise only the known phrases are used.
  The result shows where it was read.
- **Try a real reply**: one tap loads a real company reply from the eval set.
- **App Check** with a reCAPTCHA Enterprise token from the website (`WebAppCheck.kt`): the APK is not installed
  from the Play Store, so Play Integrity cannot vouch for it.
- Built and tested by `.github/workflows/android.yml`; the APK is in the run's artifacts. An on-device check
  (`NanoOnDeviceTest`) runs in Firebase Test Lab and on real phones (Samsung Galaxy S25 and Google Pixel 10 Pro on
  BrowserStack): it reads every labelled reply and records where each was read. On the real phones: 65/66 and 63/66.

## iPhone

`ios/` is the same reply reader for iPhone (SwiftUI, iOS 26 and later; the cloud reader needs iOS 27).

- **Apple's on-device model with Firebase AI Logic.** Your reply is read by Apple's on-device model
  (`SystemLanguageModel`) only, unless you allow the cloud: then, when this iPhone has no Apple Intelligence, the
  same `LanguageModelSession` runs Gemini through Firebase AI Logic (`geminiLanguageModel`), in Remote Config's
  model order. Structured output with `@Generable`; the answer card shows which model read it. Firebase iOS SDK
  13.2.0.
- Same `coach.json`, same answers, same one-tap real replies; `CoachParityTests` checks all 66 hand labels.
- **App Check** with a reCAPTCHA Enterprise token from the website (`WebAppCheck.swift`), tested on the simulator in
  CI (`AppCheckBridgeTests`).
- Ran on a real iPhone 18 Pro (iOS 27.2, BrowserStack) with the app's own App Check: a real reply read by Gemini in the
  cloud through Firebase AI Logic in 6.6 s ([recorded run](https://github.com/Jennycruzy/erased/releases/download/v1.0/erased-real-iphone-18-pro.mp4)).
  It also runs on real iPhone 17 Pro, iPhone 17 Pro Max and iPhone Air on iOS 26 (BrowserStack, 28 Nov): the same
  reply, the right next step on each.
- Built, tested and screenshotted by `.github/workflows/ios.yml`. Install: `brew install xcodegen && cd ios &&
  xcodegen`, open `Erased.xcodeproj` in Xcode 27, choose your Apple ID as the team and run it on your iPhone.

## Run it

**Chrome extension, one click:** [add it from the Chrome Web Store](https://chromewebstore.google.com/detail/erased/egonbfigikkhgkhpplihdmldknhokegh).

**Chrome extension, without the Store:** download [erased-extension.zip](https://github.com/Jennycruzy/erased/releases/latest/download/erased-extension.zip)
and unzip it. Open `chrome://extensions`, switch on **Developer mode**, choose **Load unpacked** and pick the
`erased-extension` folder. Open Gmail, click the Erased icon, press **Get on-device AI ready** once (the first run
downloads the model, which can take 20 minutes or more), then **Scan my inbox**.

**Android:** download [erased-android.apk](https://github.com/Jennycruzy/erased/releases/latest/download/erased-android.apk) on the
phone, allow installing from your browser, open **Erased** and tap a company under *Try a real reply*, then
**Read it**. Gemini Nano is used on phones that support it (for example Pixel 9 and 10, Galaxy S25); on others, switch on
the cloud option for that email.

**From source.** Requirements: Chrome 139+ on desktop with the on-device model (Windows 10/11, macOS 13+, Linux or Chromebook
Plus; a GPU with more than 4 GB VRAM, or 16 GB RAM and 4 CPU cores; 22 GB free disk).

```bash
npm ci
npm run build        # bundles the extension into dist/
npm test             # rules, deadlines, templates, breach matching, quote checks
npm run verify       # re-checks this README's claims against the repo, offline, in a few seconds
```

Then open `chrome://extensions`, switch on Developer mode, choose **Load unpacked** and pick `dist/`. Open Gmail,
click the Erased icon, press **Get on-device AI ready** once (the first run downloads the model), then
**Scan my inbox**.

## Privacy

- The extension asks for `sidePanel`, `storage` and `alarms`, and runs only on `mail.google.com`.
- Email text is read in your browser and sent only to the on-device model. Every model call is logged with where
  it ran (`inferenceSource`), so you can check that private reads stayed on the device.
- Requests are sent from your own Gmail by you. Erased never sends email on its own.
- No remote code: everything ships in the extension package.

## Project layout

```
src/core           rules: domains, subject rules, laws and deadlines, request states, watcher, templates,
                   complaint pack, morning card, quote checks, trail, storage
src/ai             Firebase setup (App Check), hybrid models, company lookup, board counts
src/gmail          reads the Gmail page in your browser (content script)
src/panel          the side panel and the complaint page
scripts/directory  builds and publishes the public deletion directory
site               the public site (Firebase Hosting)
firestore.rules    who may read and write what
data               breach catalogue and directory build output
test               unit tests
```

## License

Apache-2.0
