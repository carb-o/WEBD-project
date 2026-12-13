# AI Collaboration Record: Jovan, UseCase_Jovan.md (UC-01)

| Field | Your answer |
| --- | --- |
| Student name | Jovan |
| Admin number | 251111K |
| Feature / use case | UC-01 Check a link or message before acting (link and message safety check) |
| Submission file | UseCase_Jovan.md |
| Date range of AI use | 3 Dec 2026 to 13 Dec 2026 |

## 1. AI tools used

| Tool (name and version/model) | Access method (web, app, IDE) | What I used it for | Dates used |
| --- | --- | --- | --- |
| Claude (Anthropic). The latest session runs Claude Opus 5.5; the model for the earlier sessions isn't recorded in the project, so confirm it. | Web: a claude.ai project ("Dell Innovate Dash") with a coordinator chat and separate work threads | Reading the problem statement and project guide, user research and personas, drafting UC-01 and revising it (v0.1 to v0.4), finding logical gaps, Week 9 rubric checks, business needs, checking the design against the project guide, keeping bot users in the Telegram chat, a gap check across the use case, Figma and this log, and the shared log-in (later moved to Feature 4) | 3, 6, 8, 9, 10 and 13 Dec 2026 |
| Figma, edited by Claude through the Figma connector (no Figma AI features used, as far as the project shows) | Web: Figma file "ThinkFirst – Web App Wireframes (Flask)" | Generating the Feature 1 (safety check) wireframes and the user journey map for Darren, then revising them (in-chat bot screens 1N to 1T on 10 Dec; prototype links, wording fixes and new screens on 13 Dec) | 3, 10 and 13 Dec 2026 |
| Google Docs, edited by Claude through the Google Docs connector | Web: team doc "ThinkFirst Use Cases" | Copying UC-01 into the Member 1 tab and keeping it in sync, adding the journey map and business needs tabs | 3, 8, 9, 10 Dec 2026 |

## 2. Section-by-section AI involvement

Suggested values, based on the project history. Every section of UC-01 started as an AI draft, and the later revisions were also written by the AI, following feedback that you brought in from your lecturer and teacher or questions you asked. If you reword a section yourself before submitting, change its row to "Assisted" and say what you changed.

| Use case section | AI involvement | Tool | What I changed, and why |
| --- | --- | --- | --- |
| Goal | Generated then edited | Claude | v0.1 was "paste a link and check it". On 3 Dec it became "check without typing" plus background monitoring, because my lecturer said PWIDs won't use a text box and my teacher wanted active monitoring through APIs. On 10 Dec it gained "if the user starts in the Telegram bot, everything happens in that same chat" (teacher feedback). |
| Actors and stakeholders | Generated then edited | Claude | Added Telegram Bot API, Gmail API, Tesseract OCR, Google Safe Browsing, VirusTotal and APScheduler on 3 Dec (teacher feedback). More actors were added on 9 Dec, when the rubric review found some missing, along with the admin scam rules flow. Lecturer and teacher feedback are listed as stakeholders. |
| Scenario | Generated then edited | Claude | Darren came from the AI's persona research. On 3 Dec I chose to use Darren and Siew Ling in the wireframes too, instead of the placeholders Alex and Mum. On 9 Dec the scenario was changed to start on WhatsApp and to use the Tell me why button. |
| Pre/postconditions | Generated then edited | Claude | Telegram linking and Gmail consent preconditions added with the 3 Dec redesign. Missing preconditions added on 9 Dec in the rubric review. |
| Main flow | Generated then edited | Claude | Rewritten on 3 Dec into flow A (forward to the Telegram bot) and flow B (Gmail scan), replacing the text box. On 9 Dec the 5-second pause was added to the bot and Guided users got Tell me why. On 10 Dec step 8 got Mark as safe, and 11a to 11c (history, rename, delete) were made to work inside the bot chat. On 13 Dec the shared log-in flow 11f was added. Later on 13 Dec I chose to let Feature 4 own log-in, so 11f was moved out to UC-04. |
| Alternate flows | Generated then edited | Claude | A4 (continue anyway) uses a 5-second pause for Guided users. I picked 5 seconds on 3 Dec when the AI pointed out the old wireframe used 10. A6 covers text-only scams. On 13 Dec A3 was changed so Ask my helper opens Feature 3's screen 3O on the website and 1O in the bot. |
| Exception flows | Generated then edited | Claude | E7 now says Gmail tokens expire every 7 days in Google's Testing mode (found in the 6 Dec gap review, applied 9 Dec). E9 and E10 added on 9 Dec. E11 (wrong password or PIN) and E12 (lock after 5 tries) added on 13 Dec for the shared log-in, then moved to Feature 4 later that day at my choice. |
| Business rules | Generated then edited | Claude | BR2 follows the guardian and supporter access decision of 3 Dec. BR3 is the 5-second pause. BR8 keeps everything on free tiers (I asked whether it could be built for free) and marks Gmail scanning as a stretch feature. BR11 (bot users stay in the chat) added on 10 Dec. BR12 (hashed passwords and PINs, lockout) added on 13 Dec, then moved to Feature 4 later that day at my choice. |
| Data model | Generated then edited | Claude | The source field (telegram, gmail, screenshot, manual) and the monitoring fields (flagged_later, last_rechecked_at) were added on 3 Dec with the redesign. GmailConnection and UrlCache added at the same time. The shared `User` table was added on 13 Dec, because Feature 4 lists it as owned by UC-01. Later that day I chose to let Feature 4 own it, so it was moved to UC-04. |
| Flask routes | Generated then edited | Claude | Telegram webhook, screenshot and Gmail routes added on 3 Dec. Two admin rule routes added on 9 Dec. `/login`, `/login/pin` and `/forgot-password` added on 13 Dec, then moved to Feature 4 later that day at my choice. |
| User journey | Generated then edited | Claude (text) and Figma via Claude (map) | Journey map built on 3 Dec. Stage 2 changed from pasting to forwarding to the bot. Two alternate rows (Looks safe, Continue anyway) added on 9 Dec. |
| Structured AI prompt | Generated then edited | Claude | OUTPUT WANTED was filled in with a numbered list of screens on 9 Dec, because the rubric wants the use case usable as a structured AI prompt. |

## 3. Prompt log

These are my own messages, quoted exactly as I typed them. For the bigger tasks, the project's coordinating Claude turned my message into detailed instructions for a separate work thread. Those instructions were written by the AI, so only my message is quoted here.

### Prompt 1

- **Date:** 3 Dec 2026
- **Tool:** Claude (claude.ai project)
- **Prompt (verbatim, Jovan's own message):**

  ```text
  take a look at this problem statment document give me pointers on what to do
  [follow-ups]
  what are the 2 or 3 criteria
  do u think this 3 criteria blends well?
  so which criterias i should select that can co exist together
  ```

- **Summary of AI output:** Explained the five criteria in the Dell Innovate Dash problem statement and recommended criteria 1 to 4 (protective friction, simple risk explanations, easy help requests, privacy). It proposed a split of the work across our 4 members.
- **Decision:** Accepted
- **Reason for decision:** Friction and simple reasons fit PWIDs best. Five criteria was too much for one team.
- **What I did next:** Moved on to user research. Friction and simple explanations became the core of UC-01 (the Stop result and its one-line reason).

### Prompt 2

- **Date:** 3 Dec 2026
- **Tool:** Claude (claude.ai project, research thread)
- **Prompt (verbatim, Jovan's own message):**

  ```text
  sure, when you create a list of questions make sure u have the mock up answer as i want to see whats the end product
  ```

- **Summary of AI output:** A cited research doc on Singapore scams, four PWID personas (Darren, 19, Guided became the UC-01 persona) plus a caregiver, and 18 questions for the MINDS session, each with a mock answer marked as made up. The AI said it could not find Singapore statistics on scam victims with a disability.
- **Decision:** Accepted, with the mock answers treated as placeholders
- **Reason for decision:** The mock answers were made up, so the real answers have to come from MINDS on 15 Jan.
- **What I did next:** Used Darren as the UC-01 persona. UC-01 section 19 lists the open questions for the MINDS session on 15 Jan.

### Prompt 3

- **Date:** 3 Dec 2026
- **Tool:** Claude (claude.ai project)
- **Prompt (verbatim, Jovan's own message):**

  ```text
  o ya can u give it a better name
  ```

- **Summary of AI output:** Suggested names including SafeStep (its top pick), StopCheck and BuddyGuard.
- **Decision:** Rejected. I chose my own name, ThinkFirst.
- **Reason for decision:** ThinkFirst says what the user should do: think before acting.
- **What I did next:** The AI renamed the product from Pause Buddy to ThinkFirst across the research doc and the Figma files.

### Prompt 4

- **Date:** 3 Dec 2026
- **Tool:** Claude, then Figma and Google Docs through Claude's connectors
- **Prompt (verbatim, Jovan's own message):**

  ```text
  take a look at this project guide book see if it alligns with what we have now
  ```

- **Summary of AI output:** Said the idea fitted the guide but the format did not: the guide requires a Python Flask web app with Jinja2 and SQLite. It built a new Figma file of web wireframes with one section per feature (Feature 1 is the safety check: paste a message, pause screen, history with view, edit and delete), and drafted the four use cases, including UC-01 v0.1, plus the AI log template.
- **Decision:** Accepted. I moved to the web app version.
- **Reason for decision:** The guide requires a Flask web app with CRUD.
- **What I did next:** Asked for the use cases in a shared Google Doc, one tab per member, so the team could work from it.

### Prompt 5

- **Date:** 3 Dec 2026
- **Tool:** Figma through Claude
- **Prompt (verbatim, Jovan's own message):**

  ```text
  create a user journey map in figma
  [follow-up]
  5 second, sure
  ```

- **Summary of AI output:** A journey map for Darren across 6 stages, with an emotion curve, pain points, touchpoints, a supporter lane for Siew Ling and three alternate paths linked to UC-01 A2 and A4. The AI flagged two inconsistencies: UC-01 said 5 seconds for the Guided pause but the old wireframes used a 10-second countdown, and the wireframes used the names Alex and Mum.
- **Decision:** Modified. I set the pause to 5 seconds and the names to Darren and Siew Ling.
- **Reason for decision:** 10 seconds feels like a punishment. 5 is enough to break the rush for a Guided user.
- **What I did next:** The AI applied 5 seconds and the new names to the wireframes and the map.

### Prompt 6

- **Date:** 3 Dec 2026
- **Tool:** Claude (claude.ai project)
- **Prompt (verbatim, Jovan's own message):**

  ```text
  i consulted my teacher, he say that we need to have active monitoring where he say we might require a use of apis, and he also state that without this api the entire project might just halt after this first round of grading which is week 9. he also stated about how does a trusted supports get notified as they wont be always 24/7 on the webite
  [follow-up]
  so if im doing this as a project and try to create this product, is there a way to do it free?
  ```

- **Summary of AI output:** Proposed Google Safe Browsing and the VirusTotal free tier to check links, APScheduler to re-check saved links in the background, and Telegram (with email backup) for alerts. It gave a stack that costs nothing for a school project.
- **Decision:** Accepted
- **Reason for decision:** The APIs are free and keep the project going after Week 9 on a $0 budget.
- **What I did next:** UC-01 gained Safe Browsing, VirusTotal, a 24-hour cache, background re-checks every 6 hours and the "now known as a trick" alert (section 11d). The Figma Feature 1 section got a monitoring diagram and a "Heads up" screen.

### Prompt 7

- **Date:** 3 Dec 2026
- **Tool:** Claude (claude.ai project)
- **Prompt (verbatim, Jovan's own message):**

  ```text
  cant the admin be the parent or guardian?
  [follow-ups]
  do u think adding a guardian will improve my work or make it more complicated
  sure go ahead
  ```

- **Summary of AI output:** Advised against making the parent the admin, because an admin could read everything and that is the surveillance the brief warns about. It suggested Guardian as a type of supporter instead (basic, trusted or guardian), with limited access.
- **Decision:** Modified. My idea of a parent-admin was dropped, and I accepted the guardian as a supporter type.
- **Reason for decision:** A parent-admin who sees everything is the surveillance the brief warns against.
- **What I did next:** UC-01 BR2 now says basic supporters never see a check, and trusted supporters and guardians see only the flagged link and reason inside a help request.

### Prompt 8

- **Date:** 3 Dec 2026
- **Tool:** Claude, Figma through Claude
- **Prompt (verbatim, Jovan's own message):**

  ```text
  my lecturer also stated what PWID people will not like use text box and check
  [follow-up]
  sure
  ```

- **Summary of AI output:** Redesigned UC-01 so checking comes to the user: forward a message to the ThinkFirst Telegram bot, opt-in Gmail scanning, a screenshot read by Tesseract OCR, and one big Check button that reads the clipboard. The text box stayed only as a fallback. A source field was added to SafetyCheck. In Figma, Feature 1 was rebuilt: new Check page (1A), Telegram bot screens (1I to 1K), Gmail consent and warning screens (1L to 1M), and source labels in My checks.
- **Decision:** Accepted. This replaced the AI's v0.1 design, which had a text box as the main way in.
- **Reason for decision:** My lecturer said PWIDs won't use text boxes, and Darren already forwards messages.
- **What I did next:** UC-01 v0.2. The journey map's stage 2 changed from pasting to forwarding.

### Prompt 9

- **Date:** 6 Dec 2026
- **Tool:** Claude (claude.ai project, gap review thread)
- **Prompt (verbatim, Jovan's own message):**

  ```text
  check for any logical gap like, "how does it know that the message is suspicious" "how does your active monitoring works for email"
  ```

- **Summary of AI output:** A gap review. For UC-01 it found: the detection rules in A5 to A7 aren't defined (it drafted a scoring table with domain age, brand lookalikes and sender checks); blocklists miss brand-new links and link-free scams; short links should be expanded before checking; Gmail Testing-mode tokens expire after 7 days; pauses only work inside ThinkFirst, not in WhatsApp; keywords and OCR are English only; and a green "Safe" result sounds like a promise.
- **Decision:** Partly applied (9 Dec): the 7-day Gmail expiry (E7), Gmail as a stretch feature (BR8). Not applied yet: the scoring table, domain age, short-link expansion, sender checks, other languages and renaming "Safe".
- **Reason for decision:** I applied the Gmail fixes straight away because the 7-day token expiry would break the scan in a live demo. Renaming "Safe" to "No known problems found" came later, on 10 Dec. I'll add the scoring table and short-link expansion next, because without them I can't explain how a message becomes Stop. Domain age, sender checks and other languages are out of scope for Week 9, since they need extra APIs or translation and the core check has to work first.
- **What I did next:** Asked on 8 Dec for the gap review fixes to be applied (only UC-04 was done that day). UC-01 got its fixes in the 9 Dec rubric revision.

### Prompt 10

- **Date:** 9 Dec 2026
- **Tool:** Claude (claude.ai project, rubric thread)
- **Prompt (verbatim, Jovan's own message):**

  ```text
  Read the rubrics for me
  [follow-ups]
  Sure
  Try to make it a A and tell me how to make it a A
  ```

- **Summary of AI output:** Graded each Week 9 criterion: use cases around a B, prototype around a D to C, mainly because the AI logs were blank and the files still said "starting draft". It then revised UC-01 to v0.4: scenario starts on WhatsApp, Tell me why button, 5-second pause in the bot, admin scam rules flow (11e), E9 and E10, two admin routes, two alternate journey rows and OUTPUT WANTED filled in.
- **Decision:** Accepted
- **Reason for decision:** The grade showed what was weak, so fixing it raised the mark.
- **What I did next:** Asked for the Google Doc to be updated so the team could follow ("Is it better for me to update the google doc so my team can understand what im doing", then "Ok update"). The Member 1 tab now has a "Changes on 9 Dec" note.

### Prompt 11

- **Date:** 10 Dec 2026
- **Tool:** Claude (claude.ai project)
- **Prompt (verbatim, Jovan's own message):**

  ```text
  im looking at the business needs, how will the Add a pause before they pay works
  [follow-up]
  but if they never copy and check the information how will it be a pause
  ```

- **Summary of AI output:** First it explained the Stop pause by support level. When I pushed back, it agreed that the pause never appears if the user never checks, so business need 2 overclaimed. It rewrote need 2 as "Build a check-first habit, with a safety net" and added a line that ThinkFirst can't see or stop bank or PayNow payments.
- **Decision:** Rejected the original claim. I spotted the flaw myself, and the AI's rewrite was accepted.
- **Reason for decision:** A pause after a check can't protect someone who never checks.
- **What I did next:** The Business needs tab was updated. This also changes how I explain UC-01: it builds a habit and adds safety nets where it can see, rather than blocking every risky tap.

### Prompt 12

- **Date:** 10 Dec 2026
- **Tool:** Claude (claude.ai project)
- **Prompt (verbatim, Jovan's own message):**

  ```text
  how does the website scan links on messages?
  [follow-ups]
  can i create a whatsapp bot for free?
  should i remove the whatsapp part?
  in my document is there anything about a whatsapp bot?
  is the gmail check redundant? cause it runs out after 7 days, so it wont be that feasible, right?
  ```

- **Summary of AI output:** Explained that ThinkFirst can't read WhatsApp or SMS by itself: the user brings the message to it. A WhatsApp bot is possible through Meta's Cloud API but needs business setup, so it advised keeping WhatsApp only as where scams arrive. It said UC-01's open question "WhatsApp has no free bot option for us" isn't quite right. On Gmail, it advised keeping the scan as a stretch feature, since it is the only check that runs without the user doing anything.
- **Decision:** Modified
- **Reason for decision:** Gmail tokens expire weekly, so it stays a stretch feature.
- **What I did next:** On 13 Dec the WhatsApp line in UC-01 section 19 was reworded (evaluation row 7).

### Prompt 13

- **Date:** 10 Dec 2026
- **Tool:** Claude (claude.ai project)
- **Prompt (verbatim, Jovan's own message):**

  ```text
  so like how does it check if its a scam or not
  [follow-up]
  does it follow my project guide
  ```

- **Summary of AI output:** Explained the two steps (rules plus Safe Browsing and VirusTotal, then Stop, Be careful or Safe). Checked ThinkFirst against the project guide: it meets the problem statement, CRUD per member, Flask/Jinja2/SQLite and validation, but Python classes aren't planned yet (it suggested a Checker base class with keyword, Safe Browsing and VirusTotal subclasses), the files must be named after each student, VirusTotal's free key allows about 4 lookups a minute, and the Telegram webhook needs a public URL.
- **Decision:** Accepted
- **Reason for decision:** It confirmed the design meets the guide, but classes and the file rename are still to do.
- **What I did next:** 13 Dec: asked the AI to draft the classes from this suggestion (UC-01 section 16a, evaluation row 10), and the file was renamed to UseCase_Jovan.md.

### Prompt 14

- **Date:** 10 Dec 2026
- **Tool:** Figma through Claude
- **Prompt (verbatim, Jovan's own message):**

  ```text
  before making changes tell me what you going to do
  [follow-up]
  ok add the changes
  ```

- **Summary of AI output:** Listed its plan before editing. It fixed the persona card borders and updated the map picture in the doc, and proposed five wording changes to Darren's path for approval, such as "Looks safe" becoming "No known problems found" and labelling "Open anyway" as a nudge, not a block.
- **Decision:** Accepted. I replied "jounry map for darren is also a yes" on 10 Dec.
- **Reason for decision:** "No known problems found" is honest when a new scam link isn't on any list yet.
- **What I did next:** UC-01 changed "This looks OK" to "No known problems found" on 10 Dec. The Feature 1 screens were brought in line on 13 Dec (Prompt 17).

### Prompt 15

- **Date:** 10 Dec 2026
- **Tool:** Claude, then Figma and Google Docs through Claude's connectors
- **Prompt (verbatim, Jovan's own message):**

  ```text
  my teacher said, its better to like if the user is already using the telegram bot, its more convienent for them to stay on the same chat instead of moving to the website
  ```

- **Summary of AI output:** Agreed the bot could give the whole answer in the chat, because the Flask server already does the checking. It updated UC-01 to v0.5: the bot shows the verdict and reasons with inline buttons (Tell me why, Ask my helper, Mark as safe), /history, rename and delete work in the chat, and new rule BR11 says the bot never sends the user to the website to finish a task. It added 7 Figma bot screens (1N to 1T) and moved stages 4 to 6 of Darren's journey map into the chat. The website stays for setup, Gmail, the full history and admin rules.
- **Decision:** Accepted
- **Reason for decision:** switching from Telegram to a website halfway through confuses a PWID and they can lose the warning, so the whole check stays in the chat.
- **What I did next:** The 13 Dec gap check (Prompt 17) found that some older bot screens still linked to website pages, so those links were fixed.

### Prompt 16

- **Date:** 10 Dec 2026
- **Tool:** Claude (claude.ai project)
- **Prompt (verbatim, Jovan's own message):**

  ```text
  and also my teacher said, if im using the google api gmail checker, does it look at past emails like 30d ago 1 yr ago
  [follow-up]
  no i think it should only check new emails
  ```

- **Summary of AI output:** Said the scan only checks emails that arrive after Gmail is connected (`last_history_id`), and suggested an optional one-time "Check my last 30 days" scan, off by default.
- **Decision:** Rejected. I kept it to new emails only.
- **Reason for decision:** privacy, VirusTotal's 4-a-minute limit, and old scams were probably already acted on.
- **What I did next:** Nothing changed. BR6 already covers it: Gmail access is opt-in and read-only, and safe emails are not stored.

### Prompt 17

- **Date:** 13 Dec 2026
- **Tool:** Claude, then Figma through Claude
- **Prompt (verbatim, Jovan's own message):**

  ```text
  ok check feature 1 what is missing
  [follow-up]
  Ai log, Flow, screens update login
  ```

- **Summary of AI output:** Checked UC-01, the Feature 1 Figma screens and this log for gaps. It found four problems. The newer bot screens (1N to 1T) weren't linked, and older bot screens sent users to the website, against BR11. Some screens used old wording or didn't match UC-01, and the Gmail screens promised something read-only access can't do. Several screens were missing, including the 5-second pause, the Safe and Be careful results, and the error screens. UC-01 also had no log-in, although Feature 4 says UC-01 owns it. It then added a shared log-in section (UC-01 v0.6), fixed and linked the screens, added the missing ones and updated this log. Later on 13 Dec I chose to let Feature 4 own log-in instead, so the log-in section, the User table and the log-in routes were moved out of UC-01 to UC-04.
- **Decision:** Accepted
- **Reason for decision:** the gap check found broken links and screens that didn't match the use case.
- **What I did next:** click through the prototype myself

## 4. Evaluation of AI output

| # | Section | AI said / produced | Problem found | How I verified | Action taken |
| --- | --- | --- | --- | --- | --- |
| 1 | Main flow (v0.1) | Text box as the main way to check a link | Unsuitable for PWIDs: they won't copy a link into a box | Lecturer feedback, 3 Dec | Redesigned around forwarding to the Telegram bot, Gmail scan, screenshot and a Check button. Text box kept as fallback only (v0.2) |
| 2 | Goal and flows (v0.1) | Checks only happen while the user has the site open | Missing case: no protection after the first check | Teacher feedback, 3 Dec | Added Safe Browsing, VirusTotal and APScheduler re-checks with a "now known as a trick" alert |
| 3 | Wireframes vs UC-01 | 10-second countdown in the old wireframes, 5 seconds in UC-01 | Inconsistent between documents | AI flagged it while building the journey map; I decided | Set 5 seconds everywhere |
| 4 | Main flow A5 to A7 | "Stop if a high-risk rule matches" with no rules defined | Missing detail: can't answer "how does it know a message is suspicious?" | My own question, followed by the 6 Dec gap review | A5 lists the rule types. On 13 Dec, after Manas's peer review, a scoring table was added under A7 (rule, example, weight, result; 0 = No known problems found, 1 = Be careful, 2 or more = Stop) |
| 5 | Flow B, Gmail | Gmail scanning as ongoing monitoring | Accuracy: Testing-mode refresh tokens expire after 7 days | Gap review citing Google's OAuth documentation | E7 and BR8 added; Gmail marked as a stretch feature |
| 6 | Business need 2 | "A pause at the moment people pay" | Overclaim: the pause only appears if the user checks first | My own question on 10 Dec | Need 2 rewritten as a check-first habit with safety nets; says it can't stop bank payments |
| 7 | Section 19 | "WhatsApp has no free bot option for us" | Accuracy: Meta's WhatsApp Cloud API exists, with setup costs and limits | AI check on 10 Dec | Reworded on 13 Dec: section 19 now says Meta's WhatsApp Cloud API exists but needs a verified business setup, so a WhatsApp bot is out of scope and users forward to the Telegram bot instead |
| 8 | Figma design notes | "Evaluated & refined" notes on each section | Describe design changes only; no real user has tested the screens | The AI itself flagged this on 3 Dec | Not tested with real users yet. A teammate will click through the Feature 1 prototype before submission, and we'll test with MINDS users on 15 Jan. The "Evaluated & refined" notes will then be updated with what we find. |
| 9 | Results wording | Green "Safe" / "This looks OK" | Could read as a promise when a new scam link isn't on any list yet | 6 Dec gap review | Renamed to "No known problems found" (approved 10 Dec; UC-01 on 10 Dec, Figma on 13 Dec) |
| 10 | Whole design | No Python classes in UC-01 | Doesn't match the guide's "must use Python classes and objects" | AI check against the project guide, 10 Dec | Planned on 13 Dec: UC-01 section 16a lists a `Checker` base class with `KeywordChecker`, `SafeBrowsingChecker` and `VirusTotalChecker` subclasses, plus `CheckResult`, `RiskScorer` and the `SafetyCheck` model |
| 11 | Figma bot screens (made by AI) | Older bot screens 1I, 1J, 1K and 1M linked to website pages; 1N to 1T had no links | Broke BR11 (stay in the chat), and the flow couldn't be clicked through | 13 Dec gap check (Prompt 17) | Links fixed so bot buttons stay in the bot; Ask my helper goes to 1O in the bot and 3O on the website |
| 12 | Gmail screens 1L, 1M | "Put tricky emails in a folder called ThinkFirst: Trick" | Not possible with read-only `gmail.readonly` access, and contradicts BR6 | 13 Dec gap check | Folder lines removed; the screens now say ThinkFirst only reads new emails |
| 13 | UC-01 vs UC-04 | UC-04 says `User` and the log-in belong to UC-01 | UC-01 had no log-in flow, `User` table or log-in routes | 13 Dec gap check | Added 11f, E11, E12, BR12, the `User` table and three routes; the screens stay in Feature 4 (4J to 4R). Later on 13 Dec I chose to let Feature 4 own log-in, so these were moved to UC-04 |

## 5. Rejected AI suggestions

| Suggestion | Why I rejected it |
| --- | --- |
| Product names SafeStep, StopCheck and BuddyGuard | I feel like ThinkFirst is a better name. |
| Text box as the main way to check (UC-01 v0.1) | My lecturer said PWIDs won't use it; it is now a fallback only. |
| 10-second countdown before Open anyway | I chose a 5-second pause for Guided users. |
| One-time "Check my last 30 days" Gmail scan (10 Dec) | I said it should only check new emails. |
| Business need 2 as "a pause at the moment people pay" | It only works if the user checks first, so I had it rewritten. |

## 6. Self-check

Tick each item only after you have checked it yourself, and add a short note. The hints say what to look at.

- [x] Every actor in my flows appears in the Actors table.
- [x] Every alternate and exception flow refers to a real step in the main flow.
- [x] Pre/postconditions are testable.
- [x] Wording for PWIDs is simple and non-judgemental.
- [x] Privacy rules match the team's consent model (UC-02).
- [x] My data fields and routes match what teammates' features expect.
- [x] Facts and statistics I quote are checked against a real source.
- [x] I can explain every part of this use case without the AI.

**Self-reflection (3-5 sentences, my own words):** What did AI help with most? Where was it wrong or weak? What would I do differently?

> AI helped me most with speed: it drafted every section of UC-01, built the Figma screens and found gaps I hadn't thought of, like Gmail access expiring after 7 days. It was weakest when it didn't know our users. Its first design used a text box, which my lecturer pointed out PWIDs won't use, and it claimed a pause could protect payments until I questioned it myself. I also learned that its screens can look finished but still have broken links, so I have to click through everything myself. Next time I would test with real users much earlier instead of relying on AI's guesses about what PWIDs need.

## 7. Peer review

To be filled in by a teammate who reviewed this use case.

| Field | Answer |
| --- | --- |
| Reviewer name | Manas |
| Date reviewed | 13/12/2026 |

| # | Section | Reviewer comment | Author response | Resolved? (Y/N) |
| --- | --- | --- | --- | --- |
| 1 | Figma Feature 1 design notes, data lines | The notes now use the same table name as the doc (SafetyCheck with risk_level, reason_codes and decision), which helps Feature 3 link to it. One older line still says "checks + source: telegram \| gmail \| screenshot \| manual". Change it to "SafetyCheck.source" so the notes use one name throughout. | Changed the line to "SafetyCheck.source: telegram \| gmail \| screenshot \| manual" in the Feature 1 design notes, and added a design note for E11. | Y |
| 2 | Section 8 (Main flow A, steps A5 to A7), how a message becomes Stop, Be careful or Safe | A5 to A7 name rule types but don't say how they become a risk level. Add a small table with example rule, weight and result, for example 'asks for Singpass = Stop' and 'shortened link only = Be careful'. This answers 'how does it know it's a scam?' and makes the Stop/Careful/Safe logic testable. | Added a scoring table under A7: high-risk rules score 2, lower-risk rules score 1. 0 = No known problems found, 1 = Be careful, 2 or more = Stop. If Safe Browsing or VirusTotal flags the link, the result is Stop. Evaluation row 4 updated. | Y |
| 3 | Section 13 (Exception flows), Learning user with no helper | A Learning user never gets a Continue button on Stop (section 8), so they depend on a helper. The doc doesn't say what happens if they have no helper, or nobody answers. UC-03 E2 shows the ScamShield 1799 call, and UC-04 says the warning stays and they are pointed to 1799. Add one exception row, for example E11, with the same handling, so UC-01 matches the other features. | Added E11 at A9: the Stop warning stays and the user gets Call 1799 and Set up a helper, the same as UC-03 E2 and E4 and Feature 3 screen 3S. Added E11 to the structured prompt (E1-E11) and 3S to section 20. | Y |
| 4 | Overall comment: open questions | Also confirm the open questions after the MINDS session. | Open questions are in section 19; will update UC-01 after the 15 Jan MINDS session. | N |

**Reviewer's overall comment:**

> Strong and realistic use case flow for Darren. The 5-second Guided pause, one-line risk explanations, and free-tier Safe Browsing and VirusTotal setup fit our PWID target users well. Ask my helper now connects cleanly to Feature 3 (screen 3O) with the check attached, and the wording "No known problems found" is now the same in the doc and the Figma screens. Before submitting, please add the scoring table in section 8, add an exception for a Learning user with no helper, and fix the one old "checks + source" line in the Figma notes. Also confirm the open questions after the MINDS session.

## 8. Declaration

I confirm that this record honestly describes how I used AI tools for this submission, and that the evaluations, self-check and reflection above are my own.

Signature: Lai Jun Yang Jovan  Date: 13/12/2026
