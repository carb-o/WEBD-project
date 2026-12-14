# Use Case: Ask for Help and Alert a Trusted Supporter

| Field | Value |
| --- | --- |
| Use case ID | UC-03 |
| Feature | Help requests and alerts |
| Owner | Manas |
| System | ThinkFirst (Flask web app) |
| Primary persona | Mdm Lim, 45, support level **Learning** |
| Supporting character (not a persona) | Her cousin, her trusted supporter and priority-1 helper |
| CRUD entities | `HelpRequest`, `Notification`, `HelpStep`, `CheckIn` |
| External services (all free) | Telegram Bot API, Gmail SMTP, APScheduler |
| Version / date | v0.6, 14 Dec 2026 (team consistency fixes, see the 14 Dec note). v0.5, 13 Dec 2026 (adds the ideas from Figma 3O to 3X: rushed card, hand-over, do it together, next-day check-in, helper nudge). v0.4, 10 Dec (helper accounts, website and bot for helpers, guardian as family admin, users stay in the Telegram bot). v0.3, 9 Dec: rubric review fixes |

> **Changes on 10 Dec 2026:** to match UC-01 v0.5, UC-02 v0.4 and UC-04 v0.5. Every helper now has their own ThinkFirst account (UC-02 BR10), so they can answer a help request in the Telegram bot, by email link, or on the website under **People I help → Help requests**. A user who starts in the Telegram bot can ask for help and follow the request without leaving the chat (UC-01 BR11). The guardian is the family admin (UC-02 9h), but that gives no extra view of help requests. Changed: actors, stakeholders, precondition 6, trigger, step 8 note, 9a, new 9f and 9g, E10, BR6, new BR9 and BR10, routes, journey and AI prompt. New Figma screens 3M and 3N; 3E and 3F now show the helper account menu (People I help, Help requests, My account).

> **Changes on 14 Dec 2026 (team consistency fixes):** names in 9c-2 and 9f now match the persona (Mdm Lim and her cousin). Each **Add more** and each quick reply is kept as its own `HelpUpdate` row, so nothing is overwritten. Precondition 2 now points to E2. Section 9 is back in order. The `queued` Notification status is removed. Check-ins are turned off with `checkin_on` in the UC-04 profile. The AI prompt lists all four entities, and there is a new section 13a for Python classes.

> **Changes on 13 Dec 2026:** to match Manas's new Figma screens 3O to 3X. The persona stays Mdm Lim (the screens were updated from Darren to Mdm Lim on 14 Dec). New: user can show a **Someone is rushing me** card (9h, 3T); the next helper gets a hand-over summary (9e step 5, 3U); helper and user can **Do it together** with a step list (9i, 3X); a **next-day check-in** in the bot and a **helper nudge** (9j, 3V and 3W); user can say how they feel while waiting (9c). Voice notes stay. Changed: CRUD entities, trigger, 9c, 9e, 9f, new 9h to 9j, A7, E11 and E12, BR11 to BR13, data (`rushed`, `user_feeling`, `HelpStep`, `CheckIn`), routes, AI prompt, open questions, and a new screen map (section 18).

---

## 1. Goal

Let the user send a help request in one tap, optionally attaching what worried them, so that their chosen supporters get a short, calm alert and can respond. Supporters are not on the ThinkFirst website 24/7, so the alert goes to an app they already check (Telegram), with email as a backup. If nobody replies within 10 minutes, ThinkFirst moves on to the next supporter. Both sides can track, update and close the request.

## 2. Actors

| Actor | Type | Description |
| --- | --- | --- |
| User (PWID) | Primary | Taps **Ask my helper** from the home screen or a ThinkFirst warning |
| Supporter (basic, trusted or guardian) | Primary | Has their own ThinkFirst helper account (UC-02 BR10). Receives the alert on Telegram or email and responds there, or logs in to the website and answers from **People I help → Help requests** (I'm on it, Can't help now, quick reply, call, mark handled). What the alert shows depends on their role (UC-02) |
| Guardian | Primary (a supporter role) | The user's family admin (UC-02 9h). For help requests they act like a trusted supporter: being family admin gives no extra access to request content |
| Telegram Bot API | Secondary (external, free) | Delivers the alert to the supporter's Telegram with **I'm on it** and **Can't help now** buttons, and sends button presses back to ThinkFirst |
| Gmail SMTP | Secondary (external, free) | Backup channel: sends the same alert by email when Telegram is not linked or fails |
| APScheduler job | Secondary (system) | Background job that runs every minute, finds alerts with no reply after 10 minutes, and escalates to the next supporter |

## 3. Stakeholders and interests

- **User:** wants help fast without needing to explain in writing.
- **Supporter:** is not online 24/7, so needs alerts on their phone in an app they already use. When they are at a computer, they can also log in to the website and see every request from the people they help in one place. Wants alerts that are calm, short and tell them what to do next; no flood of false alarms.
- **MINDS:** wants help to reach the right person, often staff rather than family.
- **Team / teacher:** the project needs active monitoring that keeps working when no one is logged in, built on free APIs.

## 4. Scenario (narrative)

Mdm Lim gets a video call from a man in a uniform who says she must pay a fine. ThinkFirst shows a big red **Help** button with her cousin's photo. She taps it. ThinkFirst records a short voice note: "Someone say police, want money." Her cousin is at work and not on the ThinkFirst website, but his phone buzzes with a Telegram message from the ThinkFirst bot: "Mdm Lim asked for help at 3:12pm. She says someone asked her for money." Under it are two buttons, **I'm on it** and **Can't help now**, and a **Call her** link. He taps **I'm on it**, calls her within four minutes, tells her to hang up, and later marks the request **Handled** with the note "Fake police call, she did not pay." If he had not replied within 10 minutes, ThinkFirst would have sent the alert to her second helper instead.

## 5. Preconditions

1. The user is logged in.
2. The user has at least one `active` supporter with "Tell them when I tap Ask my helper" turned on (UC-02). If not, the request is not sent and E2 applies.
3. Each such supporter has a working contact method: a linked Telegram chat or a verified email (UC-02).
4. The ThinkFirst server is running with the Telegram bot token and Gmail app password set in environment variables, and the APScheduler job is started.
5. The device has an internet connection (see E1 for offline).
6. Supporters do not need to be logged in to respond: Telegram buttons and signed one-click email links work without a login. To answer on the website (9a, 9b), a supporter logs in with their helper account (UC-02 BR10) and opens **People I help → Help requests**.

## 6. Postconditions

**Success:**
1. A `HelpRequest` record exists with status `open`, `acknowledged`, `escalated`, `handled` or `cancelled`.
2. One `Notification` record exists for every message sent (one per supporter per channel), with `sent_at`, delivery `status` and `responded_at`.
3. Each supporter saw only what their role allows (UC-02 access levels) and what the user chose to attach.

**Failure:**
1. The user is shown a fallback: a button to phone the first supporter directly, and the ScamShield helpline 1799.

## 7. Trigger

- User taps **Ask my helper** on the home screen, or
- User taps **Ask my helper** on a ThinkFirst warning (UC-01 alternate flow AF3), which pre-attaches that check, or
- User gets a **Stop** on the self-reported "I'm about to pay someone" check (UC-04 A5). System creates the help request automatically with reason **Someone wants money**, and the user can still cancel it with **I'm OK now**, or
- User taps **Ask my helper** under a bot answer, or sends `/help`, in the ThinkFirst Telegram bot. The whole flow then runs in the chat (9f), or
- User taps **Tell [helper] now** on the **Someone is rushing me** card (9h).

## 8. Main flow (Create)

1. User taps **Ask my helper**.
2. System shows "What's wrong?" with four picture options: **Someone wants money**, **Someone wants my details**, **Strange message**, **I'm not sure**, plus an optional **Record voice** button. If launched from a UC-01 warning, **Strange message** is already picked.
3. User picks an option (and optionally records up to 30 seconds of voice).
4. System shows "Send to: [Cousin photo]" and an **Attach the thing that worried me** toggle (on if launched from a warning, off otherwise).
5. User taps **Send**.
6. System creates a `HelpRequest` (status `open`).
7. System finds all active supporters with help alerts enabled, ordered by priority.
8. System builds the alert for the priority-1 supporter's role and sends it on their contact method:
   - Basic supporter: name, time, chosen option and a **Call her** link.
   - Trusted supporter or guardian: the same, plus the flagged link and the reason in plain words if the request came from a check (A5).
   - Telegram (preferred): Bot API `sendMessage` with two inline buttons, **I'm on it** and **Can't help now**.
   - Email (backup): the same text by Gmail SMTP with two one-click links.
   - Voice note (only if the user turned on attach): sent on Telegram with `sendVoice` right under the alert, or as a signed link in the email.
9. System saves a `Notification` (channel, `sent_at`, status `sent`).
10. System shows the user "Your helper has been told. Stay calm. Don't send money." with a big **Call [Cousin]** button.
11. Supporter taps **I'm on it** in Telegram (or the email link). Telegram sends the button press to the ThinkFirst webhook `/telegram/webhook`.
12. System sets the Notification to `acknowledged` with `responded_at`, sets the HelpRequest to `acknowledged`, and tells the user "[Cousin] is coming to help."

If the user started in the Telegram bot, steps 2 to 5, 10 and 12 happen as bot messages and inline buttons in the same chat (9f).

## 9. Other CRUD flows

### 9a. Read: view requests
- **User:** taps **My help requests** to see a list with status icons (waiting, helper coming, done).
- **Supporter:** logs in with their helper account and opens **People I help → Help requests** (Figma 3E). It lists open requests from everyone they help, newest first, showing only what their role allows. The link in the Telegram or email alert opens the same page (after log-in, if needed). They can also do everything from the bot without logging in.

### 9b. Update: supporter closes the request
1. Supporter taps **Mark handled** (on the website, or the **Done** button that appears in Telegram after **I'm on it**).
2. Supporter picks an outcome (scam stopped, not a scam, money lost, other) and adds an optional note (max 200 characters).
3. System sets status `handled` and shows the user "Done. [Cousin] helped you."

### 9c. Update: user adds information
1. While status is `open` or `acknowledged`, user taps **Add more** (Figma 3C, 3P; in the bot, 3R).
2. User records another voice note, picks another option, or types a short note (optional, max 200 characters). User can also tap how they feel: **I'm OK** or **I'm scared**.
3. System saves each addition as a new `HelpUpdate` row (so earlier voice notes and notes are kept), updates `user_note` or `user_feeling` to the latest value, and sends a short follow-up Telegram or email message to the supporter who is handling it. A tap on **I'm scared** is saved as `user_feeling` and shown to the helper.

### 9c-2. Update: supporter sends a quick reply
1. After **I'm on it**, the bot shows three quick-reply buttons: **Don't tap the link**, **Don't send any money**, **I'll call you now**. The website inbox shows the same buttons.
2. Supporter taps one.
3. System saves it on the HelpRequest and shows it to the user as a large card with a picture, e.g. "[Cousin] says: Don't tap the link." Each quick reply is saved as a `HelpUpdate` row, and `quick_reply` holds the latest one. Supporters cannot type free text, so messages stay calm and short (BR3).

### 9d. Delete: user cancels a request
1. While status is `open`, user taps **I'm OK now**.
2. System sets status `cancelled`, stops any pending escalation, and sends the supporter "Mdm Lim says she is OK now."
3. User can delete closed requests from their own history; supporter's copy keeps only outcome and time.

### 9e. Background monitoring: escalation job (APScheduler)
1. Every minute, the job looks for Notifications with status `sent` and no `responded_at` that are more than 10 minutes old, on requests that are still `open` or `escalated`.
2. For each one, it marks the Notification `no_response` and the HelpRequest `escalated`.
3. It sends the alert to the next supporter by priority (Telegram, then email), saves a new Notification, and tells the user "Trying [next helper]."
4. When there is no next supporter, or 30 minutes have passed since the request, it stops and shows the user the fallback in E4.
5. **Hand-over:** the next helper's alert links to a hand-over page (Figma 3U). It shows, by their role, what happened so far (reason, attached check, who was tried and when), how the user feels (`user_feeling`) and a suggested first line, e.g. "Well done for asking. You did the right thing." So the user does not have to explain again. The helper answers with **I'm on it**, **Can't help now** or **Call her**, as in 9g.

### 9f. Create and read: user asks for help in the Telegram bot
1. User taps **Ask my helper** under a bot answer (UC-01 1O) or sends `/help`.
2. Bot asks "What's wrong?" with four inline buttons: **Someone wants money**, **Someone wants my details**, **Strange message**, **I'm not sure**. The user can also send a voice message.
3. Bot shows "Send to: [Cousin]?" with **Send** and **Pick someone else** (Learning users skip this; it goes to priority 1).
4. System creates the HelpRequest and sends the alert as in steps 6 to 9.
5. Bot replies "I told [Cousin]. Stay calm. Don't send money." and later posts status updates in the same chat: "[Cousin] is coming", the supporter's quick-reply card, "Trying your next helper", and "Done. [Cousin] helped you." (Figma 3M, 3N).
6. **I'm OK now** (9d) is an inline button on the bot's message. Cancelling says "No worries. [Cousin] will be told you are safe." The website shows the same kind wording in a pop-up (Figma 3D).
7. While a request is open, `/help` or **My help request** shows that request (reason, time, the helper's quick reply) with **Add more info** and **Cancel request**, instead of starting a new one (BR5, Figma 3R).

### 9g. Read and update: supporter answers on the website
1. Supporter opens a request from **Help requests** (Figma 3F).
2. The page shows who asked, when, the reason picture, and, by role, the flagged link and reason or the attached voice note.
3. Supporter taps **I'm on it**, a quick reply (9c-2) or **Mark handled** (9b). The result is the same as tapping the Telegram buttons, and the Telegram alert is updated so it doesn't ask again.

### 9h. Create: "Someone is rushing me" card
1. User taps **Someone is rushing me** on the Help page (Figma 3T), for when someone on the phone, at the door or at a machine is pushing them to act.
2. System shows a full-screen card in large text: "Please wait. I need to ask my helper first." with "Show this screen or read it out loud."
3. User taps **Tell [helper] now** or **Call [helper]**.
4. **Tell now** creates a help request at once (reason **I'm not sure**, `rushed` = true) and skips steps 2 to 4 of the main flow. The alert adds "She says someone is rushing her." **Call** opens the phone dialler (`tel:` link) and creates nothing.

### 9i. Read and update: do it together
1. After **I'm on it**, the helper can tap **Do it together** on the request page (website) and pick up to 3 short steps from a preset list, e.g. **Do not tap the link**, **Read the message to me**, **Put the phone down**.
2. The user's request page and the bot show "Let's do this together" with the steps (Figma 3X).
3. While they talk on the phone, the helper ticks each step. Only the helper ticks; the user does not have to press anything.
4. The user's page checks for changes every 5 seconds, so ticks appear without a refresh. No extra service is needed.

### 9j. Background: next-day check-in and helper nudge (APScheduler)
1. The day after a request is `handled`, at 10am, the bot asks the user "How do you feel about yesterday?" with three buttons: **I feel good**, **A bit worried**, **Still worried** (Figma 3V). It always starts with praise, e.g. "You were brave to ask for help."
2. System saves the answer as a `CheckIn`. If the answer is **Still worried**, the bot says "I will let [helper] know you are still worried" and tells the helper who handled the request.
3. If the user says **Still worried** on two check-ins in a row, the helper gets a nudge (Figma 3W): "[Name] said still worried twice. Maybe give her a quick call." with **I'll call her**, **Not now** and **She is okay**.
4. If the helper taps **Not now**, the bot reminds them once more at 6pm. There is no further reminder.
5. Check-ins stop after the user answers **I feel good**, or after 3 days. The user can turn check-ins off in their profile (`checkin_on`, UC-04).

## 10. Alternate flows

| ID | At step | Condition | Flow |
| --- | --- | --- | --- |
| A1 | 3 | Learning user cannot choose | Default to **I'm not sure** after 10 seconds and continue |
| A2 | 4 | User has two or more eligible supporters | Learning: auto-send to priority 1. Guided/Independent: let user pick who goes first |
| A3 | 11 | No reply within 10 minutes | Escalation job (9e) alerts the next supporter, marks the request `escalated`, tells user "Trying [next helper]" |
| A4 | 11 | Supporter taps **Can't help now** | Notification set to `declined`; system escalates to the next supporter immediately, without waiting 10 minutes |
| A5 | 8 | Request launched from a UC-01 Stop result | Trusted supporters and guardians also get the flagged link and reason in plain words, e.g. "A website asked for her Singpass". Basic supporters get only the reason picture the user chose |
| A6 | 8 | Supporter has not linked Telegram | Send by email only; the 10-minute timer still applies |
| A7 | 1 | User already has an `open` request | Show that request (Figma 3P, or 3R in the bot) with **Add more** and **I'm OK now**, instead of a new form (BR5) |

## 11. Exception flows

| ID | At step | Exception | Handling |
| --- | --- | --- | --- |
| E1 | 5 | No internet | The request cannot be sent. Show "No internet. Call [Cousin] now." with a big **Call** button that opens the phone dialler (`tel:` link, works offline) and the 1799 ScamShield Helpline. Nothing is saved until the user is back online |
| E2 | 7 | No eligible supporters | Show "You have no helper set up" with buttons to call 1799 ScamShield Helpline or set up a helper |
| E3 | 8 | Telegram send fails (API error, or the supporter blocked the bot) | Mark that Notification `failed`, send the email backup straight away; if email also fails, move to the next supporter |
| E4 | 9e | No supporter replies within 30 minutes in total | Tell user "No helper answered. Don't send any money. Call 1799 for help." |
| E5 | 3 | Voice recording permission denied | Hide voice option; picture options still work |
| E6 | 9a | Supporter tries to open a request from someone who paused or removed them | Return 403 |
| E7 | 9e | Server restarts while an alert is waiting | Escalation state lives in the database (Notification rows), so the job picks up where it left off when the server starts again |
| E8 | 11 | Telegram webhook receives a button press with an unknown or expired token | Ignore it and reply in Telegram "This alert is closed." |
| E9 | 8 | Voice note fails to upload or send | Send the alert without it and add "She also recorded a voice note. Open ThinkFirst to hear it." |
| E10 | 9a | Supporter opens the website link from an alert while logged out, or logged in as someone else | Show the log-in page, then return to that request. If the account is not a helper for that user, return 403 (E6) |
| E11 | 9i | Phone call drops during **Do it together** | Steps stay as they are. The user sees "[Cousin] will call back" with a **Call [Cousin]** button; the helper can keep ticking when they reconnect |
| E12 | 9j | User has not linked Telegram, or does not answer the check-in | Show the check-in on the ThinkFirst home page instead. No answer is treated as no answer, never as "still worried", and no nudge is sent |

## 12. Business rules

- BR1: Alerts are sent only to supporters whose consent includes help requests (UC-02).
- BR2: What an alert shows depends on the supporter's role: basic gets name, time, chosen option and a call link; trusted and guardian also get the flagged link and reason. The full message text or voice note is included only if the user turned the attach toggle on. No role ever gets the user's private messages.
- BR3: Alert wording must be calm: no capital letters, no "URGENT", no "SCAM DETECTED".
- BR4: Escalation timing: 10 minutes per supporter, max 30 minutes total, then fallback message. **Can't help now** escalates at once.
- BR5: A user can have only one `open` request at a time; new taps add to it.
- BR6: Supporters are not online 24/7. ThinkFirst must never depend on a supporter having the website open: every alert goes to Telegram first, with email as backup. Supporters can also log in to the website at any time to see and answer requests.
- BR7: Only free services are used: Telegram Bot API, Gmail SMTP with an app password, and APScheduler. No paid SMS.
- BR8: The bot token and Gmail app password are kept in environment variables (`.env`), never in code or in Git.
- BR9: A user who starts in the Telegram bot stays in the chat (UC-01 BR11). Asking for help, the confirmation, status updates and quick-reply cards all arrive as bot messages.
- BR10: Being the guardian (family admin, UC-02 9h) gives no extra access to help requests. A guardian sees the same as a trusted supporter, and only if their consent includes help requests.
- BR11: The hand-over summary (9e step 5) shows only what the next helper's role allows (BR2). It never shows private messages.
- BR12: Only the helper can tick **Do it together** steps, and steps come from a preset list, never free text (same reason as BR3).
- BR13: Check-ins and nudges are gentle and limited: at most one check-in a day for 3 days, at most one nudge and one 6pm reminder per request. The user is always told before a helper hears that they are still worried, and can turn check-ins off.

## 13. Data

**HelpRequest**

| Field | Type | Notes |
| --- | --- | --- |
| id | int, PK | |
| user_id | int, FK → User | |
| reason | enum | wants_money, wants_details, strange_message, not_sure |
| voice_note_path | varchar, nullable | Max 30 s |
| safety_check_id | int, FK → SafetyCheck, nullable | Link and reason shown to trusted and guardian roles |
| attach_consent | bool | Full message text or voice note shared only if true |
| rushed | bool | True if sent from the Someone is rushing me card (9h) |
| user_note | varchar(200), nullable | Short typed note from Add more (9c) |
| user_feeling | enum, nullable | ok, scared (9c) |
| status | enum | open, acknowledged, escalated, handled, cancelled |
| outcome | enum, nullable | scam_stopped, not_scam, money_lost, other |
| supporter_note | varchar(200), nullable | |
| quick_reply | enum, nullable | dont_tap_link, dont_send_money, calling_now |
| handled_by | int, FK → Supporter, nullable | |
| created_at / updated_at | datetime | |

**Notification** (replaces the earlier Alert table)

| Field | Type | Notes |
| --- | --- | --- |
| id | int, PK | |
| help_request_id | int, FK → HelpRequest | |
| supporter_id | int, FK → Supporter | |
| channel | enum | telegram, email |
| sent_at | datetime | Used by the escalation job for the 10-minute check |
| status | enum | sent, failed, acknowledged, declined, no_response |
| responded_at | datetime, nullable | Set when the supporter taps I'm on it or Can't help now |

**HelpStep** (9i, Do it together)

| Field | Type | Notes |
| --- | --- | --- |
| id | int, PK | |
| help_request_id | int, FK → HelpRequest | |
| step | enum | dont_tap_link, read_message_to_me, put_phone_down |
| position | int | 1 to 3 |
| ticked_at | datetime, nullable | Set when the helper ticks it |

**CheckIn** (9j, next-day check-in)

| Field | Type | Notes |
| --- | --- | --- |
| id | int, PK | |
| help_request_id | int, FK → HelpRequest | |
| asked_at | datetime | |
| answer | enum, nullable | good, bit_worried, still_worried |
| helper_told_at | datetime, nullable | Set when the helper is told "still worried" |
| nudge_sent_at | datetime, nullable | Set when the helper nudge (9j step 3) goes out |

**HelpUpdate** (9c and 9c-2: every addition, kept in order)

| Field | Type | Notes |
| --- | --- | --- |
| id | int, PK | |
| help_request_id | int, FK → HelpRequest | |
| author | enum | user, supporter |
| kind | enum | voice, note, reason, feeling, quick_reply |
| value | varchar(200) | The note text, reason, feeling or quick reply code, or the voice file path (max 30 s) |
| created_at | datetime | |

## 13a. Python classes

| Class | Kind | What it does |
| --- | --- | --- |
| `HelpRequest` | Model class (SQLite table) | One help request (section 13). Methods: `acknowledge(supporter)`, `add_update(author, kind, value)`, `cancel()`, `close(outcome, note)` and `escalate()` (moves to the next supporter by priority, 9e) |
| `AlertSender` | Base class | Defines `send(supporter, alert) -> Notification`. Builds the alert text for the supporter's role (BR2) |
| `TelegramSender(AlertSender)` | Subclass | Sends with Bot API `sendMessage` and inline buttons, and `sendVoice` if the user attached a voice note |
| `EmailSender(AlertSender)` | Subclass | Sends the same alert by Gmail SMTP with signed one-click links. Used when Telegram is not linked or fails (E3) |
| `EscalationJob` | Class | The APScheduler job that runs every minute (9e): finds unanswered Notifications older than 10 minutes and calls `escalate()` |
| `CheckInJob` | Class | The daily 10am job (9j): sends check-ins and nudges, within the limits in BR13 |

## 14. Flask routes

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/help/new` | Show "What's wrong?" screen |
| POST | `/help` | Create request and send the first alert |
| GET | `/help` | List my requests (user) |
| GET | `/help/<id>` | View one request |
| POST | `/help/<id>/add` | User adds information |
| POST | `/help/<id>/cancel` | User cancels |
| GET | `/supporter/requests` | Supporter's Help requests page, reached from People I help (`/helping`, UC-02). Needs log-in |
| GET | `/supporter/requests/<id>` | Supporter views one request (9g) |
| POST | `/supporter/requests/<id>/ack` | Supporter acknowledges (website) |
| POST | `/supporter/requests/<id>/handle` | Supporter closes with outcome |
| POST | `/supporter/requests/<id>/reply` | Supporter sends a quick reply (website) |
| GET | `/help/rushed` | Someone is rushing me card (9h) |
| POST | `/help/rushed` | Tell my helper now (creates a rushed request) |
| GET | `/help/<id>/together` | User's Do it together page (9i) |
| GET | `/help/<id>/together.json` | Current step ticks, checked every 5 seconds |
| GET | `/supporter/requests/<id>/handover` | Next helper's hand-over page (9e step 5) |
| POST | `/supporter/requests/<id>/steps` | Helper picks the Do it together steps |
| POST | `/supporter/requests/<id>/steps/<step_id>/tick` | Helper ticks a step |
| POST | `/telegram/webhook` | Receives Telegram button presses, the /start linking message (UC-02), the user's `/help` command and help buttons (9f), and check-in and nudge answers (9j) |
| GET | `/n/<token>/ack` and `/n/<token>/decline` | One-click email links (signed, single-use token) |

## 15. User journey (Mdm Lim, Learning, and her cousin)

| Stage | Mdm Lim does | She feels | Cousin does | ThinkFirst does | Opportunity |
| --- | --- | --- | --- | --- | --- |
| 1. Danger | Gets call from "police" | Scared | Is at work, away from a computer | Shows big red Help button with cousin's photo | Face photo is easier than a name |
| 2. Ask | Taps Help, taps "wants money" picture, says a few words | Still scared | | Creates request, sends calm Telegram message | One tap; voice instead of typing |
| 3. Reassure | Sees "Your helper has been told. Don't send money." | Calmer | Phone buzzes; reads who, when, what | Starts the 10-minute timer | Reach the helper where they already are |
| 4. Respond | Answers cousin's call, hangs up on scammer | Relieved | Taps I'm on it in Telegram, calls within 4 min | Records reply, shows "helper coming" | Fast acknowledgement reduces panic |
| 5. Close | Sees "Done. Cousin helped you." | Safe | Taps Done, adds "Fake police, did not pay" | Saves outcome | Outcome data shows MINDS which scams are common |
| Later | Nothing | Safe | That evening, logs in on the website and checks Help requests to see the outcome is saved | Shows all requests from the people he helps | The website gives helpers a full view when they have time |
| Alt: No reply (A3, E4) | Waits; sees "Trying your next helper", then after 30 minutes "Don't send any money. Call 1799." | Anxious, then calmer | Doesn't see the alert in time | Escalates every 10 minutes, then shows the helpline | She is never left with no next step |
| Alt: Rushed (9h) | A caller says "pay now"; she shows the "Please wait" card and taps Tell cousin now | Pressured, then steadier | Gets an alert saying she is being rushed | Creates the request at once | The card gives her words to say |
| Next day (9j) | Bot asks how she feels; she taps A bit worried | Calm | Nothing, unless she says Still worried | Saves the check-in | Catches worry that lasts after the scam |
| Alt: Can't help now (A4) | Sees "Trying your next helper" straight away | Calm | Taps Can't help now in a meeting | Sends to the next helper at once | No waiting 10 minutes for a "no" |

## 16. Structured AI prompt version

```text
ROLE: You are helping build a Flask web app called ThinkFirst for persons with intellectual disabilities (PWIDs) in Singapore.
FEATURE: UC-03 Help requests and alerts (CRUD on HelpRequest, Notification, HelpStep and CheckIn, with HelpUpdate for additions), with off-site alerts and background escalation.
USERS: Mdm Lim, 45, support level "Learning", reads little English, recognises faces and icons. Her cousin is her priority-1 trusted supporter with his own helper account; he is away from a computer most of the day but can log in to the website in the evening.
GOAL: One-tap help request with picture reasons and optional voice note; calm alert to the right supporter on Telegram (email backup); supporter replies with buttons; escalation to the next supporter if no reply in 10 minutes.
SERVICES (free only, no SMS): Telegram Bot API (sendMessage with inline keyboard, webhook for button presses), Gmail SMTP with app password (Flask-Mail), APScheduler BackgroundScheduler job every 1 minute.
CONSTRAINTS:
- Alert only supporters whose consent includes help requests (from UC-02).
- Alert content by role: basic = name, time, reason, call link; trusted and guardian = also flagged link and reason. Full message or voice only if the user turned on "attach". Never private messages.
- Calm wording only: no "URGENT", no capitals. Supporters reply only with 3 preset quick replies (dont_tap_link, dont_send_money, calling_now), never free text to the user.
- Reasons: wants_money, wants_details, strange_message, not_sure. Voice note (max 30 s) only if attach is on: Telegram sendVoice or a signed email link.
- Offline: no local queue; show a tel: Call button and the 1799 helpline.
- Escalate after 10 minutes per supporter or at once on "Can't help now"; max 30 minutes, then show fallback with ScamShield Helpline 1799.
- Only one open request per user at a time.
- Helpers have accounts (UC-02 BR10): they answer in Telegram, by email link, or on the website under People I help → Help requests (log-in needed).
- A user who starts in the Telegram bot stays in the chat: /help, the reason buttons, the confirmation and status updates are bot messages.
- The guardian (family admin) gets no extra access to help requests; same as trusted.
- "Someone is rushing me" card with Tell now and Call buttons; Tell now creates a rushed request at once.
- The next helper gets a hand-over summary so the user does not explain twice; never private messages.
- Do it together: helper picks up to 3 preset steps and ticks them during the call; the user's page checks for ticks every 5 seconds.
- Next-day check-in in the bot (good / a bit worried / still worried) for up to 3 days; "still worried" twice nudges the helper once, plus one 6pm reminder. The user is told first and can turn check-ins off.
- Secrets (bot token, Gmail app password) come from environment variables.
DATA MODEL: HelpRequest(id, user_id, reason, voice_note_path, safety_check_id, attach_consent, status, outcome, supporter_note, quick_reply, handled_by, rushed, user_note, user_feeling, created_at, updated_at); Notification(id, help_request_id, supporter_id, channel, sent_at, status, responded_at); HelpStep(id, help_request_id, step, position, ticked_at); CheckIn(id, help_request_id, asked_at, answer, helper_told_at, nudge_sent_at); HelpUpdate(id, help_request_id, author, kind, value, created_at). Supporter has role, contact_method and email (UC-02); the supporter's telegram_chat_id is on their User (UC-04).
ROUTES: GET /help/new, POST /help, GET /help, GET /help/<id>, POST /help/<id>/add, POST /help/<id>/cancel, GET /supporter/requests, GET /supporter/requests/<id>, POST /supporter/requests/<id>/ack, POST /supporter/requests/<id>/handle, POST /supporter/requests/<id>/reply, GET /help/rushed, POST /help/rushed, GET /help/<id>/together, GET /help/<id>/together.json, GET /supporter/requests/<id>/handover, POST /supporter/requests/<id>/steps, POST /supporter/requests/<id>/steps/<step_id>/tick, POST /telegram/webhook, GET /n/<token>/ack, GET /n/<token>/decline.
FLOWS: Follow main flow 1-12, sections 9a-9j (including 9c-2 quick replies), alternate flows A1-A7 and exception flows E1-E12 from this document.
OUTPUT WANTED: Low-fidelity mobile wireframes (390 x 844) for the website and mock-ups of the supporter's Telegram chat, one screen per step, labelled 3A, 3B, and so on: (1) home with the big red Help button and the helper's photo (Learning level); (2) "What's wrong?" with 4 picture options and Record voice; (3) Send to [photo] with the attach toggle; (4) "Your helper has been told" with the Call button; (5) the supporter's Telegram alert with I'm on it / Can't help now / Call her; (6) quick-reply buttons and the user's "[Cousin] says" card; (7) user's request status (waiting, helper coming, done); (8) supporter inbox and Mark handled with outcome; (9) "Trying your next helper"; (10) the 30-minute fallback with 1799; (11) error screens for E1, E2 and E5; (12) the user's Ask my helper flow inside the Telegram bot; (13) the helper's Help requests page and one request on the website; (14) the Someone is rushing me card; (15) the next helper's hand-over page; (16) Do it together; (17) the next-day check-in and the helper nudge in Telegram. Use faces and icons instead of names where possible, calm colours (no flashing red text), and large tap targets. After the screens, list which step or flow ID each screen covers.
```

## 17. Open questions for MINDS (15 Jan)

- Who should clients reach first: staff or family? Does this change at night?
- What should an alert say so families don't panic?
- Do families and hostel staff already use Telegram, or is email more realistic for some of them?
- Is 10 minutes the right wait before trying the next helper?
- Would a next-day check-in feel caring or intrusive to clients? Is 3 days too long?
- Would clients use a "Please wait" card with a scammer in front of them, or is calling straight away easier?

## 18. Figma screen map (Feature 3)

| Screen | Shows | Covers |
| --- | --- | --- |
| 3A | Ask for help: pictures, who helps, note | Main flow 1 to 5 |
| 3B | My help requests list | 9a (user) |
| 3C | Add more to a request (labelled "Edit help request" in Figma; rename to Add more) | 9c |
| 3D | Cancel pop-up, kind wording | 9d |
| 3E | Helper's Help requests page | 9a (supporter) |
| 3F | One request on the helper's page, quick reply, close | 9g, 9c-2, 9b |
| 3G | Close request pop-up | 9b |
| 3H | Helper picks Telegram and backup email | Precondition 3 (UC-02) |
| 3I to 3K | Telegram alert, I'm on it, Can't help now | Main flow 8 to 12, A4 |
| 3L | 10 / 20 / 30-minute escalation rule | 9e, A3, E4 |
| 3M, 3N | Ask for help and status in the bot | 9f |
| 3O | Ask for help from a check, Strange message pre-picked | Trigger 2, main flow 2 and 4 |
| 3P | My request details and status | 9a, 9c, A7 |
| 3Q | Bot: Learning level sends to first helper | A2 |
| 3R | Bot: my open request, add more, cancel | 9f step 7, 9c, 9d |
| 3S | No supporter yet | E2 |
| 3T | Someone is rushing me card | 9h |
| 3U | Hand-over to the next helper | 9e step 5 |
| 3V | Next-day check-in | 9j steps 1 and 2 |
| 3W | Helper nudge | 9j steps 3 and 4 |
| 3X | Do it together | 9i |

> The Figma screens show Mdm Lim and her cousin (shown as "Cousin"), with Ms Tan as her second helper, and 3E, 3F and 3H use `/supporter/...` addresses (updated 14 Dec). Prototype links added on 14 Dec: 3B request → 3P, 3T Tell Cousin now → 3B, 3M Send → 3N, 3U I'm on it → 3F, 3V Still worried → 3W. 3L is a diagram and has no links.
