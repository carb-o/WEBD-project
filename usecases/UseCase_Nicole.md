# Use Case: Choose Trusted Supporters and What They Can See

| Field | Value |
| --- | --- |
| Use case ID | UC-02 |
| Feature | Trusted supporters, roles and consent |
| Owner | Nicole |
| System | ThinkFirst (Flask web app) |
| Primary persona | Nurul, 31, support level **Guided** |
| Supporting character (not a persona) | Siew Ling, Darren's mother and guardian. Darren is the UC-01 persona |
| CRUD entities | `Supporter`, `ConsentSetting` |
| External services (all free) | Telegram Bot API (linking a supporter's Telegram), Gmail SMTP (invites) |
| Version / date | v0.5, 14 Dec 2026 (team consistency fixes, see the 14 Dec note). v0.4, 12 Dec (payment alert removed). v0.4 draft, 10 Dec 2026 (every helper now has a ThinkFirst account: accepting an invite leads to sign up or log in). v0.3, 9 Dec: rubric review fixes |

> **Changes on 14 Dec 2026 (team consistency fixes):** BR12 and the guardian actor row now match the access table (a guardian sees the flagged link and reason inside a help request, like a trusted supporter). Helper sign-up follows UC-04 10d step 6 (`/register?invite=<token>`: nickname, locked email and password). The helper's Telegram chat is stored once on their `User` (UC-04), not on each `Supporter` row. Invited helpers count toward the limit of 3. The level-change alert points to UC-04 10b, and unlock and reset link point to the new UC-04 10e. Section 9 is back in order, the AI prompt covers the guardian pages, and there is a new section 14a for Python classes.

> **Changes on 10 Dec 2026:** supporters never made an account, but A1 said "System finds them by email" and supporters could see pages. Now every helper has a ThinkFirst account: **Accept** on the invite opens the UC-04 sign-up page, or log-in if they already have one, and the `Supporter` record is linked to that `User`. Helpers get a **People I help** page (9f) and can answer from the website or the Telegram bot. Changed: actors, steps 10 to 12, 9f, 9g, A1, E12, access table, BR10, BR11, data, routes and the AI prompt. New Figma screens 2F to 2K. Member2 (Nicole): please review and log this in your AI usage log.

> **Changes on 12 Dec 2026:** the "big payment" alert is removed, because ThinkFirst cannot see bank or PayNow apps. A **Stop** on the self-reported "I'm about to pay someone" check (UC-04 A5) is now sent as a help request, so it is covered by "Tell them when I tap Ask my helper". Changed: actors, stakeholders, scenario, steps 5 and 8, A3, data, journey and AI prompt. Figma 2B, 2C, 2F and 2J updated.

> **Changes on 10 Dec 2026, later:** the guardian is now the **family admin** for their user (9h): invites, pauses or removes helpers, unlocks the account, sends a password reset link and can start a delete. At Learning these apply straight away; at Guided and Independent the user approves. The guardian never sees private data (BR12), and every action is shown in **What Mum changed** (BR13, `GuardianActionLog`). The site admin now only updates scam rules and sees anonymous stats. New Figma screens 2L to 2N.

---

## 1. Goal

Let the user add up to three supporters, give each one a role (basic, trusted or guardian), choose exactly which alerts each one gets and how they are reached (Telegram or email), and change or remove that consent at any time. The design borrows from CPF's Trusted Contact service: supporters get alerts but cannot see account details or act on the user's behalf, except where the guardian role allows it.

## 2. Actors

| Actor | Type | Description |
| --- | --- | --- |
| User (PWID) | Primary | Owns the account, decides who is a supporter and what role they have, and can always see what each supporter sees |
| Supporter | Primary (for invite acceptance) | Family member, hostel staff or job coach who accepts an invite. Has one role: basic, trusted or guardian. Has their own ThinkFirst account (made with the UC-04 sign-up page when they accept), so they can help from the website and from the Telegram bot. One account can help more than one user |
| Guardian | Primary (a supporter role) | Usually a parent. The **family admin** for this one user: sets up the account, invites, pauses or removes other helpers, unlocks the account, sends a password reset link and can start deleting the account (9h, UC-04 10e). At Learning these changes apply straight away; at Guided and Independent the user must say yes first. Unlock and the reset link apply straight away at every level (UC-04 10e). Never sees checks, messages, emails or location. Sees the flagged link and reason only inside a help request, like a trusted supporter, and only if the user consented to help request alerts |
| Setup helper | Secondary | MINDS staff who may sit with the user during setup to explain choices; does not get an account |
| Gmail SMTP | Secondary (external, free) | Sends invite links and backup alerts |
| Telegram Bot API | Secondary (external, free) | Links the supporter's Telegram chat so alerts reach them when they are not on the website |
| Deputy (court-appointed) | Secondary | May manage the user's money under a court order. Is added as a normal supporter (usually trusted); ThinkFirst only suggests that help requests also go to them (A3) |
| Admin (site team) | Secondary | Updates the scam rules and sees anonymous stats only. Cannot view, lock, unlock or manage any account; account help goes through the user's guardian (BR9) |

## 3. Stakeholders and interests

- **User:** wants help when needed but does not want family reading private chats.
- **Supporter:** is not online 24/7, so wants alerts on Telegram or email rather than having to keep the website open. Wants to be told early, clearly and calmly.
- **Guardian (parent):** wants enough control to set things up and keep a Learning-level child safe, without spying on them.
- **MINDS:** wants to protect clients' right to privacy and relationships.
- **Deputy (if any):** may want to hear when the user asks for help about money.

## 4. Scenario (narrative)

Nurul sits with a hostel staff member to set up ThinkFirst. She adds "Kak Aini (hostel staff)" as a **trusted** supporter and "Brother" as a **basic** supporter. For Kak Aini she turns on "Tell her when I ask for help" and "Send her a weekly summary". For her brother she turns on only "Tell him when I ask for help". Nothing is shared about her chats or photos. Both supporters get an email invite, accept it, and tap **Connect Telegram** so alerts reach their phones. A month later Nurul argues with her brother and pauses his access with one tap; she can turn it back on later.

In a different home, Siew Ling is the **guardian** for her son Darren (Guided). She helped him set up the account. When she thinks he should move to Learning, she can only suggest it; Darren decides. Darren can open "What Mum sees" at any time.

## 5. Preconditions

1. The user is logged in.
2. The user has fewer than three active or invited supporters (for adding).
3. For Learning-level users, a setup helper or guardian session is recommended (system shows a prompt, not a block).
4. The user knows an email address for the supporter (needed for the invite).
5. Gmail SMTP and the Telegram bot token are set in environment variables.

## 6. Postconditions

**Success:**
1. A `Supporter` record exists with a `role` (basic, trusted, guardian), a `contact_method` (telegram, email) and status `invited`, `active`, `paused` or removed.
2. A `ConsentSetting` record lists exactly which alert types that supporter may receive.
3. Every change is written to a consent audit log visible to the user.

**Failure:**
1. Existing supporters and consent settings are unchanged.

## 7. Trigger

User taps **My helpers** on the home screen, or the onboarding flow reaches the "Who helps you?" step.

## 8. Main flow (Create: add a supporter)

1. User taps **My helpers** then **Add a helper**.
2. System shows a simple form: name or nickname, relationship (picture options: family, staff, friend, other), email (for the invite and backup alerts), and an optional phone number for the **Call** button.
3. User picks a role with picture cards that say what each role means:
   - **Basic:** "Gets a message when you ask for help."
   - **Trusted:** "Also sees the link that worried you and why."
   - **Guardian:** "Can also help set up your app and your level." (only one guardian allowed)
4. User fills in the form and taps **Next**. System validates the fields.
5. System shows the consent screen with plain-language toggles, all **off** by default:
   - "Tell them when I tap Ask my helper". This also covers a **Stop** on the self-reported "I'm about to pay someone" check (UC-04 A5), which is sent as a help request. ThinkFirst cannot see bank or PayNow apps, so there is no separate payment alert.
   - "Tell them when I change my level" (used by UC-04)
   - "Send them a weekly summary (number of checks only, no content)"
6. User turns on the alerts they want. System reads each toggle aloud if voice is on.
7. If the user now has two or more helpers, system asks "Who should we ask first?" and the user drags the photos into order. This sets `priority`, which UC-03 uses for escalation.
8. System shows a summary: "Kak Aini **will** know: when you ask for help (including a Stop on your pay check), the link that worried you. Kak Aini will **never** see: your messages, photos or where you are." User taps **Yes, that's right**.
9. System saves the `Supporter` (status `invited`, `contact_method` email) and `ConsentSetting`, writes an audit entry, and emails an invite link through Gmail SMTP.
10. Supporter opens the link, sees their role and what they have been allowed to receive, and taps **Accept** (Figma 2F).
    - If no ThinkFirst account uses the invite email, system opens the sign-up page (UC-04) with the email filled in and locked. The supporter adds a nickname and a password (UC-04 10d step 6, Figma 2G). Helpers don't set a PIN or answer the level questions.
    - If an account already uses that email, system opens the log-in page instead (A1, Figma 2H).
    - After sign-up or log-in, system sets `supporter_user_id` on the `Supporter` record to that account (BR10).
11. System asks the supporter to tap **Connect Telegram**. This opens the ThinkFirst bot with a one-time code (`t.me/<bot>?start=<code>`) stored as `telegram_link_code` on the supporter's `User` (UC-04). When they press **Start**, Telegram sends the code to `/telegram/webhook`.
12. System saves `telegram_chat_id` on the supporter's `User` (so every person they help uses the same chat, BR11), sets `contact_method` to telegram, sends a test message "You're now Nurul's helper. Alerts will come here.", sets status `active`, and tells the user "Kak Aini is now your helper." (Figma 2I)

## 9. Other CRUD flows

### 9a. Read: view my helpers
1. User opens **My helpers**.
2. System lists each supporter with photo/initial, role, relationship, status, contact method and icons for what they can see.
3. User taps a supporter to see full consent details, the audit log, and **What they see**: a preview of exactly what that supporter's alerts and pages show.

### 9b. Update: change what a helper can see or their role
1. User taps **Change** on a supporter.
2. System shows the role cards and consent toggles with current values.
3. User changes them, and can drag helpers into a new order under **Who should we ask first?** (changes `priority`).
4. User confirms the summary screen.
5. System saves, writes an audit entry, and notifies the supporter on their contact method: "Nurul changed what you get alerts for."

### 9c. Update: pause and resume a helper
1. User taps **Pause**. System confirms with "They won't get any alerts until you turn them back on."
2. Status becomes `paused`; resume reverses it.

### 9d. Delete: remove a helper
1. User taps **Remove**.
2. System confirms: "Remove Brother? He won't get any more alerts."
3. System soft-deletes the supporter (kept in audit log only), and notifies the supporter.

### 9e. Guardian changes the support level (links to UC-04)
1. Guardian opens the user's page and taps **Change level**.
2. If the user is at **Learning**: the system changes the level straight away, logs it with `changed_by = guardian`, and shows the user a picture card "Mum changed your level to Guided" next time they open the app.
3. If the user is at **Guided** or **Independent**: the system sends a suggestion only. The user sees "Mum suggests [level] because [reason]" and chooses **Accept** or **Not now** (UC-04 A3).

### 9f. Read: People I help (supporter home)
1. Supporter logs in on the website (UC-04 log-in page) and opens **People I help** (Figma 2J).
2. System lists every user whose `Supporter` record has this `supporter_user_id` and status `active` or `paused`, with the supporter's role, which alerts they get, and any open help request.
3. Supporter taps **Open request** to go to the UC-03 inbox, or **See details** to see exactly what they are allowed to see. They cannot change their role or consent (E6).

### 9g. Delete: supporter leaves
1. Supporter taps **Leave** next to a user on **People I help**.
2. System confirms: "Stop helping Darren? You won't get his alerts any more."
3. System sets status `removed`, writes an audit entry (`changed_by` supporter) and tells the user kindly: "Ms Tan can't help right now. You can add another helper."

### 9h. Guardian manages helpers (family admin)
1. Guardian logs in, opens **People I help**, picks the user and taps **Manage helpers** (Figma 2L).
2. Guardian can invite a new helper (same form as steps 2 to 8), change a helper's role or consent, pause or remove a helper. A guardian cannot change their own role or consent.
3. If the user is at **Learning**: the change is applied straight away, logged with `changed_by = guardian`, and the user sees a picture card "Mum added Ms Tan as your helper".
4. If the user is at **Guided** or **Independent**: the change is saved in `GuardianActionLog` with status `waiting`. The user sees "Mum wants to add Ms Tan as a helper" with what Ms Tan would and would never see, and taps **Yes**, **No, thank you** or **Talk to Mum** (Figma 2M). Only the user's **Yes** applies it.
5. Every action, including unlock, password reset and delete requests from UC-04 10e, appears in **What Mum changed** (Figma 2N).

## 10. Alternate flows

| ID | At step | Condition | Flow |
| --- | --- | --- | --- |
| A1 | 2 | Supporter already uses ThinkFirst | Supporter's email already has a ThinkFirst account (for example, they already help someone else, or they use ThinkFirst themselves). System still sends the invite. Accept opens the log-in page instead of sign-up, and after log-in the user is added to their People I help list. One account can help up to 10 users |
| A2 | 5 | User turns on no alerts | System allows it and shows "This helper won't get any alerts. You can still call them from the Help button." |
| A3 | 5 | User has a deputy and turns off help request alerts for the deputy | System shows an info note suggesting the user talk to their deputy, since help requests about money (including a pay check Stop) would not reach them. It does not block (to confirm with MINDS) |
| A4 | 10 | Supporter declines the invite | Status set to `declined`; user is told kindly and can invite someone else |
| A5 | 9b | Setup helper or guardian is present | User can tap **Explain this** for a longer picture explanation of each toggle and role |
| A6 | 11 | Supporter does not use Telegram | Supporter taps **Use email instead**; `contact_method` stays email and status becomes `active` |
| A7 | 3 | Learning user is setting up with their guardian beside them | Guardian can fill in the forms on the user's phone; every screen still shows the user what is being chosen, and the user taps the final **Yes, that's right** |

## 11. Exception flows

| ID | At step | Exception | Handling |
| --- | --- | --- | --- |
| E1 | 4 | Invalid phone or email | Highlight the field: "This does not look right" |
| E2 | 1 | Already three active or invited supporters | Disable **Add a helper**; show "You have 3 helpers. Remove one to add another." An invite that is declined or expires frees the place |
| E3 | 9 | Invite email fails to send | Save as `invited`, show "We couldn't send the invite. Try again or show them this code" with a 6-digit code |
| E4 | 10 | Invite link expired (after 7 days) | Supporter sees "This invite has expired. Ask Nurul to send a new one." |
| E5 | 4 | User adds themselves as a supporter | Block with "You can't be your own helper" |
| E6 | Any | Supporter tries to change consent or roles | Not allowed for basic and trusted supporters; return 403. A guardian can only use 9h (Learning: direct; Guided or Independent: request the user approves). A guardian can never change their own role or consent |
| E7 | 3 | User tries to add a second guardian | Block with "You already have a guardian. Change them to trusted first." |
| E8 | Later | Supporter blocks the Telegram bot | Next alert fails (UC-03 E3); system switches `contact_method` to email and tells the user "Kak Aini will get alerts by email now." |
| E9 | 9e | Guardian tries to change the level of a Guided or Independent user directly | Saved as a suggestion only, never applied without the user's choice |
| E10 | 11 | Telegram link code has expired (after 24 hours) or was already used | Bot replies "This link has expired. Open your invite again for a new one." and a new code is made |
| E11 | 7 | Two helpers given the same priority | Not possible: the order is a drag list, so priorities are always 1, 2, 3 |
| E12 | 10 | Supporter opens the invite while logged in with a different email | Show "This invite is for another email" with **Log out and switch** (Figma 2K). The invite is never linked to the wrong account |
| E13 | 10 | Supporter closes the page before finishing sign-up | Status stays `invited`; the same invite link still works until it expires (E4) |

## 12. Business rules

- BR1: Consent is **opt-in**: every alert type starts off.
- BR2: No role can ever see message content, photos, contacts, browsing history or live location. There is no toggle for these.
- BR3: Only the user can create, change, pause or remove consent and roles, except the guardian acting as family admin (9h): directly for a Learning user, and only with the user's yes for a Guided or Independent user. Supporters can only accept, decline or leave (9g). A guardian may fill in forms during setup with the user present, but the user confirms.
- BR4: Maximum three supporters who are active, paused or invited, and at most one guardian. One helper account can help at most 10 users (A1).
- BR5: Every consent or role change is logged with who, what and when, and the log is readable by the user.
- BR6: Supporters are not online 24/7, so every active supporter must have a working contact method: a linked Telegram chat or a verified email.
- BR7: A guardian can change the support level without asking first only when the user is at Learning. For Guided and Independent users it is a suggestion the user accepts or declines.
- BR8: Transparency: the user can always see exactly what each supporter, including the guardian, sees.
- BR9: Admins (the team running the site) update the scam rules and see anonymous stats only, never any individual's data. They cannot view, lock, unlock or manage accounts.
- BR10: Every supporter has their own ThinkFirst account (email and password, made with the UC-04 sign-up page). A Supporter record only becomes active once supporter_user_id is set. The account is linked to each user through a separate Supporter record, with its own role and consent.
- BR11: A supporter's Telegram chat is linked to their account, so alerts from everyone they help arrive in one chat, and they can answer either in the bot or on the website.
- BR12: The guardian manages the account, not the person. A guardian never sees the user's checks, messages, emails or location, and gets only the alert types the user consented to. Like a trusted supporter, they see the flagged link and reason only inside a help request (UC-01 BR2, UC-03 BR10).
- BR13: Every guardian action (add, pause or remove a helper, change consent, unlock, password reset, delete request) is written to `GuardianActionLog` and shown to the user under **What Mum changed**, next to **What Mum sees**. No guardian change is hidden from the user.

## 13. Who can see and do what (access levels)

There are three supporter roles plus the user and the admin. Guardian is a supporter role, not a separate kind of account.

| What | PWID user | Basic supporter | Trusted supporter | Guardian | Admin (site team) |
| --- | --- | --- | --- | --- | --- |
| Get help alerts on Telegram or email | n/a | Yes, if consented | Yes, if consented | Yes, if consented | No |
| See name, time and reason picture of a help request | Yes | Yes | Yes | Yes | No |
| See the flagged link and why it was flagged | Yes | No | Yes | Yes | No |
| See the full message or voice note | Yes | Only if user attached it | Only if user attached it | Only if user attached it | No |
| See private messages, photos, contacts, location | Own only | Never | Never | Never | Never |
| Weekly summary (counts only) | Yes | If consented | If consented | If consented | No |
| Acknowledge and close help requests (in the Telegram bot, or on the website after logging in) | n/a | Yes | Yes | Yes | No |
| Log in and see People I help | n/a | Yes | Yes | Yes | No |
| Help set up the account | Yes | No | No | Yes, with the user present | No |
| Change support level | Yes | Suggest only | Suggest only | Learning user: change directly. Guided or Independent: suggest only | No |
| Add, remove, pause supporters, change consent and roles | Yes | No | No | Learning user: yes, directly. Guided or Independent: asks, the user approves (9h) | No |
| Unlock the account or send a password reset link to the user's email | Yes (own) | No | No | Yes (UC-04 10e) | No |
| Start deleting the account | Yes | No | No | Learning: yes, with the user present. Guided or Independent: asks, the user confirms (UC-04 10e) | No |
| See every change the guardian made (What Mum changed) | Yes | No | No | Own changes | No |
| See what each supporter sees | Yes | Own view only | Own view only | Own view only | No |
| Manage scam rules and pictures | No | No | No | No | Yes |
| See anonymous usage stats | No | No | No | No | Yes |

## 14. Data

**Supporter**

| Field | Type | Notes |
| --- | --- | --- |
| id | int, PK | |
| user_id | int, FK → User | The PWID |
| supporter_user_id | int, FK → User, nullable | The supporter's own ThinkFirst account. Set when they sign up or log in to accept. Must be set before status becomes active (BR10) |
| display_name | varchar(40) | |
| relationship | enum | family, staff, friend, other |
| role | enum | basic, trusted, guardian. Default basic; max one guardian per user |
| email | varchar(100) | Invites and backup alerts |
| phone | varchar(20), nullable | Only for the Call button; no SMS is sent |
| contact_method | enum | telegram, email. Telegram uses `telegram_chat_id` on the supporter's `User` (UC-04), set when they press Start in the bot |
| status | enum | invited, active, paused, declined, removed |
| priority | int | 1 = contact first. Set by the "Who should we ask first?" step; unique per user |
| invite_token / invite_expires_at | varchar / datetime | |
| created_at / updated_at | datetime | |

**ConsentSetting**

| Field | Type | Notes |
| --- | --- | --- |
| id | int, PK | |
| supporter_id | int, FK → Supporter | One-to-one |
| alert_help_request | bool | Default false |
| alert_level_change | bool | Default false. Used by UC-04 10b |
| weekly_summary | bool | Default false |
| updated_at | datetime | |

**ConsentAudit**: id, supporter_id, changed_by, field (including role), old_value, new_value, changed_at.

**GuardianActionLog**: id, user_id, guardian_supporter_id, action (add_helper, remove_helper, pause_helper, change_consent, unlock, password_reset, delete_request), target_supporter_id (nullable), status (applied, waiting, approved, declined), created_at, decided_at. Read by the user's **What Mum changed** page.

## 14a. Python classes

| Class | Kind | What it does |
| --- | --- | --- |
| `Supporter` | Model class (SQLite table) | One helper for one user (section 14). Methods: `accept(user)` (sets `supporter_user_id`, BR10), `pause()`, `resume()`, `remove(by)` and `leave()` (9g). Each change writes a `ConsentAudit` row |
| `ConsentSetting` | Model class | The alert toggles for one supporter. Method `allows(alert_type)` is what UC-03 and UC-04 call before sending an alert (BR1) |
| `Invite` | Plain class | Makes and checks the invite token and its 7-day expiry (E4), and the one-time Telegram code (E10) |
| `RolePolicy` | Plain class | Answers "can this role see or do X?" from the access table in section 13, so every page and alert uses the same rules |
| `GuardianAction` | Model class (`GuardianActionLog`) | One guardian change. `apply()` runs it straight away for a Learning user; otherwise it waits until the user calls `approve()` or `decline()` (9h, BR13) |

## 15. Flask routes

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/supporters` | List my helpers |
| GET/POST | `/supporters/new` | Add a helper (details and role step) |
| GET/POST | `/supporters/<id>/consent` | Set or change consent and role |
| GET | `/supporters/<id>/preview` | "What they see" view for the user |
| POST | `/supporters/<id>/pause` and `/resume` | Pause or resume |
| POST | `/supporters/<id>/delete` | Remove |
| GET/POST | `/invite/<token>` | Supporter accepts or declines. Accept goes to `/register?invite=<token>` (new helper account, UC-04 10d step 6) or `/login?invite=<token>` (existing account) |
| GET | `/helping` | Supporter's People I help page (9f) |
| POST | `/helping/<supporter_id>/leave` | Supporter leaves (9g) |
| GET | `/invite/<token>/telegram` | Shows the Connect Telegram link with the one-time code |
| POST | `/telegram/webhook` | Shared with UC-03: receives /start codes to link a chat |
| GET/POST | `/guardian/<user_id>/level` | Guardian changes (Learning) or suggests (others) a level |
| GET/POST | `/guardian/<user_id>/helpers` | Guardian manages helpers (9h) |
| GET | `/me/guardian-log` | What Mum changed |
| POST | `/me/guardian-requests/<id>/approve` and `/decline` | User answers a guardian request |

## 16. User journey (Nurul, Guided)

| Stage | Nurul does | Nurul thinks / feels | ThinkFirst does | Opportunity |
| --- | --- | --- | --- | --- |
| 1. Start setup | Opens My helpers with hostel staff beside her | Unsure, worried brother will "spy" | Shows "You choose who helps and what they see" | Lead with control, not monitoring |
| 2. Add helper | Picks staff picture, types "Kak Aini", picks Trusted | Comfortable | Explains each role with a picture card | Roles in pictures avoid jargon |
| 3. Choose consent | Turns on help alerts and a weekly summary for Kak Aini only | Feels respected | Reads each toggle aloud; shows the "will never see" list | The "never" list builds trust |
| 4. Confirm | Taps "Yes, that's right" | Confident | Emails invite; Kak Aini makes her helper account and links Telegram | Alerts reach helpers who are not online |
| 5. Change later | Pauses brother after an argument | In control, not guilty | Pauses alerts, notifies brother neutrally | Easy pause instead of delete keeps relationships repairable |
| Alt: Helper says no (A4) | Sees that her brother declined the invite | A little hurt | Tells her kindly and offers "Invite someone else" | Neutral wording avoids blame on either side |
| Alt: Telegram stops working (E8) | Nothing | Unaware | Switches Kak Aini to email and tells Nurul | Alerts still reach a helper without Nurul fixing anything |

## 17. Structured AI prompt version

```text
ROLE: You are helping build a Flask web app called ThinkFirst for persons with intellectual disabilities (PWIDs) in Singapore.
FEATURE: UC-02 Trusted supporters, roles and consent (CRUD on Supporter and ConsentSetting, plus ConsentAudit log).
USER: Nurul, 31, support level "Guided". Prefers voice and pictures; values privacy, especially from her brother.
GOAL: Add up to 3 helpers, give each a role (basic, trusted, guardian), choose which alerts each gets, link their Telegram, and change, pause or remove consent any time.
ROLES:
- basic: help alerts only (name, time, reason, call link).
- trusted: also sees the flagged link and the reason.
- guardian (max 1): family admin for this user. Sets up the account, invites, pauses or removes helpers, unlocks the account, sends a password reset link, starts a delete. Learning: applies directly. Guided or Independent: the user approves. Never sees checks, messages, emails, links or location. Every action is logged in GuardianActionLog and shown to the user.
- admin (site team): anonymous stats and scam rules only; cannot view or manage accounts.
CONSTRAINTS:
- All alert types default to OFF (opt-in): help request (which also covers a Stop on the self-reported pay check, UC-04 A5), level change, weekly summary. There is no payment alert: ThinkFirst cannot see bank or PayNow apps. There is no app-install alert (a website cannot see installed apps).
- With 2+ helpers, the user sets the order ("Who should we ask first?"), stored as priority 1-3 and used by UC-03 escalation.
- No role ever sees messages, photos, contacts, browsing or live location.
- Only the PWID can change consent and roles; the PWID can always preview what each supporter sees.
- Max 3 helpers (active, paused or invited) and one guardian; invite links expire after 7 days. One helper account can help up to 10 users.
- Each active helper needs a contact method: Telegram (bot /start with one-time code) or email (Gmail SMTP). No SMS.
- Every consent or role change is logged and visible to the PWID.
- The guardian sees the flagged link and reason inside a help request, like trusted; never checks, messages, emails or location.
- Every helper has their own ThinkFirst account (short UC-04 sign-up: nickname, locked invite email, password; no PIN). Accept on the invite goes to sign-up, or log-in if the email already has an account, then sets supporter_user_id. One account can help several users; helpers see them on People I help and can answer in the bot or on the website.
DATA MODEL: Supporter(id, user_id, supporter_user_id, display_name, relationship, role, email, phone, contact_method, status, priority, invite_token, invite_expires_at, created_at, updated_at); ConsentSetting(id, supporter_id, alert_help_request, alert_level_change, weekly_summary, updated_at); ConsentAudit(id, supporter_id, changed_by, field, old_value, new_value, changed_at); GuardianActionLog(id, user_id, guardian_supporter_id, action, target_supporter_id, status, created_at, decided_at). The helper's telegram_chat_id is on User (UC-04).
ROUTES: GET /supporters, GET|POST /supporters/new, GET|POST /supporters/<id>/consent, GET /supporters/<id>/preview, POST /supporters/<id>/pause, POST /supporters/<id>/resume, POST /supporters/<id>/delete, GET|POST /invite/<token>, GET /invite/<token>/telegram, GET /helping, POST /helping/<supporter_id>/leave, POST /telegram/webhook, GET|POST /guardian/<user_id>/level, GET|POST /guardian/<user_id>/helpers, GET /me/guardian-log, POST /me/guardian-requests/<id>/approve, POST /me/guardian-requests/<id>/decline.
FLOWS: Follow main flow 1-12, 9a-9h, alternate flows A1-A7 and exception flows E1-E13 from this document.
OUTPUT WANTED: Low-fidelity mobile wireframes (390 x 844), one screen per step, labelled 2A, 2B, and so on: (1) My helpers list with role, status and contact icons; (2) Add a helper form with relationship pictures; (3) role picture cards (basic, trusted, guardian); (4) consent toggles, all off; (5) "Who should we ask first?" drag order; (6) summary with "will know" and "will never see" lists; (7) supporter's invite page with Accept / Decline; (8) Connect Telegram page and the bot's welcome message; (9) helper detail with audit log and "What they see" preview; (10) Change, Pause and Remove confirmations; (11) guardian Change level screen for a Learning and a Guided user; (12) error screens for E1, E2, E4, E7 and E10; (13) the helper's sign-up and log-in from an invite, and the wrong-account screen (E12); (14) People I help with Leave; (15) the guardian's Manage helpers page; (16) the user's "Mum wants to add Ms Tan" approval card; (17) What Mum changed. Use pictures for every role and toggle, plain words, and large tap targets. After the screens, list which step or flow ID each screen covers.
```

## 18. Open questions for MINDS (15 Jan)

- Who should decide settings for clients with a court-appointed deputy?
- Should hostel staff be allowed as supporters, and does MINDS have a policy on this?
- Is it right that a guardian can change the level of a Learning client without asking first?
- Should a client be able to remove their guardian without anyone else being told?

## 19. Figma screen map (Feature 2)

| Screen | Shows | Covers |
| --- | --- | --- |
| 2A | My trusted supporters: each helper's priority, role, what they can see, Edit, Pause, Remove, and a link to What Mum changed | 9a |
| 2A-paused | My trusted supporters with one helper paused and a Resume button | 9c |
| 2B | Add a supporter: name, relationship, type, phone or email, and the three alert switches (all off) | Main flow 1 to 6, BR1 |
| 2E | "What kind of supporter?" pop-up: Basic, Trusted, Guardian | Main flow 3, A5 |
| 2B2 | Who should we ask first? (drag to set the order) | Main flow 7, 9b step 3, E11 |
| 2B3 | Yes, that's right: what the helper will know and will never see | Main flow 8, BR2 |
| 2O | Helper limit errors: three helpers already, second guardian | E2, E7 |
| 2C | Edit supporter: role, what they will and won't see, alert switches | 9b |
| 2D | Remove supporter pop-up | 9d |
| 2F | Invite: accept to help, with what the helper will know and never see | Main flow 10, A4 |
| 2G | Sign up as a helper (email filled in and locked) | Main flow 10 (no account) |
| 2H | Log in to accept | Main flow 10, A1 |
| 2K | Wrong account pop-up: Log out and switch | E12 |
| 2I | Connect Telegram, or Use email instead | Main flow 11 and 12, A6 |
| 2J | People I help (helper home): Open request, Manage helpers, Leave | 9f, 9g |
| 2L | Guardian: manage helpers (invite, change, pause, remove) | 9h steps 1 to 3, E6 |
| 2M | The user approves Mum's change: Yes, No thank you, Talk to Mum | 9h step 4 |
| 2N | What Mum changed (activity log) | 9h step 5, BR13 |

> The Figma screens use Darren, Siew Ling (Mum) and Ms Tan, while this use case's persona is Nurul with her helper Kak Aini. The flows are the same; only the names differ.
