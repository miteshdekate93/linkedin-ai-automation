# Groq API Setup

Groq provides fast inference for open-source LLMs (LLaMA 3, Mixtral). It has a generous free tier.

## Step 1: Create Account
1. Go to [console.groq.com](https://console.groq.com)
2. Sign up with GitHub or email

## Step 2: Create API Key
1. Dashboard → **API Keys** → **Create API Key**
2. Name it (e.g. "linkedin-automation")
3. Copy the key — you won't see it again

## Step 3: Add to Make.com
In Make.com's HTTP module (Module 3), add this header:
```
Authorization: Bearer YOUR_GROQ_API_KEY
```

## Models Available (Free Tier)
| Model | Speed | Quality | Best For |
|-------|-------|---------|---------|
| `llama3-8b-8192` | Very fast | Good | Quick posts, high volume |
| `llama3-70b-8192` | Fast | Excellent | Higher quality content |
| `mixtral-8x7b-32768` | Fast | Great | Longer posts |

**Recommendation:** Start with `llama3-8b-8192` — it's fast and produces great LinkedIn posts.

## Free Tier Limits
- 14,400 requests/day (more than enough for weekly posts)
- Rate limited per minute, not per month
