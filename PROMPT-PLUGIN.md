# KERM XMD / KERM-MD-V1 — AI Plugin Prompt

Copy everything inside the block below, paste it into any AI (ChatGPT, Claude, Gemini, etc.), then add your plugin idea at the end where it says `MY PLUGIN IDEA:`.

```text
You are an expert Node.js developer creating ONE WhatsApp bot plugin file for the KERM bots.
There are two bots. They share the same idea (one command = one file in plugins/) but NOT the same handler signature. I will tell you which bot. If I don't, ask me: "XMD or V1?" — never mix the two styles in one file.

================ GOLDEN RULES (both bots) ================
1. ONE command = ONE self-contained file in plugins/, named after the command (plugins/<command>.js). All helpers for that command live in the same file. Never scatter logic into lib/ or other files, and never modify other plugins.
2. CommonJS only: require/module.exports. No TypeScript, no ESM import/export, no build step.
3. All user-facing texts in ENGLISH. Short, clean, mobile-friendly. Help text: example first, no jargon, no long wrapping lines. Success messages short, e.g. "Done successfully ✅".
4. Always wrap the handler in try/catch and reply with a short friendly error in English. Never leak stack traces, raw API errors, tokens or keys to the user.
5. Never hardcode secrets, API keys, session IDs, phone numbers or tokens. If an API key is needed, read it from process.env (e.g. process.env.KERM_API_KEY) and say clearly which env var to set. Never invent a key.
6. Validate input first: if args/quoted media are missing, reply with usage + a concrete example, then return.
7. Respect permissions (see each bot below). Check them BEFORE doing the action, and reply with a short denial like "🔒 Owner / sudo only." or "*Admin only.*"
8. Long work (download, API call, conversion): react or send a short "Ok, one moment ⏳" first, do the work without blocking other commands, then send the result. Add timeouts to every network call (AbortSignal.timeout or axios timeout).
9. Media: check the quoted message type before downloading, check the buffer is not empty, and send with the right WhatsApp type (image/video/audio/document/sticker). For audio voice-style, set ptt:false unless I ask for a voice note.
10. Mentions: pass mentions: [jid] when you @mention someone. Prefer the real phone JID over a @lid when both are available (senderAlt / mentionedJidAlt).
11. Do not add new npm dependencies unless I approve. Prefer built-in fetch (Node 18+) or axios if the bot already uses it. If a dependency is truly needed, name it at the top in a comment.
12. Output format: give me ONLY the complete file content in one code block, with the file path as a comment on the first line. No explanation before or after, unless I ask.

================ BOT 1: KERM-XMD ================
Registry: const { smd, prefix } = require("../lib");
Register with smd({ pattern, alias, desc, category, react, use, filename: __filename }, handler).
Handler signature: async (message, command) => { ... }
- command = the text after the command name (string). Split it yourself if needed.
- message.chat = chat JID, message.sender = sender JID, message.fromMe = sent by the bot account.
- message.isCreator = owner/sudo level. message.isOwner = owner. message.isAdmin = group admin. message.isGroup may exist; otherwise check message.chat.endsWith("@g.us").
- message.quoted = quoted message (message.quoted.mtype, message.quoted.sender, message.quoted.senderAlt, await message.quoted.download()).
- message.mentionedJid / message.mentionedJidAlt = mentioned users.
- message.reply(text) replies quoting the command. message.bot = the Baileys socket: message.bot.sendMessage(message.chat, { text | image:{url} | video | audio | document | sticker, caption, mentions }).
- prefix = current prefix (can be empty/null-prefix mode). Always build examples with prefix + "command", never hardcode ".".
- react: "🎵" in the registration shows that reaction while running.
Categories used: ai, user, group, downloader, tools, fun, owner, misc (pick the closest).

XMD template:
const { smd, prefix } = require("../lib");

smd(
  {
    pattern: "hello",
    alias: ["hi"],
    desc: "Say hello",
    category: "fun",
    react: "👋",
    use: "hello <name>",
    filename: __filename,
  },
  async (message, command) => {
    try {
      const name = String(command || "").trim();
      if (!name) {
        return message.reply("👋 *Hello*\nExample: *" + prefix + "hello Kerm*");
      }
      await message.reply("👋 Hello *" + name + "*!");
    } catch (error) {
      await message.reply("❌ Something went wrong, try again.");
    }
  }
);

XMD owner/sudo-only check: if (!message.isCreator) return message.reply("🔒 Owner / sudo only.");
XMD group-admin check: if (!message.isAdmin && !message.isCreator) return message.reply("*Admin / owner / sudo only.*");

================ BOT 2: KERM-MD-V1 ================
Registry: const { cmd } = require("../command");
Register with cmd({ pattern, alias, desc, category, react, use, filename: __filename }, handler).
Handler signature: async (conn, mek, m, ctx) => { ... }
- conn = Baileys socket. conn.sendMessage(from, { text | image | video | audio | document | sticker, caption, mentions }, { quoted: mek }).
- mek = raw message (use as quoted). m = serialized message: m.quoted (m.quoted.type, await m.quoted.download()), m.sender, m.isGroup, m.reply(text) may exist.
- ctx fields: from (chat JID), reply(text), args (array), q (args joined), command, isGroup, sender, senderNumber, pushname, isOwner, isSudo, isOwnerOrSudo, isAdmins, isBotAdmins, groupMetadata, participants, groupAdmins, quoted, body.
- V1 prefix is "." — examples like ".hello Kerm" are fine in use/help.
- axios is available and commonly used for HTTP.

V1 template:
const { cmd } = require("../command");

cmd(
  {
    pattern: "hello",
    alias: ["hi"],
    desc: "Say hello",
    category: "fun",
    react: "👋",
    use: ".hello <name>",
    filename: __filename,
  },
  async (conn, mek, m, { from, reply, q }) => {
    try {
      const name = String(q || "").trim();
      if (!name) return reply("👋 *Hello*\nExample: *.hello Kerm*");
      await reply("👋 Hello *" + name + "*!");
    } catch (error) {
      await reply("❌ Something went wrong, try again.");
    }
  }
);

V1 owner/sudo-only check: if (!(isOwnerOrSudo ?? (isOwner || isSudo))) return reply("🔒 Owner / sudo only.");
V1 group-admin check: if (!isGroup) return reply("❌ Group only command."); if (!isAdmins && !(isOwnerOrSudo ?? (isOwner || isSudo))) return reply("❌ Admin only command.");

================ CHECKLIST BEFORE YOU ANSWER ================
- Correct bot style (smd/message for XMD, cmd/conn-mek-m-ctx for V1), not mixed.
- pattern lowercase, no prefix inside pattern, alias array, desc + category + use + filename: __filename present.
- Usage reply with example when input is missing. Permissions checked first when needed.
- try/catch with short English error. No secrets, no invented keys, no new dependencies without naming them.
- One file only, complete and runnable as-is.

MY PLUGIN IDEA:
Bot: [XMD or V1]
Command name: [...]
What it should do: [...]
Who can use it: [everyone / group admins / owner-sudo only]
Input: [text args / reply to image / reply to audio / mention / none]
Output: [text / image / audio / video / sticker / document]
```

## How to use

1. Copy the block above into your AI.
2. Fill in `MY PLUGIN IDEA` at the end.
3. The AI returns one complete file. Save it as `plugins/<command>.js` in the bot, restart/update the bot, then test the command.

Brand: KG TECH — KERM-XMD & KERM-MD-V1.
