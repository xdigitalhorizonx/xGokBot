# zGokBot

**Your AI coworkers, on your own machine.** A native Windows desktop app where you hire bots as teammates — they chat, run shell commands and files, drive a real browser, set up their own connectors, and run on schedules and file triggers. Every bot runs on **your own Claude subscription** via the local Claude Code CLI — no per-token bills.

Built by **Digital Horizon**.

---

## Install (Windows 10/11, 64-bit)

1. Go to the [**Releases**](https://github.com/xdigitalhorizonx/xGokBot/releases/latest) page.
2. Download **`zGokBot Setup 0.1.0.exe`**.
3. Double-click it. Windows SmartScreen will warn because the installer isn't code-signed yet — click **More info → Run anyway**. (This is expected for a fresh in-house app.)
4. Follow the installer, then launch **zGokBot**.

**Verify the download (optional).** In PowerShell:
```powershell
Get-FileHash "$HOME\Downloads\zGokBot Setup 0.1.0.exe" -Algorithm SHA256
```
It should equal:
```
D416F3C4393A33682E99C4EFA87FA9DDDF0965B99A9F62983BC824B9E5F0FB13
```

---

## Before it can do anything — the engine

zGokBot's bots run on the **Claude Code CLI** using your Claude subscription. You need it installed and signed in **once**:

1. Install Claude Code — https://www.claude.com/product/claude-code
2. Sign in from a terminal:
   ```
   claude
   ```
   Follow the login (a **Max** or **Pro** subscription is what powers the bots).

On first launch, zGokBot's setup checks for this automatically. If it says the engine is signed out, just run `claude` in a terminal, sign in, and click **Re-check**.

*(Optional)* A **Google Gemini API key** enables Teach Mode (watch-and-learn skills). You can add it during setup or later in **Settings → Teach Mode** — skip it if you don't need it.

---

## First run

- Setup walks you through: engine check → (optional) Gemini key → what you want help with → hire your first bot.
- Then you're in a 1:1 chat with your bot. Ask it to do something. It'll ask permission before anything risky (running commands, sending, posting, spending).

## What your bots can do

- **Chat & delegate** — one bot, or a roster that hands work to each other in group threads.
- **Run the computer** — shell + files in their own workspace (approval-gated).
- **Browse the web** — a real, DOM-aware browser that stays signed in; it asks you to finish any login itself and never handles your passwords.
- **Set up tools** — connectors (Gmail/AgentMail, GitHub, Slack, web search, and more) added conversationally; you approve the key, the bot never sees it.
- **Automate** — routines on a schedule, or triggers that fire when a file lands in a folder.

## Your data & safety

- Everything lives locally under `C:\dev\central-dogma-data` (bots, chats, files). Secrets are encrypted with Windows DPAPI and never shown to the model.
- Bots ask before anything destructive, outward-facing, or involving money. You can set **Always allow** and **Require approval** rules per bot in Settings.

---

*zGokBot v0.1.0 — first release. Report anything that breaks to Brandon.*
