# Start Here — Porter Psychology Services

**This folder is the complete project. Nothing else to download.**

Welcome, Lara. This guide walks you through running and updating your website **without using the terminal**. You only need to double-click files and chat with Cursor.

When you first unzip **Porter-Psychology-Complete.zip**, read **ZIP-CONTENTS.txt** in the folder — it explains what is included.

---

## What you have

| Item | What it is |
|------|------------|
| **windows folder** | Buttons you click to start/stop the site |
| **Cursor** | AI helper for text, photos, and feature changes |
| **This website** | Your practice site for clients to book and message you |

---

## Step 1 — Install software (once)

Read **PREREQUISITES.txt** and install:

1. **Node.js** from https://nodejs.org/ (LTS version)
2. **Cursor** from https://cursor.com/

Restart your computer after installing Node.js.

---

## Step 2 — Unzip the project (once)

1. Unzip the folder you received to a simple location, for example:
   ```
   C:\PorterPsychology
   ```
2. Do **not** put it inside OneDrive sync if you can avoid it (can cause odd errors).

*(Screenshot placeholder: File Explorer showing C:\PorterPsychology)*

---

## Step 3 — First-time setup (once)

1. Open the **windows** folder inside your project
2. Double-click **01-First-Time-Setup.bat**
3. Wait until you see **"SUCCESS: Setup complete!"** (may take 5–10 minutes)
4. Press any key to close the window

If something goes wrong, open Cursor and say:

> Read logs/last-error.txt and fix the setup error. Explain in simple steps.

---

## Step 4 — Start the website (every day you use it)

1. Double-click **windows\02-Start-Website.bat**
2. Your browser opens to http://localhost:3000
3. **Leave the black window open** while you use the site
4. When finished, close that window **or** run **03-Stop-Website.bat**

**Important:** `localhost` is only on **your computer**. Clients on the internet need the **live hosted** URL (see Step 6).

---

## Step 5 — Log in as admin

1. With the site running, go to http://localhost:3000/login
2. Sign in with your admin email and password
3. Admin dashboard: http://localhost:3000/admin

**Change your password** after first login if you still use the default from setup.

From admin you can:

- Add availability on the calendar
- View and cancel appointments
- Read client messages

*(Screenshot placeholder: Admin calendar page)*

---

## Step 6 — Ask Cursor to change the website

1. Open **Cursor**
2. **File → Open Folder** → choose your project folder
3. Open the chat panel and describe what you want (rough notes are fine — Cursor will format them)

**Good examples:**

- "Update my bio on the About page. Here is the new text: …"
- "Change the phone number on the Contact page to (403) 555-1234"
- "Add open appointment slots every Tuesday at 2pm for the next month"

See **PROMPTING-EXAMPLES.md** for more copy-paste prompts. Short informal messages work too — Cursor reformats them automatically.

**After Cursor makes changes:**

1. If the site is already running, stop it (**03-Stop-Website.bat**)
2. Start it again (**02-Start-Website.bat**)
3. Check the page in your browser

---

## Step 7 — Put the site online (for real clients)

While testing on your PC, only you can see the site. When you are ready for clients to book online anytime, ask Cursor:

> Help me deploy the website online using the deployment guide.

Cursor will walk you through hosting (Railway or Render). You will get a real web address like `https://yoursite.com` to share with clients.

---

## Quick reference — which file to click?

| File | When to use |
|------|-------------|
| **00-Check-My-Computer.bat** | Check if Node.js is installed |
| **01-First-Time-Setup.bat** | Once, right after unzipping |
| **02-Start-Website.bat** | Every time you want to use the site |
| **03-Stop-Website.bat** | When the site won't start or you're done |

---

## When something goes wrong

| Problem | What to do |
|---------|------------|
| "Node.js is not installed" | Install from nodejs.org, restart PC, run 00-Check again |
| Setup failed | Tell Cursor: "Read logs/last-error.txt and fix it" |
| Port 3000 in use | Run 03-Stop-Website.bat, then 02-Start-Website.bat |
| Blank or error page | Tell Cursor what you clicked and what you see |
| Emails not sending | Site still works; ask Cursor to check Gmail settings in .env |

---

## Files you should NOT edit by hand

- `.env` — secret settings (ask your nephew or Cursor)
- Anything in `node_modules` — auto-generated
- `package.json` — leave to Cursor

---

## Need more prompt ideas?

Open **PROMPTING-EXAMPLES.md** in this folder.

For technical details (developers), see **README.md**.
