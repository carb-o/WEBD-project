# Use Case: Check a Link or Message Before Acting

| Field | Value |
| --- | --- |
| Use case ID | UC-01 |
| Feature | Link and message safety check |
| Owner | Jovan |
| System | ThinkFirst (Flask web app + ThinkFirst Telegram bot) |
| Primary persona | Darren, 19, support level **Guided** |
| CRUD entity | `SafetyCheck` |
| External services (all free) | Telegram Bot API, Gmail API, Tesseract OCR, Google Safe Browsing API, VirusTotal API (free tier), APScheduler |
| Version / date | v0.8, 14 Dec 2026 (Goal lists all three results, A7 table says an API flag always gives Stop, Telegram link stored on `User` in UC-04). v0.7, 13 Dec 2026 (A7 scoring table and E11 after Manas's peer review, save on verdict, ScamRule table, pinning, setup helper actor, extra journey row). v0.6, 13 Dec 2026 (Ask my helper goes to 3O and 1O, Figma screen map; log-in is owned by UC-04). v0.5, 10 Dec (teacher feedback: users who start in the Telegram bot stay in the chat). v0.4, 9 Dec: rubric review fixes |

> **Changes on 10 Dec 2026 (teacher feedback):** if the user is already in the Telegram bot, it is easier for them to stay in that chat than to move to the website. The bot now gives the full answer in the chat, adds **Mark as safe** on Be careful results, and lets the user view, rename and delete checks there too (8, 11a to 11c, BR11, new Figma screens 1N to 1T). The website stays for setup, connecting Gmail, the full history and admin rules.

> **Changes on 13 Dec 2026:** Log-in is owned by UC-04 (Feature 4): the `User` table, the `/login`, `/login/pin` and `/forgot-password` routes and screens 4J, 4K, 4L, 4Q and 4R. UC-01 only uses it. **Ask my helper** now opens Feature 3's screen 3O on the website (a help request with the check attached and Strange message picked) and 1O in the bot (AF3). The results use the agreed wording: Safe is shown as "No known problems found", with Be careful and Stop. There is no "big payment" alert any more (UC-02, UC-04): a pay check Stop sends a help request, so nothing in UC-01 changes for it. New section 20 lists every Figma screen and the step it covers. New section 16a plans the Python classes, and section 19 no longer says WhatsApp has no free bot option.

> **Changes in v0.7 (13 Dec 2026):** each check is saved as soon as it has a result and the decision is added when the user taps (A8, A10). New `ScamRule` table, pinning (11b-4, BR4, daily clean-up job), setup helper actor and an extra journey row. After Manas's peer review: a scoring table for A7 (Stop rules count 2, Be careful rules count 1) and E11 for users with no helper. Alternate flows are now numbered AF1 to AF7 so they are not mixed up with main flow steps A1 to A11.

---

## 1. Goal

Let a user check a suspicious link or message **without typing**, and get a simple ✅, ⚠️ or 🛑 answer with one short reason before they tap or reply. Users who struggle with text boxes can forward the message to the ThinkFirst Telegram bot, let ThinkFirst scan new emails for them, upload a screenshot, or press one big **Check** button that reads what they copied. Every check is saved in a history they can label, update or delete. ThinkFirst also keeps watching: a background job re-checks saved links, because many scam sites are added to blocklists only hours or days after they appear. If the user starts in the Telegram bot, everything happens in that same chat: the answer, the reasons, asking a helper and managing past checks. They are never sent to the website to finish.

## 2. Actors

| Actor | Type | Description |
| --- | --- | --- |
| User (PWID) | Primary | Person with an intellectual disability who received a suspicious link or message |
| Setup helper or guardian | Secondary | Helps the user during setup: links Telegram and connects Gmail (flow B, step 1) |
| Trusted supporter or guardian | Secondary | May be asked for help from the result (see UC-02, UC-03) |
| Telegram Bot API | Secondary (external, free) | The user forwards a message to the ThinkFirst bot; the bot replies with ✅ or 🛑 and a reason |
| Gmail API | Secondary (external, free) | With the user's consent, read-only access to new emails so ThinkFirst can scan links in them |
| Tesseract OCR | Secondary (open source, free) | Reads the text out of a screenshot the user uploads (via `pytesseract`) |
| Google Safe Browsing API | Secondary (external, free) | Lookup API v4: checks each URL against Google's lists of phishing and malware sites |
| VirusTotal API | Secondary (external, free tier) | Second opinion from about 70 security scanners. Free tier: 4 requests a minute, 500 a day, non-commercial use |
| APScheduler jobs | Secondary (system) | Poll Gmail for new emails, re-check recently saved links and delete old unpinned checks in the background |
| Admin (site team) | Secondary | Maintains the scam keyword list and explanation pictures; sees anonymous stats only |

## 3. Stakeholders and interests

- **User:** wants a quick, non-judgemental answer without typing, reading long text or feeling stupid.
- **Supporter:** wants the user to stop before money or personal details are lost.
- **MINDS:** wants explanations that match how staff already teach scam awareness.
- **Lecturer feedback:** PWIDs are unlikely to copy text into a text box and press Check, so the main ways in must need no typing.
- **Teacher feedback:** wants active monitoring through real APIs, so the app keeps protecting users after the first check.

## 4. Scenario (narrative)

Darren gets a WhatsApp message: "Congrats! Claim 10,000 free Robux here: robux-gift.xyz/login". He was shown in setup to hold the message and tap **Share → Telegram → ThinkFirst**. A few seconds later the bot replies: "🛑 Stop. This is a trick. Real game companies never ask for your login on a strange website." with buttons **Tell me why**, **OK, I won't tap it** and **Ask my helper**. He taps **Tell me why** and sees three short reasons with pictures: "They want your Singpass", "The website name is strange", "Free gifts from strangers are tricks". He taps **OK, I won't tap it**. The check is saved in his ThinkFirst history as "Robux trick", which he can rename or delete later, right there in the bot chat.

The next week, an email arrives saying his "DBS account is locked". Darren turned on email scanning during setup, so ThinkFirst has already checked it. He gets a Telegram message from the bot: "🛑 An email from 'DBS Bank' has a trick link. Don't tap it."

## 5. Preconditions

1. The user has an account (created in UC-04) and is logged in on the website (log-in is in UC-04), or has linked their Telegram to their account by pressing **Start** in the bot during setup (the one-time code flow in UC-04 step 10; the chat is stored as `telegram_chat_id` on `User`).
2. The user's support level is set (Learning, Guided or Independent).
3. The scam rules and explanation picture set are loaded.
4. For email scanning: the user (with a guardian or setup helper if needed) has connected Gmail and agreed to read-only scanning.

## 6. Postconditions

**Success:**
1. A `SafetyCheck` record is saved as soon as there is a result (except safe Gmail results, which are not stored, B7 and BR6), with the `source`, content, risk level, reason codes, API results and timestamp. The user decision is added when the user taps a button.
2. The user has seen an ✅ or 🛑 result matching their support level, in the place they started (Telegram or website).
3. If the user tapped **Ask my helper**, a help request is created (hand-off to UC-03).

**Failure:**
1. No partial record is saved.
2. The user sees a friendly error and the option to ask their helper.

## 7. Trigger

Any one of these:
- The user forwards or shares a message to the ThinkFirst Telegram bot (**main path**).
- A new email arrives in a connected Gmail inbox (**main path, automatic**).
- The user uploads a screenshot on the website.
- The user copies a message and taps the big **Check** button on the home screen.
- The user types or pastes into the text box (fallback only).

## 8. Main flow A: forward to the Telegram bot (Create and Read)

1. User receives a suspicious message in Telegram, or sees one in another app and uses **Share → Telegram → ThinkFirst**.
2. User forwards it to the ThinkFirst bot.
3. Telegram sends the message to the ThinkFirst webhook `/telegram/webhook`.
4. System matches the Telegram chat to the user's account. Unknown chats get a "Please link your account first" reply.
5. System extracts any URLs and runs the local rules (suspicious domain endings, misspelled brands, shortened links, requests for Singpass, OTP, bank or IC details, "pay first" or urgency words).
6. System sends each URL (never the message text) to Google Safe Browsing and VirusTotal, using a 24-hour cache so the same URL is not looked up twice.
7. System combines the results into a risk level using the scoring table below: **Stop** if either API flags the URL or the score is 2 or more, **Be careful** if the score is 1, otherwise **Safe** (shown as "No known problems found").
8. System saves the `SafetyCheck` (`source` telegram, `decision` empty), then the bot replies in the chat, using the user's support level:
   - ✅ "No known problems found. If someone asks for money or passwords, check again."
   - ⚠️ "Be careful. [one reason]"
   - 🛑 "Stop. This is a trick. [one reason]"
   - Learning users also get a short voice note and a picture. Guided users get a **Tell me why** button that shows up to three short reasons with pictures. Independent users see the short list of reasons straight away.
   - Buttons: **OK, I won't tap it** and **Ask my helper**. Guided and Independent users also get **I understand, continue**: on a Stop result for Guided users, the bot adds this button only after 5 seconds (by editing its message), and pressing it asks "Are you sure?" once. Learning users never get a continue button on Stop (UC-04 section 4). On a Be careful result, the bot also shows Mark as safe (see 11b).
9. User taps a button.
10. System records the decision on the saved check. If the user never taps a button, the check stays saved with no decision, so it still appears in **My checks** and is re-checked (11d).
11. Bot replies "Good choice!" if the user chose **OK, I won't tap it** or **Ask my helper**.

**How A7 scores a message.** Each rule that matches adds its weight: a Stop rule counts 2 and a Be careful rule counts 1. The admin can add, change or remove rules and set each rule to Stop or Be careful (11e), which sets its weight.

| Rule (steps A5 and A6) | Example | Weight | On its own gives |
| --- | --- | --- | --- |
| Safe Browsing or VirusTotal flags the link (step A6) | A known phishing page | Overrides the score (always Stop) | Stop |
| Asks for Singpass, OTP, bank or IC details | "Send me your OTP to claim the prize" | High (2) | Stop |
| Misspelled brand in the link | `dbs-paylah-secure.xyz` | High (2) | Stop |
| Shortened link only | `bit.ly/3xYz` | Low (1) | Be careful |
| Strange domain ending | `.xyz`, `.top` | Low (1) | Be careful |
| Urgency or "pay first" words | "Act now", "pay the deposit first" | Low (1) | Be careful |

Total score: 0 = No known problems found, 1 = Be careful, 2 or more = Stop. So two lower-risk rules together (for example a shortened link plus "act now") give Stop. If an API flags the link, the result is Stop whatever the score.

## 9. Main flow B: automatic Gmail scan (Create)

1. During setup, the user taps **Check my emails for me**. The setup helper or guardian can help.
2. Google's consent screen asks for read-only Gmail access (`gmail.readonly`). The user agrees.
3. System stores the OAuth refresh token (encrypted) in `GmailConnection`.
4. Every 5 minutes, an APScheduler job asks the Gmail API for messages received since the last check.
5. For each new email, system extracts the sender, subject and links, and runs steps A5 to A7.
6. If the result is **Stop** or **Be careful**, system sends the user a Telegram message (or shows a card on the website home screen): "🛑 An email from '[sender name]' has a trick link. Don't tap it."
7. System saves a `SafetyCheck` (`source` gmail). Safe emails are not saved, to keep history short and private.
8. The user can tap **Stop checking my emails** at any time; system revokes the token and deletes it.

## 10. Other ways in (extras and fallback)

### 10a. Screenshot upload
1. User takes a screenshot of the message and taps **Check a picture** on the website.
2. System reads the text with Tesseract OCR, shows "I read: [first line]…", and continues at A5.
3. The screenshot is deleted straight after OCR; only the extracted text is kept. `source` is screenshot.

### 10b. Big Check button (clipboard)
1. User copies a link or message anywhere, opens ThinkFirst, and taps the large **Check** button.
2. Browser asks once for clipboard permission; system reads the copied text and continues at A5. `source` is manual.

### 10c. Text box (fallback only)
1. Shown under **Other ways to check** for users who prefer typing or whose browser blocks clipboard access.
2. Same checks as A5 to A7; input max 2,000 characters. `source` is manual.

## 11. Other CRUD flows

### 11a. Read: view check history
1. User taps **My checks** on the website, or sends `/history` to the bot.
2. System lists checks, newest first, showing label, date, source icon (Telegram, email, picture, typed), risk icon and decision.
3. User taps one check to see the full explanation again. In the bot, /history lists the last 5 checks with an Open button for each, and the check opens in the same chat (Figma 1Q, 1R).

### 11b. Update: rename or mark a check
1. From a check's detail page, user taps **Edit**.
2. User changes the label (max 40 characters) or marks it "This was a scam" or "This was OK".
3. System validates and saves; the updated time is recorded. In the bot, the user taps Open, then Rename (the bot asks "What should I call this check?" and the user types the new name). Mark as safe asks once, "Are you sure it is safe? Only say yes if you know the person who sent it.", then sets user_verdict to ok. The bot confirms in the chat (Figma 1P, 1R).
4. On a check's detail page on the website, the user can tap **Keep (pin)** or **Unpin** (Figma 1D). Pinned checks are not auto-deleted (BR4).

### 11c. Delete: remove a check
1. User taps **Delete** on a check.
2. System asks "Delete this check? You cannot undo this." with picture buttons.
3. User confirms; system deletes the record. In the bot, Delete shows Yes, delete and No, keep it buttons, and the bot replies "Deleted." in the chat (Figma 1S).

### 11d. Background monitoring: re-check saved links (APScheduler)
1. Every 6 hours, a job picks URLs from checks in the last 7 days whose result was **Safe** or **Be careful**.
2. It asks Google Safe Browsing again, and VirusTotal while the daily free quota allows.
3. If a URL is now flagged, the job updates the check (`risk_level` stop, `flagged_later` true, `last_rechecked_at`).
4. The user gets a calm Telegram message or home-screen card: "A link you checked on Monday is now known as a trick. Don't use it." with **OK** and **Ask my helper** buttons.

A separate APScheduler job runs once a day and deletes unpinned checks older than 90 days (BR4).

### 11e. Admin: manage scam rules (Create, Update, Delete)
1. Admin logs in to the admin page and opens **Scam rules**.
2. Admin adds, edits or removes a keyword rule (e.g. "claim your prize"), its risk level (Stop or Be careful) and the plain-words reason shown to users.
3. System validates (E10), saves, and uses the new rules for the next check. Admins never see any user's checks (BR2).

## 12. Alternate flows

| ID | At step | Condition | Flow |
| --- | --- | --- | --- |
| AF1 | A1 | User does not use Telegram | Use the big Check button (10b), screenshot (10a) or email scanning (B) instead |
| AF2 | A7 | Content looks safe | Bot replies ✅ "No known problems found. If someone asks for money or passwords, check again." |
| AF3 | A9 | User taps **Ask my helper** | System creates a help request with the check attached and **Strange message** already picked (UC-03 trigger 2). On the website this opens Feature 3's screen 3O; in the bot it stays in the chat and the bot replies "I told your helper, [name]" (1O). Trusted supporters and guardians see only the flagged link and reason (BR2) |
| AF4 | A9 | Guided or Independent user taps **I understand, continue** on a Stop result | Guided: the button appears only after the 5-second pause (BR3). Both: system asks once, "Are you sure?", offers **Ask my helper** again, then records decision `continued`. The helper is not told unless the user agreed to it in UC-02 |
| AF5 | 11b | User marks a check as "This was a scam" | System offers to report it to ScamShield via a link (no data sent automatically) |
| AF6 | A5 | Forwarded message has no link, only text (e.g. "send me your OTP") | Rules check the words only; APIs are skipped |
| AF7 | 10a | Screenshot text cannot be read | Reply "I couldn't read this picture. Try forwarding the message instead." |

## 13. Exception flows

| ID | At step | Exception | Handling |
| --- | --- | --- | --- |
| E1 | 10c | Empty input | Show "Paste a message first" with an arrow to the paste button |
| E2 | 10c | Input over 2,000 characters | Show "This is too long. Send just the link or the first part." |
| E3 | A6 | Safe Browsing or VirusTotal times out, errors, or the free quota is used up | Use local rules and whichever API answered; label the result "Checked partly"; queue the URL for the background re-check |
| E4 | A8 | Database write fails | Show the result anyway, warn "We could not save this check", do not crash |
| E5 | A4 | Telegram chat not linked to any account | Reply with a link to log in and link Telegram |
| E6 | 11c | Record belongs to another user | Return 403; never reveal that the record exists |
| E7 | B4 | Gmail token expired or access removed by the user in Google. While the app is in Google's Testing status, refresh tokens expire after 7 days, so this happens weekly | Stop the Gmail job for that user and send "Email checking is off. Tap here to turn it on again." on Telegram or the home screen |
| E8 | 11d | Server was off when a re-check was due | APScheduler runs the missed job once when the server starts (coalesce on) |
| E9 | A8 | Bot reply fails (Telegram API error or the user blocked the bot) | Save the check anyway and show the result as a card on the website home screen next time the user logs in |
| E10 | 11e | Admin enters a keyword rule that is empty or already exists | Show "This rule is empty or already in the list" and do not save |
| E11 | A9 | User taps **Ask my helper** but has no helper set up (UC-03 E2), or no helper answers within 30 minutes (UC-03 E4). This matters most for Learning users, who never get a continue button on Stop | Keep the Stop warning. Show "Don't tap the link. Call 1799 ScamShield for help." with a **Call 1799** button (`tel:` link) and **Set up a helper** (UC-02). The bot shows the same text and buttons. Same handling as UC-03 E2 and E4 and UC-04 section 4 (Feature 3 screen 3S) |

## 14. Business rules

- BR1: Risk wording must never blame the user (no "you were careless", no "fraud", no "phishing"; use "trick" and "stranger").
- BR2: Basic supporters never see a check. Trusted supporters and guardians see only the flagged link and the reason, and only when it is part of a help request. The full message is shared only if the user attaches it (see UC-02 access levels).
- BR3: A **Stop** result for Guided users always enforces a 5-second pause before **Continue** is available, on the website and in the Telegram bot.
- BR4: Checks older than 90 days are auto-deleted unless the user pins them.
- BR5: Only URLs are sent to Safe Browsing and VirusTotal, never the message text or any user details.
- BR6: Gmail access is opt-in, read-only, and can be turned off at any time. Safe emails are not stored.
- BR7: Screenshots are deleted straight after OCR.
- BR8: Free services only. VirusTotal calls are rate-limited to 4 a minute and results are cached for 24 hours. While the Gmail app is in Testing status, Google allows up to 100 test users, which is enough for the project, but their refresh tokens expire after 7 days (see E7). Gmail scanning is therefore a stretch feature for the prototype; the Telegram bot is the main way in.
- BR9: API keys, the bot token and OAuth secrets are kept in environment variables (`.env`), never in code or in Git.
- BR10: The text box is a fallback, never the first thing a user sees.
- BR11: A user who starts in the Telegram bot stays in the bot. The verdict, reasons, Ask my helper, Mark as safe, /history, rename and delete all work with inline buttons in the chat. The bot never sends a website link to finish a task; the website is only for setup, connecting Gmail, the full history and admin rules.

## 15. Data

**SafetyCheck**

| Field | Type | Notes |
| --- | --- | --- |
| id | int, PK | |
| user_id | int, FK → User | Owner |
| source | enum | telegram, gmail, screenshot, manual |
| content | text | Max 2,000 chars (for gmail: sender, subject and links only) |
| label | varchar(40) | User editable |
| risk_level | enum | safe, careful, stop |
| reason_codes | JSON list | e.g. `["asks_singpass", "unknown_domain"]` |
| api_results | JSON | e.g. `{"safe_browsing": "SOCIAL_ENGINEERING", "virustotal_malicious": 7}` |
| decision | enum, nullable | stopped, asked_helper, continued (null until the user taps a button) |
| user_verdict | enum, nullable | scam, ok |
| pinned | bool | Default false |
| flagged_later | bool | Set by the background re-check |
| last_rechecked_at | datetime, nullable | |
| created_at / updated_at | datetime | |

**GmailConnection**: id, user_id, refresh_token_encrypted, last_history_id, connected_at, active.

**UrlCache**: url_hash, safe_browsing_result, virustotal_result, checked_at (24-hour cache shared by all users; holds no user data).

**ScamRule** (managed in 11e, read by `KeywordChecker`)

| Field | Type | Notes |
| --- | --- | --- |
| id | int, PK | |
| rule_type | enum | keyword, asks_for |
| words | varchar(100) | Required and unique for its rule_type (E10) |
| risk_level | enum | careful, stop. Sets the rule's weight in the A7 score: careful = 1, stop = 2 |
| reason_text | varchar(120) | Plain words shown to the user (BR1) |
| created_at / updated_at | datetime | |

## 16. Flask routes

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/telegram/webhook` | Shared with UC-02 and UC-03: receives forwarded messages and button presses (Tell me why, Ask my helper, Mark as safe, Open, Rename, Delete), so a user who starts in the bot never needs the website |
| GET | `/checks/new` | Home "Check" screen: big Check button, Check a picture, Other ways to check |
| POST | `/checks` | Create and score a check (clipboard or text box) |
| POST | `/checks/screenshot` | Upload a screenshot for OCR |
| GET | `/gmail/connect` and `/gmail/callback` | Start and finish Google consent for read-only Gmail |
| POST | `/gmail/disconnect` | Stop checking emails and delete the token |
| GET | `/checks` | List my checks |
| GET | `/checks/<id>` | View one check |
| GET/POST | `/checks/<id>/edit` | Update label or verdict |
| POST | `/checks/<id>/delete` | Delete a check |
| POST | `/checks/<id>/pin` | Pin or unpin a check (BR4) |
| GET/POST | `/admin/rules` | Admin lists and adds scam keyword rules |
| POST | `/admin/rules/<id>/edit` and `/delete` | Admin updates or removes a rule |

## 16a. Python classes

The project guide asks for Python classes and objects. UC-01 uses these:

| Class | Kind | What it does |
| --- | --- | --- |
| `Checker` | Base class | Defines `check(content) -> CheckResult`. Every checker gives back the same kind of result, so the scorer can treat them all the same way |
| `KeywordChecker(Checker)` | Subclass | Runs the local rules from A5 and the admin's `ScamRule` list (11e). Works on text with or without a link (AF6) |
| `SafeBrowsingChecker(Checker)` | Subclass | Sends each URL (never the message text, BR5) to the Google Safe Browsing Lookup API v4, using `UrlCache` |
| `VirusTotalChecker(Checker)` | Subclass | Gets the VirusTotal v3 URL report, rate-limited to 4 a minute and cached for 24 hours (BR8) |
| `CheckResult` | Plain class | Holds `risk_level`, `reason_codes`, `api_results` and `partial` (true when an API didn't answer, E3) |
| `RiskScorer` | Class | Runs a list of `Checker` objects and combines their results into Stop, Be careful or Safe (A7). Marks the result "Checked partly" if any checker failed |
| `SafetyCheck` | Model class (SQLite table) | One saved check (section 15). Methods: `rename(label)`, `mark_verdict(verdict)`, `record_decision(decision)`, `set_pinned(pinned)` and `to_bot_text(support_level)` for the reply in the user's support level |

The ways in (Telegram, Gmail, screenshot, Check button, text box) all turn the message into text and a `source`, then call the same `RiskScorer`, so every path creates the same kind of `SafetyCheck`. The APScheduler jobs (Gmail poll every 5 minutes, re-check every 6 hours) reuse `RiskScorer` too. A third job runs once a day and deletes unpinned checks older than 90 days (BR4).

## 17. User journey (Darren, Guided)

| Stage | Darren does | Darren thinks / feels | ThinkFirst does | Opportunity |
| --- | --- | --- | --- | --- |
| 1. Receive | Gets "free Robux" message on WhatsApp | Excited, wants to tap quickly | Nothing yet | Teach "forward first" during setup with one practice message |
| 2. Check | Holds the message, taps Share → Telegram → ThinkFirst | No typing, easy | Scores it with rules, Safe Browsing and VirusTotal in a few seconds | Uses a habit he already has (sharing) |
| 3. Understand | Reads 🛑 and one sentence, taps Tell me why | "Oh, it's a trick" | Shows picture and optional voice | Emoji and one sentence work without much reading |
| 4. Decide | Taps OK, I won't tap it | Relieved, a bit proud | Saves check, replies "Good choice!" | Positive feedback builds the habit |
| 5. Protected later | Does nothing | Unaware | Gmail scan flags a fake bank email and messages him | Protection without him having to remember |
| Alt: Looks safe (AF2) | Forwards a message from his game club | Wants a quick yes | Replies ✅ "No known problems found. If someone asks for money or passwords, check again." | A green answer keeps the habit from feeling like a chore |
| Alt: Continue anyway (AF4) | Waits 5 seconds, taps I understand, continue | Unsure, a bit rushed | Asks "Are you sure?" once and offers Ask my helper again | Friction at the risky moment without taking away his choice |
| Alt: Ask for help (AF3) | Taps Ask my helper under the Stop result | "I'm not sure. I want Siew Ling to check." | Sends a help request with the check attached, Strange message already picked, and replies "I told your helper, Siew Ling" | He gets help without leaving the chat. The Figma journey map follows this path |

## 18. Structured AI prompt version

Use this block when asking an AI tool to help generate screens, code or test cases for this use case.

```text
ROLE: You are helping build a Flask web app called ThinkFirst for persons with intellectual disabilities (PWIDs) in Singapore.
FEATURE: UC-01 Link and message safety check (CRUD on SafetyCheck) with no-typing ways in and background monitoring.
USER: Darren, 19, support level "Guided". Reads short sentences, taps fast, does not like typing. Uses Telegram daily.
GOAL: Check a suspicious message without typing and get ✅ / ⚠️ / 🛑 with one short reason, choose OK / Ask my helper / Continue, and manage a history of checks.
WAYS IN: (1) forward to the ThinkFirst Telegram bot (webhook), (2) opt-in read-only Gmail scan every 5 minutes, (3) screenshot upload read with pytesseract, (4) big Check button reading the clipboard (navigator.clipboard.readText), (5) text box as fallback only.
SERVICES (free only): Telegram Bot API, Gmail API (gmail.readonly, OAuth, testing mode), Tesseract OCR, Google Safe Browsing Lookup API v4, VirusTotal v3 URL report (4/min, 500/day), APScheduler.
CONSTRAINTS:
- Never blame the user; use the words "trick" and "stranger", not "fraud" or "phishing".
- Guided users get a forced 5-second pause on Stop results, on the website and in the bot (the bot adds the continue button after 5 seconds). Guided users get a "Tell me why" button with up to 3 reasons. Learning users never get continue on Stop.
- Users who start in the Telegram bot stay in the chat: verdict, reasons, Ask my helper, Mark as safe, /history, rename and delete all use inline buttons; the bot never sends them to the website to finish a task.
- Basic supporters never see checks; trusted and guardian see only the flagged link and reason inside a help request.
- Send only URLs to Safe Browsing and VirusTotal. Cache results 24 h. Delete screenshots after OCR. Do not store safe emails.
- Keys and tokens from environment variables. Input max 2,000 characters; label max 40 characters.
- APScheduler: Gmail poll every 5 minutes; re-check Safe/Be careful URLs from the last 7 days every 6 hours and set flagged_later; once a day delete unpinned checks older than 90 days.
- Save each check as soon as it has a result; record the decision when the user taps.
DATA MODEL: SafetyCheck(id, user_id, source, content, label, risk_level, reason_codes, api_results, decision, user_verdict, pinned, flagged_later, last_rechecked_at, created_at, updated_at); GmailConnection(id, user_id, refresh_token_encrypted, last_history_id, connected_at, active); UrlCache(url_hash, safe_browsing_result, virustotal_result, checked_at); ScamRule(id, rule_type, words, risk_level, reason_text, created_at, updated_at).
ROUTES: POST /telegram/webhook, GET /checks/new, POST /checks, POST /checks/screenshot, GET /gmail/connect, GET /gmail/callback, POST /gmail/disconnect, GET /checks, GET /checks/<id>, GET|POST /checks/<id>/edit, POST /checks/<id>/delete, POST /checks/<id>/pin, GET|POST /admin/rules, POST /admin/rules/<id>/edit, POST /admin/rules/<id>/delete.
CLASSES: Checker base class with KeywordChecker, SafeBrowsingChecker and VirusTotalChecker subclasses; CheckResult; RiskScorer combines a list of checkers; SafetyCheck model with rename, mark_verdict, record_decision, set_pinned and to_bot_text (section 16a).
FLOWS: Follow main flows A and B, sections 10a-10c and 11a-11e, alternate flows AF1-AF7 and exception flows E1-E11 from this document. Users log in through UC-04 (Feature 4). Ask my helper opens Feature 3's help request with the check attached.
OUTPUT WANTED: Low-fidelity mobile wireframes (390 x 844) for the website and mock-ups of the Telegram bot chat, one screen per step, labelled 1A, 1B, and so on: (1) Telegram chat showing a forwarded message and the bot's Stop reply with Tell me why / OK, I won't tap it / Ask my helper; (2) the Tell me why reasons; (3) the 5-second pause and I understand, continue; (4) website home with the big Check button, Check a picture and Other ways to check; (5) results for Safe, Be careful and Stop at the Guided level; (6) My checks list with source icons; (7) check detail with Edit and Delete; (8) delete confirmation; (9) Gmail connect consent; (10) the "now known as a trick" alert card; (11) error screens for E1, E2, E3 and AF7; (12) bot chat screens for Be careful with Mark as safe, Ask my helper, /history, rename and delete, all inside the chat; (13) the admin scam rules page with the E10 error. Use large tap targets, one short sentence per screen, pictures beside every risk word, and no blaming words. After the screens, list which step or flow ID each screen covers.
```

## 19. Open questions for MINDS (15 Jan)

- Which pictures do clients already recognise for "danger" or "stop"?
- Is a 5-second pause acceptable, or too frustrating?
- Do clients use Telegram, WhatsApp or SMS most? (Many scams arrive on WhatsApp, but ThinkFirst has no WhatsApp bot. Meta's WhatsApp Cloud API exists, but it needs a verified business setup, so it is out of scope for this project. Users share or forward the message to the ThinkFirst Telegram bot instead.)
- Would clients and families be comfortable with ThinkFirst reading new emails to check links?

## 20. Figma screen map (Feature 1)

| Screen | Shows | Covers |
| --- | --- | --- |
| 1A | Website home: Check what I copied, Upload a screenshot, Telegram and email status | 10b, 10a, trigger |
| 1A2 | Type it yourself (small fallback pop-up) | 10c |
| 1B | Website result: Stop with up to 3 reasons | A7, A8 (Independent view), AF3 |
| 1U | Website result: Stop for Guided, Tell me why and the 5-second pause | A8, AF4, BR3 |
| 1U3 | Website: Guided reasons, with the pause kept | A8, AF4, BR3 |
| 1U2 | "Are you sure?" pop-up after I understand, continue | AF4 |
| 1V | Website result: No known problems found | AF2 |
| 1V2 | Website result: Be careful, with Mark as safe | A8, 11b |
| 1C | My checks list with source icons | 11a |
| 1D | One check, with Keep (pin) | 11a-3, 11b-4, BR4 |
| 1E | Edit: rename, This was a scam or This was OK, ScamShield link | 11b, AF5 |
| 1F | Delete pop-up | 11c |
| 1G | "Now known as a trick" banner | 11d |
| 1H | How a link is checked (diagram) | A5 to A7 and the scoring table, 11d |
| 1I | Bot: forward, Stop | A1 to A8 |
| 1J | Bot: Tell me why | A8 (Guided) |
| 1J2 | Bot: Tell me why for the bank email | B6, A8 |
| 1J3 | Bot: Tell me why for a Be careful result | A8 |
| 1K | Bot: No known problems found | AF2 |
| 1W | Bot: 5-second pause, I understand, continue, Are you sure? | AF4, BR3 |
| 1X | Bot: Good choice! | A11 |
| 1L | Connect Gmail (read-only) | B1 to B3, BR6 |
| 1M | Bot: email warning | B6 |
| 1N | Bot: Be careful with Mark as safe | A8 |
| 1O | Bot: Ask my helper | AF3 |
| 1P | Bot: Mark as safe | 11b |
| 1Q | Bot: /history | 11a |
| 1R | Bot: Open and rename | 11a, 11b |
| 1S | Bot: Delete | 11c |
| 1T | Bot: link is now a trick | 11d |
| 1Y | Website errors: E1, E2, E3 (Checked partly), AF7, and "I read: …" after a screenshot | E1, E2, E3, AF7, 10a-2 |
| 1Z | Bot errors: chat not linked, email checking is off | E5, E7 |
| 1AA | Admin: scam rules | 11e, E10 |
| 3S (Feature 3) | No helper yet: call 1799 or set up a helper | E11 |
| 4J, 4K, 4L, 4Q, 4R (Feature 4) | Log in, wrong password, forgot password, log in with PIN, forgot PIN | UC-04 (log-in is owned by Feature 4) |
