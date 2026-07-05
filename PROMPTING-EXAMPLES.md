# Prompting Examples for Cursor

Copy and paste these into Cursor chat. Change the text in [brackets] to match what you want.

---

## Changing text on the website

**Update your bio:**
```
Update my biography on the About page. Here is the new text:

[paste your new bio here]
```

**Change contact info:**
```
Change the phone number on the Contact page to [403-555-1234].
Also update the footer if the phone appears there.
```

**Update a section headline:**
```
On the home page, change the headline under "Focus of practice" to say [your new headline].
```

**Add or fix a typo:**
```
On the [About / Contact / dashboard] page, change "[old text]" to "[new text]".
```

---

## Photos and images

```
Replace my profile photo with the file [lara-profile.jpg] in the public folder.
If the file isn't there yet, tell me where to put it.
```

```
Update the hero background image to use [hero.jpg] from the public folder.
```

---

## Booking and calendar (admin)

```
I'm logged in as admin. Add open appointment slots every [Tuesday and Thursday]
from [2:00 PM to 4:00 PM] for the next [4 weeks]. Each slot should be 50 minutes.
```

```
Block off [December 24 through January 2] on my admin calendar — no appointments those days.
```

```
Show me how to cancel an appointment and send the client an email from the admin panel.
```

---

## Client-facing features

```
On the booking page, make sure clients can only see slots that are not already booked.
```

```
When a client books an appointment, Lara should get an email notification.
Check that this is working.
```

---

## After Cursor makes changes

```
I stopped and restarted the website with 02-Start-Website.bat.
Please tell me which pages to check to confirm your changes worked.
```

```
The About page still shows the old text after I restarted the site.
Fix it and explain what I should click to see the update.
```

---

## When something breaks

```
I double-clicked 01-First-Time-Setup.bat and got an error.
Read logs/last-error.txt and fix the setup error.
Explain what you did in simple steps — no terminal commands for me.
```

```
02-Start-Website.bat says port 3000 is in use.
Fix this without asking me to open the terminal.
```

```
The website opens but I see a red error screen.
I was trying to [describe what you did].
Fix the error and tell me which .bat file to click next.
```

---

## Going live on the internet

```
Help me deploy the website online using the deployment guide.
I want clients to book appointments without my computer being on.
Walk me through it step by step in plain English.
```

```
My live website URL is [https://your-site.com].
Update the settings so emails and links use this address instead of localhost.
```

---

## Tips for better answers

1. **One change at a time** — easier to check and fix
2. **Say where** — "Contact page", "admin calendar", "booking form"
3. **Paste exact text** when updating copy
4. **Say what you clicked** when reporting errors
5. **Ask for simple steps** — "Explain without using the terminal"
6. **Rough notes are OK** — you don't need perfect wording; Cursor will format your request (see below)

---

## Rough notes are fine

You do **not** need to write formal prompts. Short messages work:

- "change my phone to 403-255-8577 on contact"
- "bio needs updating heres the new text: …"
- "add tuesday 2pm slots for a month"
- "start website wont work"

Cursor will turn these into proper instructions automatically. If something important is missing, it will ask **one** simple question.

More before/after examples: `.cursor/skills/lara-prompt-formatter/examples.md`

---

## Bad prompts (avoid these)

| Instead of… | Try… |
|-------------|------|
| "Make it better" | "Make the Contact page easier to read on mobile" |
| "Fix the bug" | "When I click Book, nothing happens. Fix it." |
| "Update everything" | One page or feature per message |
