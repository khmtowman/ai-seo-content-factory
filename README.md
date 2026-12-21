# 📝 AI SEO Content Factory

## Overview

An AI-powered SEO content automation workflow built using n8n, Google Sheets, and Large Language Models (LLMs). The workflow automatically retrieves keywords from Google Sheets, generates draft content for each keyword using AI, and writes the generated content back into Google Sheets.

> Note: the drafts are not quality-checked. A quality-check step is planned for v2.

---

## ✨ Features

- Reads keywords automatically from Google Sheets
- AI-powered content generation
- Generates draft content using a Large Language Model (LLM)
- Automatically updates generated content into Google Sheets
- Automates the keyword-to-draft steps

---

## 🛠 Technologies Used

- n8n
- Google Sheets
- Large Language Models (LLMs)
- AI Prompt Engineering
- Workflow Automation
- API Integration

---

## 🔄 Workflow

The workflow follows these steps:

1. A Manual Trigger starts a run.
2. Get the rows from Google Sheets.
3. Keep only rows that are new and still empty.
4. Loop over the rows, one at a time.
5. Wait between requests (see limitations below).
6. An AI Agent (Gemini) writes the draft content for each keyword.
7. If the AI returns an error, it is logged to an error sheet.
8. Otherwise the output is parsed into a clean structure and written back to the row.

---

## 📸 Workflow Overview

### n8n Workflow

![Workflow Overview](AI%20SEO%20Content%20Factory.png)

### Generated Output in Google Sheets

![Google Sheets Output](Google%20Sheet%20Output.png)

---

## 📁 Repository Contents

- AI SEO Content Factory.json
- AI SEO Content Factory.png
- Google Sheet Output.png
- README.md

---

## 👨‍💻 Author

**Md. Towfikur Rahman**

Aspiring AI Automation Engineer

---

## How this was built
<!-- Section added by Claude at Towfik's request on 21 Dec 2026, from his own explanations. -->

- **Mostly built by me.** AI helped with two parts: the AI Agent's instructions (the prompt) and the code in the Parse AI Output node. Uploaded to GitHub on 31 Jul 2026.
- **What I can now explain myself (reviewed Dec 2026):** the whole flow above, including why the loop, the IF checks and the error branch are there.
- **What I understand only in outline:** the code in the Parse AI Output node.
- **What I would change:**
  1. The Wait is connected to the loop's `done` output, so it pauses once instead of between rows. It should sit on the `loop` output, followed by the AI Agent and the update, and then return to the loop.
  2. A leftover placeholder node, `Replace Me`, is still in the loop.
  3. There is no quality check on the drafts, and the run is started by hand.
- **Status:** reviewed in n8n 3.x read-only, not re-run. A v2 rebuild is planned.
