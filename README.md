# AI YouTube Automation – n8n Internship Project

An AI-powered YouTube content automation system built with **n8n**, **Groq AI**, **Google Sheets**, **Google Drive** and **Gmail**, completed as the final project of the **Big Brains Learning** internship *"AI Automation – Using n8n"*.

Type in one topic and the system generates video ideas, researches them, writes a full script, prepares titles, description, keywords and a thumbnail, schedules the video on a content calendar, emails a reminder when it is ready, and analyses (fictional) performance data with AI. Every failure is logged and emailed.

> All data is **fictional test data** for a made-up channel, "AI Simplified Lab". No real videos were uploaded and no copyrighted content is used.

▶ **Presentation video:** [`presentation/AI_YouTube_Automation_Project_Presentation.mp4`](presentation/AI_YouTube_Automation_Project_Presentation.mp4) (5.6 min, on-screen explanations)
📄 **Full documentation:** [`docs/AI_YouTube_Automation_Project_Documentation.pdf`](docs/AI_YouTube_Automation_Project_Documentation.pdf)

![End-to-end pipeline run](screenshots/testing/01_end_to_end_pipeline_run.jpg)

---

## How it works

```
Topic ─▶ Ideas ─▶ Research ─▶ Script ─▶ SEO metadata ─▶ Thumbnail ─▶ Content Calendar ─▶ Reminder email
                                                                         │
                                       Fictional performance data ─▶ AI Analytics report
Any failure ─▶ Error Handler ─▶ Error Log tab + email alert
```

The **Phase 9 pipeline** calls the smaller workflows in order and passes the `Video ID` along. Each workflow writes its result to its own tab in one Google Sheet, so the next step can pick it up.

Every AI step follows the same pattern: **read the row → LLM Chain (Groq) → Structured Output Parser (fixed JSON) → write each field to its column → update the calendar status**.

## Workflows

| # | Workflow | Trigger | What it does |
|---|---|---|---|
| 01 | Read Video Ideas | Manual | Checks the Google Sheet connection (ideas, calendar, performance) |
| 02 | Topic & Idea Generator | Manual / Phase 9 | AI writes 10 beginner-friendly video ideas, saves them and adds them to the calendar |
| 03 | Research & Content Planning | Called with a Video ID | AI writes the learning objective, main points, viewer questions, outline and facts to verify |
| 04 | Script Generator | Called with a Video ID | AI writes a ready-to-record script: hook, intro, sections, conclusion, call to action |
| 05 | Publishing Metadata | Called with a Video ID | AI writes 5 title options, recommended title, description, keywords and chapters |
| 06 | Thumbnail & Asset Planner | Called with a Video ID | AI writes a thumbnail brief; a free image API draws it (with a fallback model); uploaded and shared via Google Drive |
| 07 | Content Calendar Automation | Daily 09:00 + manual | Removes duplicates, sets Script Required / Thumbnail Required / Ready to Publish, assigns publish dates, emails a reminder once per ready video |
| 08 | Performance Analysis & Insights | Called by Phase 9/10 | Adds fictional metrics, calculates totals/averages in code, AI writes a report, saves and validates it |
| 09 | Complete Pipeline (Phase 9) | Manual | Runs 02 → 03 → 04 → 05 → 06 for a new topic, marks it published (simulated), adds performance data, runs 08 |
| 10 | Phase 10 Batch Test Runner | Manual | Syncs all ideas to the calendar, generates missing thumbnails one at a time, runs 07 and 08, prints a PASS/CHECK summary |
| 11 | Error Handler | Error Trigger | Set as the error workflow of all others; logs workflow, node, message and execution link to the Error Log tab and emails an alert |

Screenshots of every workflow are in [`screenshots/workflows`](screenshots/workflows).

| | |
|---|---|
| ![Ideas](screenshots/workflows/02_Topic_Idea_Generator.jpg) | ![Script](screenshots/workflows/04_Script_Generator.jpg) |
| ![Thumbnail](screenshots/workflows/06_Thumbnail_Asset_Planner.jpg) | ![Calendar](screenshots/workflows/07_Content_Calendar_Automation.jpg) |

## Tech stack

- **n8n Cloud** – 11 connected workflows, sub-workflow calls, schedule trigger, error workflow
- **Groq API** (`openai/gpt-oss-120b`) – ideas, research, scripts, SEO, thumbnail briefs, analytics
- **n8n LangChain nodes** – Basic LLM Chain + Structured Output Parser for reliable JSON
- **Google Sheets** – the database (7 tabs, see [`database/`](database/README.md))
- **Google Drive** – stores and shares generated thumbnails
- **Gmail** – ready-to-publish reminders and failure alerts
- **Pollinations.ai** – free image generation for thumbnails (no API key)

## Repository structure

```
workflows/       11 n8n workflow JSON exports (credentials removed)
database/        Google Sheet tab structure (CSV header templates) + schema
docs/            Project documentation PDF + all AI prompts (PROMPTS.md)
screenshots/     workflows/, data/ (sheet outputs), testing/ (runs, reminder email)
presentation/    Final presentation video + short demo video
```

## Setup (import into your own n8n)

1. **Create the database:** make a Google Sheet with the 7 tabs listed in [`database/README.md`](database/README.md) and paste in the header rows from the CSV files.
2. **Create credentials in n8n:** Groq API, Google Sheets OAuth2, Google Drive OAuth2, Gmail OAuth2.
3. **Import the workflows:** in n8n, *Workflows → Import from file*, one JSON file at a time. Import `11_AI_YouTube_Error_Handler.json` first.
4. **Reconnect and replace placeholders:**
   - Attach your credentials to every Groq, Sheets, Drive and Gmail node (they were removed from the export).
   - Replace `YOUR_GOOGLE_SHEET_ID` with your sheet ID (and re-select the tab in nodes that reference a tab).
   - Replace `your-email@example.com` with your own test inbox.
   - Replace every `REPLACE_WITH_ID_OF_<workflow name>` with the ID of that workflow in your n8n (used by Execute Workflow nodes and the error-workflow setting).
5. Run **02 Topic & Idea Generator**, then **09 Complete Pipeline**, then **10 Batch Test Runner**.

## Testing results (Phase 10)

| Requirement | Result |
|---|---|
| 30+ fictional video ideas | 115 ✅ |
| Research plans for 10+ videos | 12 ✅ |
| Scripts for 10+ videos | 12 ✅ |
| Titles, descriptions, keywords for 10+ videos | 12 ✅ |
| Thumbnail images for 10+ videos | 11 ✅ |
| All videos in the content calendar, statuses updated by n8n | ✅ |
| Reminder email to own test inbox | ✅ |
| Fictional performance data + AI reports | 16 reports ✅ |
| Error handling with log + alert | ✅ |

![Calendar statuses](screenshots/data/04_content_calendar_status.jpg)

## Challenges solved

- **AI answers in random formats** → Structured Output Parser with a fixed JSON schema for every AI step.
- **Free image API allows ~1 image per 45 s** → thumbnails generated one video at a time with a pause, plus a fallback model.
- **Reminder emails arrived empty** (found in final testing) → rewrote the message expression and re-tested.
- **Notes column grew on every daily run** → old status lines are replaced instead of appended.
- **Duplicate calendar rows** → the calendar workflow removes duplicate Video IDs before updating.
- **Hard to see what failed** → one shared Error Handler logs every failure with a direct link to the run.

## Limitations / future improvements

This is a complete, tested internship project, not a commercial product. Next steps would be: real YouTube upload behind a human approval step, real YouTube Analytics instead of fictional data, a paid image model for higher-quality thumbnails, a per-client setup, and more retry logic and monitoring.

## Author

**Muhammad Fahad** – BSCS student, University of Management and Technology (UMT), Lahore · Founder, VoxFlow AI
GitHub: [@MuhammadFahad-offcl](https://github.com/MuhammadFahad-offcl) · Portfolio: [muhammadfahad.vercel.app](https://muhammadfahad.vercel.app/)

Thanks to **Big Brains Learning** and **Shoaib Hamza** for the internship and guidance.
