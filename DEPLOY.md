# Mail Draft Wrapper — Deployment Guide
## Azure Static Web Apps + Microsoft Teams Tab (POC)

---

## What you need
- Azure account (you already have this)
- OpenAI API key (you already have this)
- Microsoft Teams (already in your org)
- GitHub account (free) — for deploying to Azure Static Web Apps

---

## Step 1 — Upload code to GitHub (5 min)

1. Go to https://github.com and create a **New repository**
   - Name: `mail-draft-wrapper`
   - Visibility: **Private**
   - Click **Create repository**

2. Upload these files to the repo:
   - `public/index.html`
   - `staticwebapp.config.json`
   - `manifest.json`

   (Drag and drop them on the GitHub repo page → Commit changes)

---

## Step 2 — Deploy to Azure Static Web Apps (10 min)

1. Go to https://portal.azure.com
2. Search for **Static Web Apps** → Click **Create**
3. Fill in:
   - **Subscription**: your subscription
   - **Resource Group**: create new → `mail-wrapper-rg`
   - **Name**: `mail-draft-wrapper`
   - **Plan type**: Free
   - **Region**: East Asia or Southeast Asia (closest to India)
   - **Source**: GitHub
4. Connect your GitHub account → select your `mail-draft-wrapper` repo
5. **Build Details**:
   - Build Preset: `Custom`
   - App location: `/public`
   - Output location: (leave blank)
6. Click **Review + Create** → **Create**
7. Wait ~2 minutes for deployment
8. Copy your app URL — looks like: `https://random-name.azurestaticapps.net`

---

## Step 3 — Update manifest.json with your URL (2 min)

In your GitHub repo, edit `manifest.json`:
- Replace ALL 4 occurrences of `YOUR-APP` with your actual Azure app name
- Example: `https://purple-meadow-123.azurestaticapps.net`
- Commit the change

---

## Step 4 — Create Teams App icons (2 min)

You need two PNG icons for Teams:
- `color.png` — 192x192 px (your app icon, coloured)
- `outline.png` — 32x32 px (white/transparent outline version)

Quick option: Use any simple icon or generate one at https://icon.kitchen
Add both to your GitHub repo root.

---

## Step 5 — Package and upload to Teams (10 min)

1. Download these 3 files from your GitHub repo:
   - `manifest.json`
   - `color.png`
   - `outline.png`

2. Zip them together into `mail-wrapper.zip`
   (Important: zip the FILES directly, not a folder)

3. Go to Microsoft Teams → **Apps** (left sidebar)
4. Click **Manage your apps** → **Upload an app**
5. Choose **Upload a custom app** → select `mail-wrapper.zip`
6. Click **Add** → the app installs for you personally

---

## Step 6 — Share with your team (5 min)

**Option A — Share the zip (quickest for small team)**
- Send `mail-wrapper.zip` to teammates
- They follow Step 5 to install it themselves

**Option B — Teams Admin Center (cleaner)**
- Go to https://admin.teams.microsoft.com
- Apps → Manage apps → Upload new app
- Upload `mail-wrapper.zip`
- Set permission policy to allow your team
- Team members find it under Apps → Built for your org

---

## How team members use it

1. Open Teams → Apps → search "Mail Wrapper"
2. Click **Add** → it appears in their left sidebar or as a tab
3. Enter their OpenAI API key once (saved for the session)
4. Start drafting emails!

---

## Cost estimate

| Service | Cost |
|---|---|
| Azure Static Web Apps | **Free** (free tier) |
| GitHub | **Free** (private repo) |
| Teams custom app | **Free** (included in M365) |
| OpenAI API (GPT-4o) | ~$0.005 per email draft |

For a team of 10 drafting 5 emails/day → ~$0.25/day or ~$7/month

---

## Optional improvements for v2

- [ ] Add a shared API key via Azure App Settings (so users don't need their own key)
- [ ] Add email history / saved drafts using browser localStorage
- [ ] Support multiple output languages
- [ ] Add a "make shorter / longer" refinement button
- [ ] SSO with Microsoft login using Teams SDK

---

## Troubleshooting

**App shows blank in Teams?**
→ Check `staticwebapp.config.json` has `"X-Frame-Options": "ALLOWALL"`

**API key error?**
→ Make sure key starts with `sk-` and has GPT-4o access

**Teams says "app not valid"?**
→ Ensure manifest.json has no trailing commas and icons are correct size
