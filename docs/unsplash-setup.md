# Unsplash API Setup

Unsplash provides free, high-quality stock photos via API.

## Step 1: Create Developer Account
1. Go to [unsplash.com/developers](https://unsplash.com/developers)
2. Click **"Register as a developer"**
3. Create or log in to your Unsplash account

## Step 2: Create an Application
1. Click **"New Application"**
2. Accept the API terms
3. Fill in:
   - **Application Name:** LinkedIn Automation
   - **Description:** Fetching images for automated LinkedIn posts
4. Click **"Create Application"**

## Step 3: Get Your Access Key
On your app page, copy the **Access Key** (not the Secret Key — you don't need that for search).

## Step 4: Add to Make.com
In the HTTP module (Module 4), add this header:
```
Authorization: Client-ID YOUR_ACCESS_KEY
```

## Free Tier Limits
- 50 requests/hour (demo mode)
- For production: apply for production access (unlimited)
- For weekly posting: 50 requests/hour is more than enough

## Attribution
Unsplash requires attribution. The `Log` sheet stores the image URL and photographer info for reference. Consider adding a comment to your post crediting the photographer.
