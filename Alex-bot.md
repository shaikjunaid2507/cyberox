# Alex: AI Assistant for Discord

Alex is an AI assistant in your Discord server, like Claude or ChatGPT, who is also a senior software engineer. You can ask him anything. When you ask him to build something, he writes the code and its tests, runs the tests in Docker, fixes errors by himself and sends you the finished file.

**Version 3**, updated 28 Nov 2026. Powered by Google Gemini (free tier).

---

## What Alex can do

| Feature | What it means |
|---|---|
| Chat about anything | Questions, explanations, writing, ideas, plans, code reviews |
| Memory | Remembers the last 30 messages in each channel, so follow-up questions work |
| Reads attachments | Screenshots, images, PDFs, and code or text files |
| Builds tested code | Writes Python, tests it in Docker, fixes errors (up to 5 attempts) and sends the file |
| Decides for himself | Knows when you want an answer and when you want a working program |
| Mid-way changes | Add requirements while he's building and he includes them |
| Edits finished work | Tell him what to change and he updates and re-tests the same project |
| Multi-file projects | Sends `solution.py`, or `project.zip` for bigger projects |
| Works in DMs | Message him directly, no @mention needed |

---

## How it works

```
You (Discord) ──> Alex (bot.py on your PC) ──> Gemini decides: chat or build?
                                                  │
                     chat ────────────────────────┴──> answer sent to Discord
                     build ──> Gemini writes code + tests
                                 ──> Docker runs the tests
                                       ├─ pass ──> file sent to Discord
                                       └─ fail ──> error log back to Gemini, try again (max 5)
```

---

## What you need

- Windows with **WSL (Ubuntu)** installed
- **Docker Desktop**, with WSL integration switched on for Ubuntu (Settings → Resources → WSL Integration)
- A **Discord bot token** from the Discord Developer Portal, with the bot invited to your server and **Message Content Intent** enabled
- A free **Gemini API key** from https://aistudio.google.com/apikey
- The `alex-bot` folder with `bot.py` and the `venv` virtual environment

---

## Installing or updating Alex

1. **Download** the new `bot.py` to your Windows **Downloads** folder. If an old `bot.py` is already there, delete it first, so the new one isn't renamed `bot (1).py`.

2. **Open Docker Desktop** and wait until it says it's running.

3. **Open the Ubuntu terminal.** If Alex is running, press **Ctrl+C** to stop him.

4. **Find your Windows username:**
   ```
   ls /mnt/c/Users
   ```
   Yours is the name that isn't `Public`, `Default` or `All Users`.

5. **Back up the current version:**
   ```
   cp ~/alex-bot/bot.py ~/alex-bot/bot_v1.py
   ```

6. **Copy in the new version.** Replace `YOUR-NAME` with your Windows username:
   ```
   cp /mnt/c/Users/YOUR-NAME/Downloads/bot.py ~/alex-bot/bot.py
   ```

7. **Check it:**
   ```
   head -3 ~/alex-bot/bot.py
   ```
   It should say **"Alex v3 - an AI assistant for your Discord server…"**

> Copy the file this way rather than pasting code into the terminal. Pasting breaks the indentation.

**To go back to the old version:** `cp ~/alex-bot/bot_v1.py ~/alex-bot/bot.py`

---

## Starting Alex (every time)

1. Open **Docker Desktop** and wait until it's running.
2. Open the **Ubuntu** terminal.
3. Run, one at a time:
   ```
   cd ~/alex-bot
   source venv/bin/activate
   python3 bot.py
   ```
4. Wait for **"Alex is online as …"**. If you also see **"WARNING: Docker problem"**, fix Docker first (see Troubleshooting). Chat still works, but code can't be tested.
5. **Keep this terminal open.** Closing it or shutting down the PC takes Alex offline.

**To stop Alex:** press **Ctrl+C** in that terminal.

---

## Using Alex in Discord

**Reaching him**
- In a server: type `@`, **pick Alex from the pop-up list** (his name turns blue), then your message. Or reply to one of his messages.
- In a DM: just type.

**Examples**

| You say | Alex does |
|---|---|
| `@Alex what's the difference between a list and a tuple?` | Answers in chat |
| `@Alex` + a screenshot of an error | Reads it and explains the fix |
| `@Alex write an email to a client about a project delay` | Drafts it in chat |
| `@Alex build a script that renames photos in a folder by date` | Builds, tests and sends the file |
| `@Alex also skip video files` (while he's building) | Adds it to the requirements |
| `@Alex make it also print how many files were renamed` (after delivery) | Updates and re-tests the project |

**Commands** (type these without @mentioning him)

| Command | What it does |
|---|---|
| `!help` | Shows what Alex can do |
| `!status` | Shows the current job and attempt number |
| `!cancel` | Stops the current coding job |
| `!reset` | Makes Alex forget this channel's conversation |

---

## Running the code Alex sends

**`solution.py`**
1. Download it from Discord (it goes to Windows Downloads).
2. In Ubuntu:
   ```
   cd /mnt/c/Users/YOUR-NAME/Downloads
   python3 solution.py
   ```
If the file only defines a function, nothing will print. Ask Alex for a program that prints a result.

**`project.zip`**
```
cd /mnt/c/Users/YOUR-NAME/Downloads
unzip project.zip -d project && cd project
pip install -r requirements.txt
python3 solution.py
```

---

## Saved settings

Your keys are saved at the end of `~/.bashrc`, so every new terminal remembers them:

```
export DISCORD_BOT_TOKEN=your-token
export GEMINI_API_KEY=your-key
export GEMINI_MODEL=gemini-3.5-flash-lite
```

**Optional settings**

| Setting | What it does | Default |
|---|---|---|
| `GEMINI_FALLBACK_MODEL` | Backup model used when the main one is busy | none |
| `ALEX_MAX_ATTEMPTS` | Write-test-fix rounds per coding job | 5 |
| `ALEX_MEMORY` | Messages remembered per channel | 30 |

To add one, for example a fallback model (use a model ID from AI Studio's "Get code"):
```
echo 'export GEMINI_FALLBACK_MODEL=your-second-model-id' >> ~/.bashrc
source ~/.bashrc
```

**To change a setting:** run `nano ~/.bashrc`, press **Alt + /** to jump to the bottom, edit the line, save with **Ctrl+O**, **Enter**, **Ctrl+X**, then run `source ~/.bashrc`.

Never share your token or key in Discord or anywhere public.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError: No module named discord` | Run `source venv/bin/activate` first |
| Alex doesn't reply at all | Check the bot terminal is running and you picked Alex from the @ list |
| Alex says "I can't test code right now" | Open Docker Desktop and wait until it's running; the message says which fix applies |
| Alex seems stuck | Send `!status`, and read the last terminal line. Send `!cancel` to stop |
| "Something went wrong" in Discord | The full error is in the terminal under **CRASHED**; read its last line |
| `404 / NOT_FOUND` in the terminal | Wrong model name. Check `echo $GEMINI_MODEL` and fix it in `~/.bashrc` |
| `503 / UNAVAILABLE` or "Gemini busy, waiting" | Google's servers are busy. Alex retries by himself; if it keeps happening, set `GEMINI_FALLBACK_MODEL` |
| `429` / rate limit | Free-tier limit reached. Alex retries; daily limits reset at midnight Pacific time (1:30 pm IST) |
| `docker: command not found` | Open Docker Desktop and enable WSL Integration for Ubuntu |
| `permission denied ... docker.sock` | Run `sudo usermod -aG docker $USER`, then close and reopen the terminal |
| `unexpected EOF while looking for matching` | A line in `~/.bashrc` has a stray quote. Find it with `sed -n 'NUMBERp' ~/.bashrc`, fix it with `sed -i 'NUMBERs/"//g' ~/.bashrc` |
| Indentation error in `bot.py` | Don't paste code; copy the downloaded file (see Installing or updating Alex) |

---

## Important notes

- **Privacy:** on Gemini's free tier, Google may use your messages to improve its products. Don't send confidential company code, passwords or client data.
- **Limits:** every message to Alex uses at least one Gemini request, so a busy chat reaches the free daily limit sooner.
- **Memory** lives in the running program. Restarting Alex clears it; `!reset` clears one channel.
- **Code language:** Alex chats about any language, but the code he builds and tests is Python.
- **24/7:** Alex runs only while your PC and the terminal are on. For always-on running you need an always-on server (your own, or a cloud server such as Oracle Cloud Always Free, which needs a card for verification).
