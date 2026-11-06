Alex: AI Developer Agent for Discord
Alex is a Discord bot that acts like a senior software engineer on your team. It is powered by Google Gemini. You give it a task in Discord, and it writes the code, tests it, debugs the errors, and reports back.
Features
• Lives inside your Discord server and works in a thread per task
• Writes clean, documented code from your requirements
• Runs tests and fixes errors on its own
• Accepts requirement changes mid-task
• Reports the final result back in the thread
Project Structure
• bot.py: the Discord bot and agent logic
• test-Gemini.py: a quick script to check that the Gemini API key works
• .env: your secret keys (never commit this file)
Requirements
• Python 3.10 or newer
• A Discord bot token
• A Google Gemini API key from Google AI Studio
• Docker (recommended, to run generated code safely)
Setup
1. Create a virtual environment: python3 -m venv venv
2. Activate it: source venv/bin/activate
3. Install libraries: pip install discord.py google-genai python-dotenv
4. Create a .env file with these two lines:
    ◦ DISCORD_BOT_TOKEN=your_discord_token
    ◦ GEMINI_API_KEY=your_gemini_key
5. Test your Gemini key: python test-Gemini.py
6. Start the bot: python bot.py
Usage
1. Invite the bot to your Discord server with permissions to send messages, read history, create public threads, and send messages in threads.
2. Type !task followed by what you want built, for example: !task build a REST API for invoices
3. Alex opens a thread and starts working.
4. To change requirements mid-way, just post a message in that thread.
Security
• Never commit your .env file, tokens, or API keys.
• Keep .env and venv/ listed in .gitignore.
• Regenerate any token that was ever shared or exposed.
Limitations
Passing tests prove only the tested behavior works. Have a human review important code before using it in production.
Part of CyberOx
This project lives in the CyberOx repository, our team's hub for software, AI agents, and automation tools.
