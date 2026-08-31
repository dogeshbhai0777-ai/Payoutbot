# MCFA Auto-Payout Bot

An all-in-one Discord bot for reward servers. It runs its own **ticket panel**, tracks **invites** automatically, and does **automatic Minecraft Full Access (MCFA) payouts** — no more handling 50 tickets a day by hand.

**The rule (configurable):** `4 invites = 1x MCFA`.

## What it does

1. You post a ticket panel with `/setup-panel`.
2. A member clicks **Open a Ticket** → the bot makes a private channel just for them.
3. Inside, the bot shows a menu asking which reward they want.
4. When they pick **Minecraft Full Access**, the bot:
   - checks they have enough valid invites,
   - pulls a **random** account from the stock you loaded,
   - posts it **in the ticket**,
   - **resets the claimer's invites back to 0** (default; can be changed to only deduct 4).
5. If stock runs out, admins get pinged in your log channel.

Invites are tracked automatically (with basic alt/fake protection and auto-decrement when an invited member leaves). You never touch it.

---

## 1. Create the bot (Discord Developer Portal)

1. Go to <https://discord.com/developers/applications> → **New Application**.
2. **Bot** tab → **Reset Token** → copy it. This is your `DISCORD_TOKEN`.
3. On the same **Bot** page, scroll to **Privileged Gateway Intents** and turn ON:
   - ✅ **Server Members Intent**  *(required for invite tracking)*
4. **General Information** tab → copy **Application ID** → this is your `CLIENT_ID`.
5. Invite the bot to your server. **OAuth2 → URL Generator**:
   - Scopes: `bot`, `applications.commands`
   - Bot Permissions: **Manage Server**, **Manage Channels**, **Manage Roles**, **View Channels**, **Send Messages**, **Embed Links**, **Read Message History**
   - Open the generated URL and add it to your server.

> **Server ID / Category ID / Role ID:** enable *Settings → Advanced → Developer Mode* in Discord, then right-click a server / category / role → **Copy ID**.

---

## 2. Configure

```bash
cp .env.example .env
```

Fill in `.env`:

| Variable | Required | What it is |
|---|---|---|
| `DISCORD_TOKEN` | ✅ | Bot token |
| `CLIENT_ID` | ✅ | Application ID |
| `GUILD_ID` | ✅ | Your server ID |
| `TICKET_CATEGORY_ID` | recommended | Category new tickets are created under |
| `ADMIN_ROLE_ID` | recommended | Staff role that sees every ticket + runs admin commands |
| `LOG_CHANNEL_ID` | recommended | Channel for payout logs + out-of-stock alerts |
| `REQUIRED_INVITES` | default `4` | Invites needed per MCFA |
| `CLAIM_MODE` | default `reset` | `reset` (all invites back to 0) or `deduct` (spend 4, keep extras) |
| `MIN_ACCOUNT_AGE_DAYS` | default `3` | Reject invites from brand-new alt accounts (0 = off) |

---

## 3. Install & run

Requires **Node.js 18+**.

```bash
npm install          # or: pnpm install
npm run deploy       # register the slash commands (run once, and again whenever commands change)
npm start            # start the bot
```

You should see `Logged in as ...` and `Ready.`

---

## 4. Use it

Admin commands (need the admin role or Manage Server):

- `/setup-panel` — post the ticket panel in the current channel.
- `/stock add` — opens a box; paste **many accounts, one per line** (`mail:pass`).
- `/stock addone account:mail:pass` — quickly add a single account.
- `/stock count` — how many accounts are left.
- `/stock clear` — wipe all unclaimed stock.
- `/invites add user amount` — grant bonus invites.
- `/invites remove user amount` — remove bonus invites.
- `/invites reset user` — set someone to 0.

Anyone:

- `/invites check [user]` — see invite counts.

**Typical setup:** load stock with `/stock add`, then `/setup-panel` in your tickets channel. Done.

---

## 5. Hosting (keep it online 24/7)

The bot stores everything in a single SQLite file at `data/bot.db`. Pick a host with **persistent disk** so your stock and invite counts survive restarts.

### Railway (recommended — full step-by-step)

This repo already includes `railway.json` and `nixpacks.toml`, so Railway auto-detects everything. You do **not** run any commands yourself — `npm start` registers the slash commands and boots the bot on every deploy.

1. **Push to GitHub.** Create a new repo and push this folder to it.
2. **Create the project.** On <https://railway.app> → **New Project → Deploy from GitHub repo** → pick your repo. The first build will run automatically.
3. **Add a Volume (critical — do this or your stock is wiped on every redeploy).**
   - Open your service → **Variables/Settings → Volumes → New Volume**.
   - Set the **Mount path** to `/data`.
4. **Add environment variables.** Service → **Variables → Raw Editor**, paste your values from `.env`, and add this one so the database lives on the volume:
   ```
   DATABASE_FILE=/data/bot.db
   ```
   (Set `DISCORD_TOKEN`, `CLIENT_ID`, `GUILD_ID`, and the optional IDs here too. Do **not** upload your `.env` file — Railway uses these variables.)
5. **Redeploy.** Railway → **Deployments → Redeploy**. Watch the logs; you should see `Logged in as ...` then `Ready.`
6. In Discord run `/setup-panel` in your tickets channel and load accounts with `/stock add`.

That's it — the bot stays online 24/7 and restarts automatically on failure.

### Render
- New **Background Worker**, build `npm install`, start `npm start`, add a **Disk** mounted at `/app/data`, and set the env vars.

### VPS (Ubuntu, most control)
```bash
sudo apt update && sudo apt install -y nodejs npm
git clone <your-repo> && cd <your-repo>
npm install
cp .env.example .env && nano .env     # paste your values
npm run deploy
npm i -g pm2
pm2 start src/index.js --name mcfa-bot
pm2 save && pm2 startup                # auto-restart on reboot
```

> On free/ephemeral hosts without a persistent disk, point `DATABASE_FILE` to a mounted volume, or the stock/invites reset on every deploy.

---

## Notes & safety

- Accounts are posted **inside the private ticket channel** (only the claimer + staff can see it), as you requested.
- The payout is **atomic**: two people clicking at the same moment can never receive the same account or double-spend the last one in stock.
- The database file (`data/`) is git-ignored so you never accidentally commit your account stock.
- Tell users to change the account's email/password immediately — the bot reminds them in the payout message.
