# Use Case: Set Up My Profile and Support Level

| Field | Value |
| --- | --- |
| Use case ID | UC-04 |
| Feature | Profile and support level (Learning, Guided, Independent) |
| Owner | Angeline |
| System | ThinkFirst (Flask web app + Telegram bot) |
| Primary persona | Wei Ming, 24 (Independent). Works full-time, manages his own money, skims long messages, and wants quick checks without feeling babysat. |
| Other team personas used here | **Darren, 19** (UC-01, Guided), **Mdm Lim, 45** (UC-03, Learning) |
| CRUD entity | `Profile` (linked one-to-one to `User`) |
| Version / date | v0.8, 14 Dec 2026 (team consistency fixes: guardian account help 10e, helper sign-up, Telegram and admin fields on `User`, check-in setting, delete cascade, Python classes). v0.7, 13 Dec 2026 (UC-04 owns log-in). v0.6, 12 Dec (matches Angeline's Member 4 tab). v0.4, 9 Dec: team version with 3 support levels and rubric review fixes |

> **Changes on 9 Dec 2026 (Week 9 rubric review):** uses the team's 3 support levels (Learning, Guided, Independent) with Wei Ming as the primary persona; adds Gmail SMTP and Admin actors; level-change notices only go to supporters the user allows; new exceptions E7 and E8; two new journey rows; OUTPUT WANTED filled in for the wireframes.

> **Changes on 12 Dec 2026:** this file now follows Angeline's Member 4 tab in the team doc (her routes, actors, 10a to 10c numbering, A6 and A7). One change on top of her tab: there is no separate "big payment" alert any more. A Stop on the "I'm about to pay someone" check now sends a help request (UC-03) instead (A5, journey row 6).

> **Changes on 14 Dec 2026 (team consistency fixes):** new 10e for the guardian's account help (unlock, reset link, delete request), which UC-02 already pointed to. Helpers sign up with a short version of `/register` (no PIN, no level questions), matching UC-02 step 10. `User` now holds `telegram_chat_id`, `telegram_link_code` and `is_admin`, so users, helpers and the admin are all linked in one place, and `pin_hash` is empty for helpers. `Profile` gets `checkin_on` for UC-03 9j. The delete cascade now covers every table. Section 1 wording now matches the support levels table, E6 cites the right rule, and there is a new section 14a for Python classes.

> **Changes on 13 Dec 2026:** UC-04 now owns the shared log-in that every feature uses: the `User` table, section 10d, E9, BR6 and the `/login`, `/login/pin` and `/forgot-password` routes (screens 4J, 4K, 4L, 4Q, 4R). Feature 1 (UC-01) briefly held it on 13 Dec and has handed it back.

---

## 1. Goal

Let the user create, view, update and delete their ThinkFirst profile, accessibility preferences and **Support Level**. Every other feature (UC-01 to UC-03) reads the user's Support Level to adjust how ThinkFirst responds:

- **Learning (Mdm Lim):** no Continue button on a Stop result (asked to contact a helper instead), largest icons, voice read-aloud on by default, and clear helper prompts.
- **Guided (Darren):** 5-second safety pause on risky links, short 3-point explanations, and picture-supported cues.
- **Independent (Wei Ming):** no forced pause (asks "Are you sure?" once) with a short reasons list; a helper is told only when Wei Ming taps "Ask my helper" or gets a Stop on the "I'm about to pay someone" check (A5).
- **Respect independence (BR1 and BR2, section 13):** the **user always decides** their own support level and settings. Supporters do not hold the user's PIN, cannot block level changes, and cannot reset the user's PIN. The one exception is the guardian, who acts as the family admin: they can unlock the account and send a reset link to the user's own verified email (10e), but never see the PIN or any private data. The site admin only updates scam rules and sees anonymous stats.

**Password vs. 6-digit picture PIN:** every user sets a password at sign-up (for new-device log-in and PIN resets) and a 6-digit picture PIN right after sign-up (for quick log-in on trusted devices and for confirming risky actions like deleting the account or changing support level). Helpers and guardians use a password only: they sign up with the short helper version of `/register` (10d step 6) and have no PIN or `Profile`.

- **Storage:** `User` stores `password_hash` and `pin_hash` (empty for helpers), both hashed with werkzeug.
- **Recovery:** Forgot PIN is reset by entering the account password (or with a verified email reset link). Forgot password sends an email reset link.
- **Lockout:** accounts lock for 15 minutes after 5 failed log-in attempts (Figma 4G, 4J, 4L, 4P to 4R).

## 2. Actors

| Actor | Type | Description |
| --- | --- | --- |
| User (PWID) | Primary | Creates and edits their own profile (primary persona: Wei Ming; secondary: Darren, Mdm Lim) |
| Setup helper | Secondary | Family member or MINDS staff who may help during first setup |
| Supporter (basic or trusted) | Secondary | Can suggest a support level change; cannot change it directly |
| Guardian | Secondary | A guardian (UC-02) can help set up the account, and can change the level directly (only for a Learning user) |
| Gmail SMTP | Secondary (external, free) | Sends the email verification link, the 6-digit PIN reset link, and the "you left" notice to supporters when an account is deleted |
| Admin (site team) | Secondary | Sees anonymous counts of users per support level only; otherwise only updates scam rules (UC-02 BR9) |

## 3. Stakeholders and interests

- **User:** wants the app to match their abilities, not treat them like a child.
- **Supporter:** wants enough protection for the user's real needs. A guardian (parent) wants to step in for a Learning-level user without taking away an older user's choice.
- **MINDS:** wants levels that roughly match how they already assess independence.
- **Other team members:** depend on the `support_level` value to adapt their features.

## 4. Support levels

| Setting | Learning | Guided | Independent |
| --- | --- | --- | --- |
| Example persona | Mdm Lim, 45 | Darren, 19; Nurul, 31 | Wei Ming, 24 |
| Explanation style | Picture + voice read-aloud only | Picture + one sentence (optional voice) | Picture + short reasons list |
| Pause on "Stop" result | No Continue button; asked to contact a helper (if none answers, the warning stays and they are pointed to the 1799 helpline) | 5-second forced pause, then user can continue | No forced pause; asks "Are you sure?" once |
| Help button placement | Always on screen, large, with helper photo | On home and warning screens | On warning screens only |
| Help request routing | Auto-sent to priority-1 helper | User picks which helper to notify | User picks which helper to notify |
| "I'm about to pay someone" button | Large button on home screen | On home screen | Inside the menu (optional) |

These pauses work only inside ThinkFirst (the website and the Telegram bot). ThinkFirst cannot stop the user opening the original link in WhatsApp or another app, so they are nudges, not blocks. For a stronger layer, setup can help turn on Chrome's Enhanced Safe Browsing or a free family DNS filter, which do block known bad sites. App install alerts were removed: a website cannot see which apps are installed.

## 5. Scenario (narrative)

Wei Ming installs ThinkFirst after a job scam talk at work. He registers, picks English, and answers three quick picture questions about how he uses his phone. ThinkFirst suggests **Guided**. He thinks that is too strict and switches to **Independent**; ThinkFirst explains in one sentence what changes and lets him decide. Two months later his mother, a supporter, taps "Suggest a different level" after he nearly paid a fake seller. Wei Ming sees her suggestion, reads why, and chooses to stay Independent but turn on the "I'm about to pay someone" check, and lets ThinkFirst walk him through turning on his bank's Money Lock.

## 6. Preconditions

1. **Create (onboarding):** the user has completed basic account registration (a `User` record exists with a verified or pending email, hashed password and hashed 6-digit PIN), and no `Profile` record exists yet for `user_id`.
2. **Read, update and delete:** the user is logged in with an existing `Profile` record.

## 7. Postconditions

**Success:**

1. Validated `Profile` preferences (`nickname`, `language`, `support_level`, `suggested_level`, `text_size`, `voice_on`, `high_contrast`, `pay_check_on`) are saved in SQLite (`User` keeps `password_hash` and `pin_hash`).
2. All linked features (**UC-01 Safety check, UC-02 Consent, UC-03 Help requests**) read the updated `support_level` and accessibility settings on the next page load.
3. Any change to `support_level` is recorded in `LevelChangeLog` with `changed_by` and a timestamp.

**Failure:**

1. No partial or invalid data is saved; the previous `Profile` and `User` values stay unchanged.

## 8. Trigger

- **New user:** taps **Get started** after registering (`GET /setup/language`).
- **Existing user:** taps **Me** in the navigation menu (`GET /me`).

## 9. Main flow (Create: profile and support level onboarding)

1. **Start setup:** the user taps **Get started** on the welcome screen.
2. **Account and security (`POST /register`):** the system asks for a nickname, email address (verified with a 24-hour Gmail SMTP link), optional phone number (used only for the supporter's Call button; not verified, to avoid SMS costs), password, and a **6-digit picture PIN**.
3. **Validate and create user:** the user submits the details. The system validates them, hashes the password and PIN with werkzeug, creates the `User` record, and opens the step-by-step setup.
4. **Choose language (`POST /setup/language`):** the system shows flag-free text buttons with voice preview for **English (`en`), 中文 (`zh`), Bahasa Melayu (`ms`) and தமிழ் (`ta`)**. The user picks one.
5. **Answer the support level questions (`POST /setup/questions`):** the user answers 3 simple picture questions about phone habits:
   1. "Do you pay for things on your phone by yourself?" (`yes` = 2 / `sometimes` = 1 / `no` = 0)
   2. "Do you read long messages?" (`yes` = 2 / `a little` = 1 / `no` = 0)
   3. "Do you want someone to help check things for you?" (`rarely` = 2 / `sometimes` = 1 / `often` = 0)
6. **System suggests a level (`POST /setup/level`):** the system adds up the score (`0–2` = **Learning**, `3–4` = **Guided**, `5–6` = **Independent**; MINDS can change the thresholds) and shows what the suggested level means using the picture cards from Section 4.
7. **User decides the level:** the user accepts the suggested level or picks a different one.
8. **Accessibility preferences (`POST /setup/access`):** the system asks for text size (`normal` / `large` / `xlarge`), voice read-aloud (`on` / `off`) and high contrast (`on` / `off`).
9. **Save profile and log:** the system validates and saves the `Profile` record and writes the first `LevelChangeLog` entry.
10. **Optional next steps (skippable):** the system offers **Link my Telegram** (one-time code flow from UC-02), a picture guide to turning on the bank's **Money Lock** and transfer limits, and **Add a helper** (UC-02). The user can do or skip each one.

## 10. Other CRUD flows

### 10a. Read: My profile (`GET /me`)

1. Wei Ming opens **Me** from the navigation menu.
2. The system shows:
   - his display name, language and accessibility settings;
   - his **Support Level** (Independent) with a plain-English summary of what happens when he checks a message or link;
   - whether the **Telegram bot** and **Gmail check** are linked.

### 10b. Update: preferences, support level or PIN (`POST /me/edit`, `POST /me/level`, `POST /reset-pin`)

**1. Edit preferences (`POST /me/edit`)**

- Wei Ming taps **Edit profile** to change his display name, language (English, Mandarin, Malay or Tamil) or accessibility toggles (large text, voice read-aloud).
- The system validates the inputs, saves the `Profile` and shows a clear confirmation banner.

**2. Change support level (`POST /me/level`)**

- Wei Ming taps **Change my level**. He can switch freely between Learning, Guided and Independent at any time without supporter permission (BR1 and BR2). A **guardian** can also change it directly, but only for a **Learning** user.
- The system shows the **three levels side by side**, with the current level highlighted.
- Wei Ming picks a new level.
- The system shows **"Here's what will change:"** with 2 to 3 differences in plain words (for example "Shorter pause on risky links" or "Helpers are only told when you tap Ask my helper").
- Wei Ming taps **Confirm**.
- The system saves the new level, logs the change, and tells **only** supporters whose UC-02 consent "Tell them when I change my level" (`alert_level_change`) is on (it is **off by default**). The alert reads: "Wei Ming changed his level to Independent."

**3. Change or reset the 6-digit PIN (`POST /reset-pin`)**

- Wei Ming taps **Change / Reset PIN** (supporters cannot reset a user's PIN, per UC-02 rules).
- If he knows his current PIN or password, he confirms it in the app. If he forgot, **Gmail SMTP** sends a **PIN reset link** to his verified email.
- He enters a new 6-digit PIN twice. The system checks both are 6 digits and match, hashes the new PIN and updates his `User` record.

### 10c. Delete: account and profile with full cascade (`POST /me/delete`)

1. Wei Ming taps **Delete my account & profile** at the bottom of his profile settings.
2. The system explains in plain words: "All your checks, helpers and help requests will be deleted. Your helpers will be told you left."
3. The system shows a confirmation screen listing everything that will be removed for good: his **Profile** and level history, **Safety checks and Gmail connection (UC-01)**, **helpers, consent and guardian history (UC-02)** and **Help requests, their updates, steps and check-ins (UC-03)**. Shared tables that hold no user data (`ScamRule`, `UrlCache`) are kept.
4. Wei Ming enters his **6-digit PIN** to confirm it is his choice.
5. **If the user is also a helper or guardian:** any supporter links they hold for other users are deleted, and those users are told ("Ms Tan is no longer your helper") or asked to pick a new guardian (Figma 4N, 4O).
6. **Guardian-assisted deletion (Figma 4M):** a guardian can request deletion from *Help with account*. For a **Learning** user, the user must be there and tap the final *Yes*. For a **Guided** or **Independent** user, the user must confirm with their own 6-digit PIN. All guardian actions show in *What Mum changed* (UC-02 BR13).

### 10d. Log in (shared by every feature)

UC-04 owns the `User` table and the log-in. Every other feature uses this log-in.

1. The user opens `/login` and types their email and password (Figma 4J). On a device they have used before, they can tap **Use my PIN** instead and enter their 6-digit picture PIN at `/login/pin` (4Q).
2. The system checks the password or PIN against the werkzeug hash, resets `failed_attempts` to 0 and starts the session (E6, E9).
3. The system opens the home screen. A user who is already in the Telegram bot does not log in again there, because their chat is linked.
4. If the user taps **Forgot password**, they enter their email at `/forgot-password` (4L); Gmail SMTP sends a reset link that works once and expires after 30 minutes. **Forgot PIN** uses `/reset-pin` (4R).
5. Supporters and guardians log in the same way with their password only (UC-02).
6. **Helper sign-up:** when a helper taps **Accept** on an invite (UC-02 step 10) and has no account, `/register?invite=<token>` opens a short version of sign-up: nickname, the invite email (filled in and locked) and a password. There is no PIN, no level questions and no `Profile`, because helpers don't get safety checks. If they later want ThinkFirst for themselves, they finish setup from **Me**.
7. **Admin:** the site admin logs in the same way. `is_admin` on `User` opens the admin pages (UC-01 11e) and the anonymous stats. Admin accounts are made by the team in the database, never through sign-up.

### 10e. Guardian: help with account (unlock, reset link, delete request)

1. The guardian logs in, opens **People I help**, picks the user and taps **Help with account** (UC-02 9h, Figma 4M).
2. **Unlock:** if the user is locked out after 5 wrong tries (E6), the guardian taps **Unlock now**. The lock is removed straight away at every level, because a locked-out user can't approve anything, and the lock would end after 15 minutes anyway.
3. **Send reset link:** the guardian taps **Send a reset link**. Gmail SMTP sends a password or PIN reset link to the **user's own** verified email, never to the guardian. The guardian never sees or sets the password or PIN (BR1).
4. **Delete request:** the guardian taps **Delete this account**. This follows 10c step 6: a Learning user must be there and tap the final **Yes**; a Guided or Independent user must confirm with their own PIN.
5. Every action is written to `GuardianActionLog` and shown to the user under **What Mum changed** (UC-02 BR13).

## 11. Alternate flows

| ID | At step | Condition | Flow |
| --- | --- | --- | --- |
| A1 | 5 | User skips the questions | Default to **Guided**, show "You can change this any time in Me" |
| A2 | 7 | User picks a less protective level than suggested | Allow it; show one sentence on what changes, no warning tone |
| A3 | 10b | A supporter suggests a level change | User sees a card "Mum suggests Guided because: [reason]". User can **Accept**, **Not now** or **Talk to Mum** (opens a call). Only the user's choice changes the level |
| A4 | 2 | Setup helper is present | **Helper is with me** mode shows longer explanations and a "Hand the phone back" screen before the PIN step |
| A5 | 10b | User picks Independent but wants one extra safeguard | The system offers optional extra safeguards, such as the "I'm about to pay someone" button. ThinkFirst cannot see bank or PayNow apps, so this check is self-reported: the user taps it and answers three picture questions (Do you know them in person? Did they contact you first? Are they rushing you?). Any risky answer shows Stop and sends a help request to a helper (UC-03) if the user turned on "Tell them when I tap Ask my helper" in UC-02. There is no separate payment alert. Setup also points to the bank's own Money Lock and new-payee cooling period |
| A6 | 4–8 | User closes the browser or loses connection halfway through first setup | ThinkFirst saves the steps already done. When the user logs back in, it carries on from the step they left instead of starting over, and uses the safe default (**Guided**) until setup finishes |
| A7 | 10 | User doesn't have Telegram ready or wants to skip linking during setup | User taps **Skip for now**. The system saves the profile without a Telegram link and shows a simple card on the **Me** page so they can connect Telegram later |

## 12. Exception flows

| ID | At step | Exception | Handling |
| --- | --- | --- | --- |
| E1 | 3 | Email already registered | Show "This email already has an account. Log in instead?" |
| E2 | 3 | PIN too simple (e.g. 123456, 000000) | Show "Pick a harder PIN" with picture examples |
| E3 | 10c | Wrong PIN on delete | Allow 3 attempts, then lock delete for 15 minutes |
| E4 | 10b | A basic or trusted supporter, or a guardian of a Guided or Independent user, tries to change the level directly | Return 403; only suggestions are allowed |
| E5 | 9 | Save fails | Keep the entered values on screen, show "Something went wrong. Try again." |
| E6 | Any | 5 wrong password or PIN log-ins in a row | Lock log-in for 15 minutes, show when it opens again and offer "Reset my PIN": a reset link goes to the verified email, or the PIN is reset with the account password. Supporters cannot reset it (BR1; a guardian can only send the reset link to the user's own email, 10e) |
| E7 | 2 | Email verification link expired (after 24 hours) or never clicked | The account works for setup, but helpers can't be invited until it is verified. Home shows "Check your email" with **Send again** |
| E8 | 4 | Voice preview can't play (no sound or the browser blocks audio) | Show the language names as text with the speaker icon greyed out; setup continues |
| E9 | 10d-2 | Wrong email, password or PIN | Show "That didn't match. Try again or tap Forgot password." Never say which part was wrong (4K) |

## 13. Business rules

- **BR1:** The user can always change their own support level. Basic and trusted supporters can only suggest. A guardian can change it directly only while the user is at Learning; the user is shown a picture card about the change and can see it in their history.
- **BR2:** The suggested level is a recommendation; the user always has the final choice (respect for independence, brief criterion 4).
- **BR3:** `support_level` must be one of `learning`, `guided`, `independent`; other features must handle all three.
- **BR4:** Account deletion is permanent and cascades to all owned records.
- **BR5:** No diagnosis or disability details are collected; the profile stores preferences only. The support level may still count as sensitive personal data under the PDPA, so it is stored only as a preference, shared with supporters only through the user's consent settings, and deleted with the account.
- **BR6:** Passwords and PINs are stored only as werkzeug hashes. Log-in locks for 15 minutes after 5 wrong tries, and reset links work once and expire after 30 minutes.

## 14. Data

**Profile**

| Field | Type | Notes |
| --- | --- | --- |
| id | int, PK | |
| user_id | int, FK → User, unique | One-to-one |
| nickname | varchar(30) | |
| language | enum | en, zh, ms, ta |
| support_level | enum | learning, guided, independent |
| suggested_level | enum, nullable | From setup questions |
| text_size | enum | normal, large, xlarge |
| voice_on | bool | |
| high_contrast | bool | |
| pay_check_on | bool | Shows the "I'm about to pay someone" button |
| checkin_on | bool | Default true. Turns the next-day check-in on or off (UC-03 9j) |
| created_at / updated_at | datetime | |

**User** (owned by UC-04, shared by all features for log-in): id, email, phone, password_hash, pin_hash (empty for helpers), email_verified, failed_attempts, locked_until, telegram_chat_id (nullable, set when the user or helper presses Start in the bot), telegram_link_code and telegram_link_expires_at (one-time code, 24 hours, UC-02 E10), is_admin (bool, default false).

**LevelChangeLog:** id, user_id, old_level, new_level, changed_by (user or guardian), suggested_by_supporter_id (nullable), changed_at.

## 14a. Python classes

| Class | Kind | What it does |
| --- | --- | --- |
| `User` | Model class (SQLite table) | One account for users, helpers and the admin. Methods: `set_password(pw)`, `check_password(pw)`, `set_pin(pin)`, `check_pin(pin)`, `record_failed_login()` (locks for 15 minutes after 5, E6) and `unlock()` (10e) |
| `Profile` | Model class | Preferences and support level (section 14). Method `change_level(new_level, changed_by, suggested_by=None)` saves the level and writes a `LevelChangeLog` row; it refuses a guardian change unless the user is at Learning (BR1, E4) |
| `LevelQuiz` | Plain class | Scores the 3 setup questions (step 5) and returns the suggested level from the thresholds in step 6, so MINDS can change them in one place |
| `PinRules` | Plain class | Checks a new PIN is 6 digits and not too simple (E2) |
| `LevelChangeLog` | Model class | One row per level change (section 14) |

## 15. Flask routes

| Method | Route | Purpose |
| --- | --- | --- |
| GET/POST | /register | Create account |
| GET/POST | /login | Log in with email and password (shared, 10d) |
| GET/POST | /login/pin | Log in with the picture PIN on a known device |
| GET/POST | /forgot-password | Ask for a password reset link (Gmail SMTP) |
| GET/POST | /setup/language, /setup/questions, /setup/level, /setup/access | Setup steps |
| GET | /me | View profile |
| GET/POST | /me/edit | Edit details and preferences |
| GET/POST | /me/level | Change support level |
| POST | /me/delete | Delete account |
| GET/POST | /me/pay-check | "I'm about to pay someone" check |
| GET/POST | /reset-pin | Send and use an email PIN reset link |
| POST | /supporter/suggest-level/<user_id> | Supporter suggests a level |
| GET | /guardian/<user_id>/account | Guardian's Help with account page (10e) |
| POST | /guardian/<user_id>/unlock | Guardian unlocks the account (10e) |
| POST | /guardian/<user_id>/reset-link | Guardian sends a reset link to the user's own email (10e) |
| POST | /guardian/<user_id>/delete-request | Guardian asks to delete the account (10c step 6, 10e) |

## 16. User journey (Wei Ming, Independent)

| Stage | Wei Ming does | He thinks / feels | ThinkFirst does | Opportunity |
| --- | --- | --- | --- | --- |
| 1. Sign up | Registers after a work talk | "Hope this isn't a baby app" | Short sign-up, picture PIN | Respectful tone from screen one |
| 2. Questions | Answers three picture questions | Fine, quick | Suggests Guided | Questions about habits, not disability |
| 3. Choose | Switches to Independent | "I decide" | Explains changes in one line, no warning | Respecting his choice keeps him using it |
| 4. Nudge | Sees Mum's suggestion after a near-miss | Annoyed, then thoughtful | Shows reason, offers options | Suggestion, not override, avoids conflict |
| 5. Adjust | Stays Independent, turns on the "I'm about to pay someone" check and his bank's Money Lock | In control and safer | Saves toggle, logs change | Fine-grained toggles bridge levels |
| 6. Pay check (A5) | Before paying a "seller", taps "I'm about to pay someone" and answers 3 picture questions | Slightly impatient | Shows Stop because the seller contacted him first and is rushing him, and sends Mum a help request | Protective friction at the payment moment, without seeing his bank app |
| Alt: Skips questions (A1) | Taps Skip at the picture questions | Wants to finish fast | Sets Guided, says "You can change this any time in Me" | No forced quiz; a safe default |

## 17. Structured AI prompt version

```
ROLE: You are helping build a Flask web app called ThinkFirst for persons with intellectual disabilities (PWIDs) in Singapore.

FEATURE: UC-04 Profile and support level (CRUD on Profile, plus LevelChangeLog).

USER: Wei Ming, 24, support level "Independent". Works full-time, reads well, dislikes feeling babysat.

GOAL: Register, pick language and accessibility settings, get a suggested support level from 3 picture questions, choose any level, change it later, delete the account.

SUPPORT LEVELS: learning (picture+voice, must ask helper on Stop), guided (picture+1 sentence, 5-second pause), independent (short reasons list, "Are you sure?" once).

CONSTRAINTS:
- The user can change their level any time. Basic and trusted supporters only suggest with a reason. A guardian can change it directly only for a Learning user (route in UC-02: /guardian/<user_id>/level).
- Never collect diagnosis or disability details.
- ThinkFirst cannot see bank apps, app installs or the user's other chats. Stop screens are nudges inside ThinkFirst only.
- Email is required and verified by link; phone is optional and unverified. PIN reset goes by account password or verified email link, never by a supporter.
- Account delete needs PIN, revokes the Gmail token and cascades to Profile, LevelChangeLog, SafetyCheck, GmailConnection, Supporter, ConsentSetting, ConsentAudit, GuardianActionLog, HelpRequest, Notification, HelpStep, CheckIn and HelpUpdate. ScamRule and UrlCache hold no user data and are kept.
- Helpers sign up with a short version of /register (nickname, locked invite email, password; no PIN, no Profile).
- A guardian can unlock the account and send a reset link to the user's own email at any level; delete needs the user's yes or PIN. Every guardian action goes to GuardianActionLog.
- A Stop on the pay check creates a help request (UC-03); there is no separate payment alert.
- Languages: en, zh, ms, ta.
- Level-change notices go only to supporters with UC-02 consent alert_level_change on (default off).
- Email verification link expires after 24 hours; helpers can't be invited until the email is verified.

DATA MODEL: User(id, email, phone, password_hash, pin_hash, email_verified, failed_attempts, locked_until, telegram_chat_id, telegram_link_code, telegram_link_expires_at, is_admin); Profile(id, user_id, nickname, language, support_level, suggested_level, text_size, voice_on, high_contrast, pay_check_on, checkin_on, created_at, updated_at); LevelChangeLog(id, user_id, old_level, new_level, changed_by, suggested_by_supporter_id, changed_at).

ROUTES: GET|POST /register, GET|POST /login, GET|POST /login/pin, GET|POST /forgot-password, /setup/*, GET /me, GET|POST /me/edit, GET|POST /me/level, POST /me/delete, GET|POST /me/pay-check, GET|POST /reset-pin, POST /supporter/suggest-level/<user_id>, GET /guardian/<user_id>/account, POST /guardian/<user_id>/unlock, POST /guardian/<user_id>/reset-link, POST /guardian/<user_id>/delete-request.

FLOWS: Follow main flow 1-10, sections 10a-10e, alternate flows A1-A7 and exception flows E1-E9 from this document.

OUTPUT WANTED: Low-fidelity mobile wireframes (390 x 844), one screen per step, labelled 4A, 4B, and so on: (1) Get started; (2) sign-up with the picture PIN keypad; (3) language choice with voice preview; (4) the three picture questions; (5) suggested level with the three levels shown as pictures; (6) accessibility settings (text size, voice, high contrast); (7) Link my Telegram and the Money Lock guide (skippable); (8) Me profile page; (9) Change my level with "Here's what will change"; (10) a supporter's suggestion card with Accept / Not now / Talk to Mum; (11) the "I'm about to pay someone" check with 3 picture questions and its Stop result; (12) Delete my account with PIN; (13) error screens for E1, E2, E3, E6 and E7. Use a respectful adult tone (no cartoons for Independent), pictures beside every choice, and large tap targets. After the screens, list which step or flow ID each screen covers.
```

## 18. Open questions for MINDS (15 Jan)

- How does MINDS describe independence levels, and do our three levels map onto them?
- Are the three setup questions appropriate, or would MINDS suggest different ones?
- Can every Learning user give an email address, or should PIN resets go to the setup helper's email?

## 19. Figma screen map (Feature 4)

| Screen | Shows | Covers |
| --- | --- | --- |
| 4G | Sign up: nickname, phone, email, password | Main flow 1 to 3 |
| 4H | Sign up: fix mistakes (answers kept) | Main flow 3 (validation) |
| 4AB | Sign up: email already used | E1 |
| 4I | Check your email, Send it again | Main flow 2, E7 |
| 4P | Set your 6-digit PIN | Main flow 2 and 3 |
| 4AC | Set your PIN: too simple | E2 |
| 4A | Setup: choose language with Listen, Helper is with me switch | Main flow 4, A4, E8 |
| 4V | Setup: 3 questions and suggested level | Main flow 5 to 7, A1, A2 |
| 4W | Setup: hand the phone back | A4 |
| 4Z | Setup: text size, voice and contrast | Main flow 8 |
| 4X | Setup: carry on where you left off | A6 |
| 4AA | Setup done: optional next steps (Telegram, Money Lock, Add a helper) | Main flow 9 and 10, A7 |
| 4F | Saved toast | Main flow 9, 10b-1 |
| 4B | Me (my profile): level, settings, Telegram and Gmail status | 10a |
| 4C | Edit profile | 10b-1 |
| 4T | Change my level: three levels side by side, what will change | 10b-2, A2 |
| 4U | A helper suggests a level: Accept, Not now, Talk to Mum, or add one safeguard | A3, A5 |
| 4S | Pay check: I'm about to pay someone (3 questions, Stop sends a help request) | A5 |
| 4Y | Me: link Telegram later | A7 |
| 4E | Delete account and profile pop-up with PIN | 10c steps 1 to 4 |
| 4AD | Delete locked after 3 wrong PINs | E3 |
| 4N | Delete account for someone who is also a helper | 10c step 5 |
| 4O | Telegram: the user is told a helper left | 10c step 5 |
| 4J | Log in | 10d steps 1 to 3 |
| 4K | Log in: wrong password | E9, E6 |
| 4L | Forgot password | 10d step 4 |
| 4Q | Log in with PIN | 10d step 1 |
| 4R | Forgot PIN, use password | 10d step 4, 10b-3, E6 |
| 4D | Helper's Me page (password only, no level) | 10d steps 5 and 6 |
| 4M | Guardian: help with account (unlock, reset link, delete request) | 10e, 10c step 6 |
| 2G (Feature 2) | Short helper sign-up from an invite | 10d step 6 |
