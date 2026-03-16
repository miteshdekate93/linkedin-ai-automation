# Google Sheets Template

Set up two tabs in a single Google Sheet called **"LinkedIn Post Planner"**.

---

## Tab 1: Topics (Post Planner)

This is where you plan your posts. Make.com reads from here and picks the next unpublished topic.

| A: Topic | B: Tone | C: Hashtags | D: Status |
|----------|---------|-------------|-----------|
| .NET 8 minimal APIs and why they're faster | professional | #dotnet #csharp #backend | _(leave blank)_ |
| Docker tips for .NET developers | casual | #docker #dotnet #devops | _(leave blank)_ |
| Why TypeScript makes React development better | inspiring | #typescript #react #frontend | _(leave blank)_ |
| Azure App Service vs Azure Container Apps | professional | #azure #cloud #dotnet | _(leave blank)_ |
| My journey learning microservices architecture | personal | #microservices #softwaredevelopment #csharp | _(leave blank)_ |

**Column notes:**
- **Topic** — Be specific. The more detail you give, the better Groq's output.
- **Tone** — Try: `professional`, `casual`, `inspiring`, `educational`, `personal story`
- **Hashtags** — 3-5 hashtags. Include 1-2 niche tags and 1-2 broad ones.
- **Status** — Leave blank. Make.com writes `published` here after posting.

---

## Tab 2: Log (Published Posts)

Make.com automatically fills this after each successful post.

| A: Date | B: Topic | C: Content | D: Image URL | E: LinkedIn Post URL | F: Status |
|---------|---------|-----------|-------------|----------------------|-----------|
| 2024-01-15 | .NET 8 minimal APIs... | Did you know .NET 8... | https://images.unsplash.com/... | https://linkedin.com/feed/... | success |

---

## Tips

- **Add 10-15 topics at once** so you always have a queue
- **Vary your tones** — don't post professional every week
- **Check the Log tab** to review what was posted and adjust topics accordingly
- **Topic ideas:** recent projects, tech tips, lessons learned, tool comparisons, career advice, open source contributions
