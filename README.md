# LinkedIn AI Post Automation

![Make.com](https://img.shields.io/badge/Make.com-Automation-6c2bd9)
![Groq AI](https://img.shields.io/badge/Groq-AI%20Content-F55036)
![Unsplash](https://img.shields.io/badge/Unsplash-Photos-000000?logo=unsplash)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Tracking-34A853?logo=googlesheets)
![LinkedIn](https://img.shields.io/badge/LinkedIn-Auto%20Post-0A66C2?logo=linkedin)
![License](https://img.shields.io/badge/license-MIT-green)

An end-to-end **LinkedIn post automation** built with **Make.com**, powered by **Groq AI** for content generation, **Unsplash** for images, and **Google Sheets** for tracking all published posts — zero manual effort.

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                     Make.com Scenario                            │
│                                                                  │
│  ⏰ Schedule Trigger                                             │
│         │                                                        │
│         ▼                                                        │
│  📊 Google Sheets ──── Read next topic from sheet               │
│         │                                                        │
│         ▼                                                        │
│  🤖 Groq API ────────── Generate post content (AI)              │
│         │                                                        │
│         ▼                                                        │
│  📷 Unsplash API ─────── Fetch relevant photo                   │
│         │                                                        │
│         ▼                                                        │
│  💼 LinkedIn API ─────── Publish post with image                │
│         │                                                        │
│         ▼                                                        │
│  📊 Google Sheets ──── Log: date, topic, post URL, status       │
└─────────────────────────────────────────────────────────────────┘
```

1. **Make.com** triggers on a schedule (e.g. every Monday 9am)
2. Reads the next topic from your **Google Sheets** planner
3. Sends the topic to **Groq API** → generates professional LinkedIn post content
4. Fetches a relevant high-quality photo from **Unsplash**
5. Posts to **LinkedIn** with the generated text + image
6. Logs the result back to **Google Sheets** (date, content, status, post URL)

---

## Tools & APIs Used

| Tool | Purpose | Free Tier |
|------|---------|-----------|
| [Make.com](https://make.com) | Workflow automation (no-code) | 1,000 ops/month |
| [Groq API](https://console.groq.com) | AI content generation (LLaMA 3) | Free tier available |
| [Unsplash API](https://unsplash.com/developers) | High-quality stock photos | 50 requests/hour |
| [LinkedIn API](https://developer.linkedin.com) | Post publishing | Free |
| [Google Sheets](https://sheets.google.com) | Post planner + tracking log | Free |

---

## Step-by-Step Setup

### Step 1: Set Up Google Sheets

Create a Google Sheet with two tabs:

**Tab 1: `Topics` (Post Planner)**
| Column | Description |
|--------|-------------|
| `A: Topic` | What to post about (e.g. ".NET 8 minimal APIs") |
| `B: Tone` | Post tone (e.g. "professional", "casual", "inspiring") |
| `C: Hashtags` | Custom hashtags (e.g. "#dotnet #csharp") |
| `D: Status` | Leave blank — Make.com fills this with `published` |

**Tab 2: `Log` (Published Posts)**
| Column | Description |
|--------|-------------|
| `A: Date` | Auto-filled by Make.com |
| `B: Topic` | The topic that was posted |
| `C: Content` | The generated post text |
| `D: Image URL` | Unsplash photo URL used |
| `E: LinkedIn Post URL` | Direct link to the published post |
| `F: Status` | `success` or `error` |

See [`google-sheets/template.md`](google-sheets/template.md) for a ready-to-use template.

---

### Step 2: Get Your API Keys

**Groq API:**
1. Go to [console.groq.com](https://console.groq.com)
2. Sign up → Create API Key
3. Copy your API key

**Unsplash API:**
1. Go to [unsplash.com/developers](https://unsplash.com/developers)
2. Click "New Application" → fill in details
3. Copy your **Access Key**

**LinkedIn:**
1. Go to [developer.linkedin.com](https://developer.linkedin.com)
2. Create App → request **Share on LinkedIn** product
3. Get Client ID + Client Secret
4. In Make.com, use the built-in **LinkedIn connection** (OAuth handled automatically)

---

### Step 3: Build the Make.com Scenario

See the detailed module-by-module guide in [`make-blueprint/scenario-overview.md`](make-blueprint/scenario-overview.md).

**Quick overview — 6 modules:**

| # | Module | Config |
|---|--------|--------|
| 1 | **Schedule** | Every Monday 9:00 AM |
| 2 | **Google Sheets — Search Rows** | Find first row where Status is empty |
| 3 | **Groq — HTTP Request** | POST to Groq API with topic as prompt |
| 4 | **Unsplash — HTTP Request** | GET `/search/photos?query={topic}` |
| 5 | **LinkedIn — Create a Post** | Text from Groq + image from Unsplash |
| 6 | **Google Sheets — Update Row** | Write date, content, URL, status = published |

---

### Step 4: Groq Prompt Template

Use this prompt in your Groq HTTP module:

```
Write a professional LinkedIn post about: {{topic}}

Tone: {{tone}}

Requirements:
- 150-200 words
- Start with a hook (a question or bold statement)
- Share a key insight or tip
- End with a call to action
- Add these hashtags at the end: {{hashtags}}

Return only the post text, no extra commentary.
```

Model: `llama3-8b-8192` (fast + free) or `llama3-70b-8192` (higher quality)

---

### Step 5: Unsplash Query

In the HTTP module for Unsplash, use:
- **URL:** `https://api.unsplash.com/search/photos`
- **Query params:** `query={{topic}}&per_page=1&orientation=landscape`
- **Header:** `Authorization: Client-ID YOUR_ACCESS_KEY`
- **Extract:** `results[0].urls.regular` for the image URL

---

## Make.com Blueprint

Import the pre-built scenario directly into Make.com:

👉 See [`make-blueprint/scenario-overview.md`](make-blueprint/scenario-overview.md) for the full module configuration and a step-by-step import guide.

---

## Google Sheets Template

👉 See [`google-sheets/template.md`](google-sheets/template.md) for column setup and example data.

---

## Cost

Running this automation is essentially **free**:
- Make.com: ~6 operations per post × 4 posts/month = 24 ops (well within 1,000 free ops)
- Groq: Free tier covers hundreds of requests/month
- Unsplash: 50 requests/hour free — plenty for weekly posts
- LinkedIn API: Free
- Google Sheets: Free

---

## Results

This automation can:
- Post consistently every week without manual effort
- Generate varied, on-brand content using AI
- Always include a visually appealing image
- Give you a complete history of every post in Google Sheets

---

## License

MIT © [miteshdekate93](https://github.com/miteshdekate93)
