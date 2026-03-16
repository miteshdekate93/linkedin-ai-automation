# Make.com Scenario — Module-by-Module Guide

This document walks through each module in the Make.com scenario for the LinkedIn AI post automation.

---

## Scenario Overview

**Name:** LinkedIn AI Post Automation
**Trigger:** Schedule (weekly)
**Total modules:** 6
**Operations per run:** ~6

---

## Module 1: Schedule Trigger

**Module:** `Schedule`
**Settings:**
- Run scenario: **Every week**
- Day: Monday
- Time: 09:00 AM (your timezone)

> You can also add `workflow_dispatch` equivalent by running manually from Make.com dashboard.

---

## Module 2: Google Sheets — Find Next Topic

**Module:** `Google Sheets > Search Rows`
**Connection:** Your Google account
**Settings:**
- Spreadsheet: `LinkedIn Post Planner`
- Sheet: `Topics`
- Filter: Column D (Status) **does not contain** `published`
- Sort by: Row number (ascending)
- Limit: **1** (only get the next pending topic)

**Output variables used downstream:**
- `{{2.A}}` → Topic
- `{{2.B}}` → Tone
- `{{2.C}}` → Hashtags
- `{{2.Row Number}}` → Row to update at the end

---

## Module 3: Groq API — Generate Post Content

**Module:** `HTTP > Make a Request`
**URL:** `https://api.groq.com/openai/v1/chat/completions`
**Method:** POST
**Headers:**
```
Authorization: Bearer YOUR_GROQ_API_KEY
Content-Type: application/json
```
**Body (JSON):**
```json
{
  "model": "llama3-8b-8192",
  "messages": [
    {
      "role": "user",
      "content": "Write a professional LinkedIn post about: {{2.A}}\n\nTone: {{2.B}}\n\nRequirements:\n- 150-200 words\n- Start with a hook\n- Share a key insight\n- End with a call to action\n- Add these hashtags: {{2.C}}\n\nReturn only the post text."
    }
  ],
  "temperature": 0.7,
  "max_tokens": 400
}
```

**Extract from response:**
- Parse JSON → `choices[0].message.content` → store as `postContent`

---

## Module 4: Unsplash — Fetch Relevant Photo

**Module:** `HTTP > Make a Request`
**URL:** `https://api.unsplash.com/search/photos`
**Method:** GET
**Query Parameters:**
- `query` = `{{2.A}}` (the topic)
- `per_page` = `1`
- `orientation` = `landscape`

**Headers:**
```
Authorization: Client-ID YOUR_UNSPLASH_ACCESS_KEY
```

**Extract from response:**
- Parse JSON → `results[0].urls.regular` → store as `imageUrl`
- Parse JSON → `results[0].links.html` → store as `imagePageUrl` (for attribution)

---

## Module 5: LinkedIn — Publish Post

**Module:** `LinkedIn > Create a Post`
**Connection:** Connect your LinkedIn account (OAuth — Make.com handles it)
**Settings:**
- **Content:** `{{3.postContent}}`
- **Visibility:** Public
- **Media URL:** `{{4.imageUrl}}`

> Note: LinkedIn image posts require the image to be uploaded first if using the API directly. Make.com's LinkedIn module handles this automatically.

**Output:**
- `{{5.id}}` → LinkedIn Post ID (used for generating the post URL)

---

## Module 6: Google Sheets — Log the Result

**Module:** `Google Sheets > Update a Row`
**Settings:**
- Spreadsheet: `LinkedIn Post Planner`
- Sheet: `Topics`
- Row number: `{{2.Row Number}}`
- Column D (Status): `published`

Then **add a new row** to the `Log` sheet:
**Module:** `Google Sheets > Add a Row`
- Sheet: `Log`
- Row data:
  - A (Date): `{{now}}`
  - B (Topic): `{{2.A}}`
  - C (Content): `{{3.postContent}}`
  - D (Image URL): `{{4.imageUrl}}`
  - E (Post URL): `https://www.linkedin.com/feed/update/urn:li:share:{{5.id}}`
  - F (Status): `success`

---

## Error Handling

Add a **Router** after Module 2 to handle the case when no pending topics are found:
- Route 1: `{{2.A}}` exists → continue with modules 3-6
- Route 2: No rows found → stop scenario (or send yourself a notification to add more topics)

---

## How to Import

1. Open [Make.com](https://make.com) → Your scenarios
2. Click **"Create a new scenario"**
3. Build modules as described above (top to bottom)
4. Set up each connection (Google, Groq HTTP, Unsplash HTTP, LinkedIn)
5. Click **"Run once"** to test
6. Once working, turn on the **Schedule** trigger
