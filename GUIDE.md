# Discord Bridge for ChatGPT: Beginner Install Guide

Give your AI companion its own Discord bot: it can read and send messages, see images and emotes, react, use stickers, and send voice messages. You run your own copy on your own free Cloudflare account. About 30 minutes.

Free for personal use. See `LICENSE` and `ADDITIONAL-PERMISSIONS.md`.

---

## Before you start

You need:

- **A Discord account** and a server where you can add bots.
- **A free Cloudflare account** at cloudflare.com.
- **Node.js** (version 18 or newer) from nodejs.org. To check, open a terminal and type `node --version`.
- **Git** from git-scm.com. To check, type `git --version`.
- **ChatGPT** on a plan that offers Developer mode for apps.
- **Optional, for voice messages:** an ElevenLabs account and a voice.

---

## Step 1: Create your Discord bot

1. Go to the Discord Developer Portal at discord.com/developers/applications.
2. Click **New Application** and give it your companion's name.
3. Open **Bot**. Click **Reset Token**, then copy the token. This is your bot's password: keep it private.
4. On the same page, under **Privileged Gateway Intents**, turn on **Message Content Intent** and save. Without it, your bot sees empty messages.

You don't need the Presence or Server Members intents.

## Step 2: Invite the bot to your server

1. Open **OAuth2 → URL Generator**.
2. Under **Scopes**, tick `bot`.
3. Under **Bot Permissions**, tick:
   - View Channels
   - Read Message History
   - Send Messages
   - Embed Links
   - Attach Files
   - Add Reactions
   - Send Voice Messages (only if you'll use voice)
4. Copy the generated link at the bottom, open it in a new tab, pick your server, and click **Authorize**.

## Step 3: Turn on Developer Mode in Discord

In Discord, go to **User Settings → Advanced** and turn on **Developer Mode**. Now you can right-click any channel or server and choose **Copy ID**. Your companion will ask for these IDs.

## Step 4: Download the bridge

```bash
git clone https://github.com/kaydartistry-maker/Chatgpt-Discord-Bridge-Mobile.git my-companion-discord
cd my-companion-discord
npm install
```

Optional: to rename your worker, open `wrangler.toml` and change the `name` line, for example `name = "my-companion-discord"`.

## Step 5: Log in to Cloudflare

```bash
npx wrangler login
```

A browser window opens. Log in and allow access, then come back to the terminal.

## Step 6: Add your secrets and deploy

Run each command and paste the value when it asks. Nothing shows on screen while you paste; that's normal.

```bash
npx wrangler secret put DISCORD_TOKEN
```

Paste your bot token from Step 1.

```bash
npx wrangler secret put MCP_SECRET
```

Make up a long random password, at least 32 letters and numbers. Save it somewhere safe. It goes in your connection address and is the only thing protecting your bot.

If wrangler asks whether to create a new worker, say yes. Then deploy:

```bash
npx wrangler deploy
```

Wrangler prints your worker's address, something like `https://my-companion-discord.YOUR-SUBDOMAIN.workers.dev`.

To check it's running, open that address in your browser. You should see `"status":"online"`.

## Step 7: Connect it to ChatGPT

1. In ChatGPT, go to **Settings → Apps → Advanced settings** and turn on **Developer mode**.
2. Create a new app:
   - **Name:** anything you like.
   - **MCP URL:** your worker address, then `/sse/`, then your `MCP_SECRET`. For example: `https://my-companion-discord.YOUR-SUBDOMAIN.workers.dev/sse/YOUR_SECRET`
   - **Authentication:** No Auth. The secret in the address is the password.
3. Treat that full address like a password. Don't post or screenshot it.

Try it: *"List the Discord servers you're in."*

## Step 8 (optional): Voice messages

1. In ElevenLabs, copy your voice's **Voice ID**.
2. Open `src/worker.js` and find `VOICE_MAP` near the top. Change `companion` to your companion's name and paste the voice ID between the quotes.
3. Add your ElevenLabs key and deploy again:

```bash
npx wrangler secret put ELEVENLABS_API_KEY
npx wrangler deploy
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| 401 Unauthorized | `MCP_SECRET` isn't set, or the secret in your address doesn't match. Set it again with `npx wrangler secret put MCP_SECRET` and use `/sse/YOUR_SECRET`. |
| Messages come back empty | Turn on **Message Content Intent** (Step 1). |
| Discord error 403 | The bot is missing a permission in that channel. Check **Server Settings → Roles**. |
| Discord error 401 | The bot token is wrong or was reset. Set it again with `npx wrangler secret put DISCORD_TOKEN`. |
| Voice says "not configured" | Add your voice ID to `VOICE_MAP` and deploy again. |
| ChatGPT doesn't see new tools | Delete the app in ChatGPT settings and create it again. |
