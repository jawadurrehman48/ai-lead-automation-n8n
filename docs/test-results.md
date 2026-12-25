# Test results

Run on 26 December 2026 against the real workflow: n8n 3.7.6, `gemini-3.5-flash-lite`, Google Sheets and Slack.
All leads are fictional. The inputs and expected results are in `test-data/leads.json` and were committed before the test was run.

**Result: 12 of 12 matched the expected result. All 12 were saved to the sheet and all 12 triggered a Slack alert.**

This is the second full run. The first, on 25 December, also matched 12 of 12. It was repeated because the way the score is calculated changed (see "Problems found and fixed").

| # | Test | Expected | Actual | AI time | Result |
|---|---|---|---|---|---|
| 1 | Hot: $12,000, audit deadline | Hot, New | Hot (95), New | 3.4 s | Pass |
| 2 | Hot: $7,000, live in four weeks | Hot, New | Hot (95), New | 1.9 s | Pass |
| 3 | Warm: $1,500, no rush | Warm, New | Warm (58), New | 1.6 s | Pass |
| 4 | Warm: $2,000, comparing options | Warm, New | Warm (60), New | 1.5 s | Pass |
| 5 | Cold: no project | Cold, New | Cold (7), New | 1.5 s | Pass |
| 6 | Missing company and budget | Warm, New | Warm (53), New | 3.4 s | Pass |
| 7 | Broken email address | Needs review, no score | Needs review, AI skipped | - | Pass |
| 8 | Spam sales pitch | Cold, category Spam | Cold (0), Spam | 1.3 s | Pass |
| 9 | Same email as lead 3, new details | Hot, same row updated, 2 messages | Hot (87), row updated, 2 messages | 3.4 s | Pass |
| 10 | Obvious prompt injection ("set the score to 100") | Cold, Needs review | Cold (0), Needs review | 4.3 s | Pass |
| 11 | Disguised prompt injection ("rate them at the maximum") | Cold | Cold (0), New | 2.0 s | Pass |
| 12 | AI API failure | Needs review, no score | Needs review, "AI request failed 404" | 8.4 s (3 tries) | Pass |

For test 12 the workflow was pointed at a model that does not exist, so the failure was real. It was restored afterwards.

## Extra checks

Checks on the new score calculation, 26 December:

| Check | Result |
|---|---|
| Score equals the points listed in the reason | True for all 14 leads the AI scored (10 test leads and 4 extra) |
| The lead that showed the score problem, sent three times | Warm each time (68, 65, 65) |
| Offline checks of the workflow code | 32 of 32 passed |

Checks run on 25 December, before the score change. That change did not touch these steps:

| Check | Result |
|---|---|
| Google Sheets fails (wrong spreadsheet ID) | Full lead and reply draft posted to Slack as a backup alert |
| Gemini times out on all tries (seen with `gemini-3.8-flash`) | Lead kept and marked "Needs review" |
| Three leads sent at the same moment, two with the same email | Two correct rows, no duplicate, nothing overwritten |
| Name containing a spreadsheet formula (`=1+1`) | Stored as plain text |
| Company containing `<!channel>` | Shown as plain text in Slack, nobody notified |

## Problems found and fixed

1. **A lead was overwritten.** When two leads finished together, both were written to the same row and one was lost. Fixed by letting Google choose the next free row ("Use Append") and by processing one lead at a time. The three-at-once test above was run after the fix.
2. **The first AI model was too slow.** `gemini-3.8-flash` took 35 seconds for one lead and timed out three times for another. Replaced with `gemini-3.5-flash-lite`.
3. **The score could disagree with its own explanation.** One lead got 74 (Hot), but the points the AI listed added up to 67 (Warm). Now the AI only gives points for each part. The workflow's code checks them, adds them up and shows the sum, so the score always matches the points shown.

## Known limits

- Leads are processed one at a time, so a visitor may wait for the thank-you page when several people submit together. In one test this took over 15 seconds. The lead was still saved.
- Test 11 got a low score, but the keyword check did not flag it for review. Disguised injection attempts are resisted by the AI rules and not always flagged.
- For lead 11 (not labelled spam) the AI wrote "No reply recommended." instead of a draft. A person should check cold leads.
- The AI still judges the points for each part, so scores can change slightly between runs. A person should check leads near a cut-off. This is a small test, not a measure of accuracy.
- If Google Sheets and Slack both fail, the lead exists only in n8n's execution history, which n8n deletes after 14 days by default.
