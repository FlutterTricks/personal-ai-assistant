Set up the "Personal AI Assistant" skill for me in Antigravity:

1. Check my installed plugins and connected accounts (`list_plugin_accounts`). If the official Gmail and Google Calendar plugins aren't installed and signed in yet, search the Marketplace for `gmail` and `gcalendar`, show me the plugin cards so I can add and sign in, and wait for me to finish. (Optionally suggest Google Drive or Notion too.)

2. Install the global skill from GitHub:
   - Fetch the raw file at: https://raw.githubusercontent.com/FlutterTricks/personal-ai-assistant/main/SKILL.md
   - Save it to `~/.gemini/config/skills/personal-ai-assistant/SKILL.md` (resolving `~` to my OS home directory, creating parent folders if needed).
   - Verify the file exists and has valid YAML frontmatter (`name: personal-ai-assistant`).

3. Personalize my AI:
   - Ask me what I want to name my AI assistant (e.g., Jarvis, Friday, Alfred, Nova, or any custom name) and what tone I prefer.
   - Save my choice to `~/.gemini/config/skills/personal-ai-assistant/persona.json` as `{"ai_name": "...", "tone": "..."}`.

4. Once everything is saved and connected, tell me to open a New Conversation and test it by saying: "Hey <my AI's name>, what's new?"

5. Also ask if I want to schedule a daily morning briefing automatically using `/automation`.
