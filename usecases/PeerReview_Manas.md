# Peer Review: Manas

| Field | Answer |
| --- | --- |
| Reviewer | Manas (UC-03, Feature 3) |
| Use case reviewed | UC-01 Link and message safety check (owner: Jovan) |
| Date reviewed | 13/12/2026 |

> These are Manas's review comments on UC-01, copied from the peer review section of Jovan's AI usage log. The author's responses are Jovan's. Manas: please check this file, add any reviews you did of other use cases, and confirm it is yours before submission.

| # | Section | Reviewer comment | Author response | Resolved? (Y/N) |
| --- | --- | --- | --- | --- |
| 1 | Figma Feature 1 design notes, data lines | The notes now use the same table name as the doc (SafetyCheck with risk_level, reason_codes and decision), which helps Feature 3 link to it. One older line still says "checks + source: telegram \| gmail \| screenshot \| manual". Change it to "SafetyCheck.source" so the notes use one name throughout. | Changed the line to "SafetyCheck.source: telegram \| gmail \| screenshot \| manual" in the Feature 1 design notes, and added a design note for E11. | Y |
| 2 | Section 8 (Main flow A, steps A5 to A7), how a message becomes Stop, Be careful or Safe | A5 to A7 name rule types but don't say how they become a risk level. Add a small table with example rule, weight and result, for example 'asks for Singpass = Stop' and 'shortened link only = Be careful'. This answers 'how does it know it's a scam?' and makes the Stop/Careful/Safe logic testable. | Added a scoring table under A7: high-risk rules score 2, lower-risk rules score 1. 0 = No known problems found, 1 = Be careful, 2 or more = Stop. If Safe Browsing or VirusTotal flags the link, the result is Stop. Evaluation row 4 updated. | Y |
| 3 | Section 13 (Exception flows), Learning user with no helper | A Learning user never gets a Continue button on Stop (section 8), so they depend on a helper. The doc doesn't say what happens if they have no helper, or nobody answers. UC-03 E2 shows the ScamShield 1799 call, and UC-04 says the warning stays and they are pointed to 1799. Add one exception row, for example E11, with the same handling, so UC-01 matches the other features. | Added E11 at A9: the Stop warning stays and the user gets Call 1799 and Set up a helper, the same as UC-03 E2 and E4 and Feature 3 screen 3S. Added E11 to the structured prompt (E1-E11) and 3S to section 20. | Y |
| 4 | Overall comment: open questions | Also confirm the open questions after the MINDS session. | Open questions are in section 19; will update UC-01 after the 15 Jan MINDS session. | N |

**Reviewer's overall comment:**

> Strong and realistic use case flow for Darren. The 5-second Guided pause, one-line risk explanations, and free-tier Safe Browsing and VirusTotal setup fit our PWID target users well. Ask my helper now connects cleanly to Feature 3 (screen 3O) with the check attached, and the wording "No known problems found" is now the same in the doc and the Figma screens. Before submitting, please add the scoring table in section 8, add an exception for a Learning user with no helper, and fix the one old "checks + source" line in the Figma notes. Also confirm the open questions after the MINDS session.
