# n8n Job Watcher — Daily ATS Digest

A daily n8n workflow that watches the public job boards of companies you care about, notices **only the listings that are new since yesterday**, has Claude score them against *your* profile, and emails you a ranked digest every morning.

No new matches → no email. Zero noise.

![Workflow canvas](images/canvas.png)

Built end-to-end from the terminal with **Claude Code via the n8n MCP** — the only manual steps were OAuth'ing the email account and pasting an Anthropic API key.

## How it works

```
06:30 daily ──► Company Roster (Code) ──► Fetch ATS Board (HTTP, per company)
                                             │ errors ──► Collect Fetch Failures ─┐
                                             ▼                                    │
                                      Normalize Listings                          │
                                             ▼                                    │
                            Find New Roles (Data Table: rowNotExists)             │
                                             ▼                                    │
                                     Record Seen Roles                            │
                                             ▼                                    ▼
                          Build Scoring Batch ──► Score With Claude ──► Merge ──► Render Digest ──► Email
```

1. **Fetch** — one item per company; a single HTTP Request node hits each public ATS JSON API (Greenhouse, Ashby, and Workable are supported). Board failures take the node's error output into a warnings path instead of killing the run — the digest tells you which boards misbehaved.
2. **Diff** — each listing gets a stable key (`ats:slug:id`). The `rowNotExists` operation against a `seen_jobs` Data Table keeps only listings you've never seen, then records them so tomorrow they're not new. The first run seeds the table silently (a batch cap skips scoring floods of >100 "new" roles).
3. **Score + email** — one batched Claude call scores all new roles against your profile prompt and returns strict JSON (`include`, `tier`, `score`, `reasons`). A Code node renders tier-1/tier-2 matches plus any board warnings into an HTML digest. If there are no matches, no failures, and no warnings, nothing is sent.

Cost: at one scheduled run per day with batched scoring, this is roughly **one Claude call per day**.

## Setup

1. **Import** — in n8n: *Workflows → Import from File* → `workflow.json`.
2. **Create the Data Table** — named `seen_jobs`, with five **string** columns: `key`, `company`, `title`, `url`, `first_seen`. Then open the two Data Table nodes (*Find New Roles*, *Record Seen Roles*) and select your table.
3. **Credentials**
   - *Score With Claude* → your Anthropic API key.
   - *Send Morning Digest* → Microsoft Outlook OAuth. Not on Outlook? Swap the node for Gmail or SMTP — it only needs `subject` and `html` from the previous node, sent as an HTML body.
4. **Your roster** — edit the `ROSTER` array in the *Company Roster* Code node. The slug is the company's board slug in its ATS:
   - Greenhouse: `boards-api.greenhouse.io/v1/boards/<slug>/jobs`
   - Ashby: `jobs.ashbyhq.com/<slug>`
   - Workable: `apply.workable.com/<slug>`
5. **Your profile** — open *Score With Claude* and replace the `<...>` placeholders in the system prompt: who you are, tier-1 / tier-2 target roles, and which locations work for you. Be specific — the scoring is only as good as this paragraph.
6. **Recipient** — set your email in *Send Morning Digest*, then **activate** the workflow.

The first activation run seeds `seen_jobs` with every currently-open role and sends nothing. From day two, you only hear about genuinely new listings.

## Notes

- All three ATS APIs are public and unauthenticated; be a good citizen and keep this at one run per day.
- The schedule runs in the workflow's timezone (set to `Asia/Dubai` in settings — change it to yours).
- If Claude's response ever fails to parse, the digest degrades gracefully: you still get the raw list of new listings under a "scoring unavailable" header.

## License

MIT
