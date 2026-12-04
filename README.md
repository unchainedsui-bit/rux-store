# RUX Store V4

Upgrade of V3, same artwork and deployment. Adds platform username to orders, admin login as `mrobylix`, manual fulfillment and Discord notification bridge. No real payment or Discord connection has been tested. No direct live Robux resale is supported. Direct Robux workflow is sandbox-only; real Roblox purchases link to Roblox. Live gift-card sales require eligible merchant and legitimate authorized supply. Roblux cards need pre-issued codes and working redemption on Roblux.

## Website update
1. Extract ZIP, upload contents to existing GitHub repo, preserving directories. Railway redeploys. Website start command `npm start` (Node 22+). No npm dependencies for web server.
2. Keep `PUBLIC_ORIGIN` set to exact HTTPS domain, no trailing slash. Attach Railway volume at `/data`; set `DATA_DIR=/data`. Keep existing storage files; same V3 filenames.
3. Generate TWO different random secrets, once per secret: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.
4. Set `ADMIN_TOKEN` to first secret; set `DISCORD_BRIDGE_TOKEN` to second. Set `SUPPORT_EMAIL` to your business support address. Never upload actual secrets to GitHub. Do not put tokens in screenshots or customer messages.
5. Keep `PAYPAL_MODE=sandbox` for testing and use sandbox client ID and secret from PayPal Developer Dashboard. Merchant must be eligible; no real money in sandbox. See `.env.example` for other settings. Do not use live credentials for testing. Roblox gift-card test checkout requires authorized supply setting; live Roblox cards need authorization and actual fulfillment. Roblux cards require working redemption and legitimate product for live sales.
6. Admin: visit `/admin`, sign in with username `mrobylix` and password equal to `ADMIN_TOKEN`. Refresh to view paid orders. The customer username is visible here only. Sandbox orders can be marked delivered for testing without codes or real currency. Live eligible gift-card orders require valid pre-issued codes in listed order; these appear in private customer tracking after delivery. Do not mark delivered before actual fulfillment.
7. Customers select eligible products, enter platform username and email, approve payment on PayPal and return to confirm capture. Save order ID and tracking key privately. Payment status is verified server-side. Roblox and Roblux products cannot be combined in one order. Live direct Robux checkout remains unavailable. `/start` opens the storefront.

## Discord bot (separate process)
1. Open https://discord.com/developers/applications, New Application, Bot. Create bot and copy token privately. Use installation/OAuth2 with bot + applications.commands scopes, and View Channels, Manage Channels, Send Messages, Embed Links, Read Message History permissions. Do not grant Administrator. Invite to your server. No privileged intents required.
2. Enable Developer Mode in Discord settings > Advanced. Right click your server, Copy Server ID. Right click your own Discord profile, Copy User ID. You must be the server owner for `/start`.
3. Run on your computer first (Python 3.11+): open CMD in `discord-bot` directory, `py -m pip install -r requirements.txt`. Set the five environment variables using CMD syntax `set "NAME=value"` (see below), then `py bot.py`. For 24/7 host the bot separately from the website; use a Python service (root directory `/discord-bot`, start `python bot.py`, install requirements). No public web domain needed for bot.

Bot variables (set privately on the bot host):
- `DISCORD_BOT_TOKEN`: Discord developer bot token.
- `DISCORD_BRIDGE_TOKEN`: exactly the same second random secret as website variable.
- `DISCORD_GUILD_ID`: server ID.
- `DISCORD_OWNER_ID`: your Discord user ID (not your Roblox username).
- `STORE_URL`: exact public HTTPS store URL.

4. Once connected, run `/start` in configured server as owner. It creates a private staff logs channel and store information channel. `/website` returns store and tracking links. `/status` tests bridge (owner only). No commands in other guilds. Re-running setup reuses suitable private channels; it never deletes existing channels. Server administrators can bypass channel permission restrictions as usual.
5. Bot polls for durable payment/delivery events approximately every 20 seconds, acknowledges after posting; events may duplicate if posting succeeds but acknowledgement fails. Events contain order ID, status, product, total and mode only, never email, username, tracking key or codes. Keep logs private. If bot offline, events remain queued until it connects. Use one bot instance and one website instance. Switching payment modes changes active order storage and event queue.

## Testing and limitations
- Node syntax and local HTTP smoke test; Python syntax check. PayPal and Discord live APIs not tested. No webhooks/refund automation or automatic delivery. Customer must return and confirm capture. Manually reconcile payments on PayPal dashboard; never ask a customer to pay again for an uncertain payment.
- Website admin uses a strong token and fixed username, not Roblox login. Customers cannot access merchant records. Old orders may have no username. Protect data volume and keep backups; the site stores private codes and order records. No automatic account verification; check recipient details before fulfillment.
- Direct Robux live sales are disallowed by the current store configuration; see Roblox terms at https://en.help.roblox.com/hc/en-us/articles/115004647846-Roblox-Terms-of-Use .
