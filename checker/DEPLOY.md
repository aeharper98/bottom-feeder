# Turning on the AI answer check

The game works without this: it just checks answers against its built-in list.
With it, answers that aren't on the list get a second look from Claude Haiku 5.5,
the cheapest Claude model (about $0.0001 per check; repeat answers are free).

## 1. Get an Anthropic API key (and cap the spending)
1. Go to https://console.anthropic.com and sign in (this is separate from your
   Claude subscription; it bills by use).
2. Add a few dollars of credit under **Billing**.
3. Under **Limits**, set a monthly spend limit (for example $5). This is the
   safety net: the game can never cost more than this.
4. Under **API Keys**, create a key named `bottom-feeder`. Copy it. You only
   see it once. Don't paste it anywhere except step 2.5 below.

## 2. Create the Cloudflare Worker
1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Create Worker**.
2. Name it `bottom-feeder-check`, then **Deploy**.
3. **Edit code**: delete what's there, paste all of `worker.js`, **Deploy**.
4. Note the Worker's address, like
   `https://bottom-feeder-check.<your-subdomain>.workers.dev`.
5. **Settings → Variables and Secrets → Add**: type **Secret**, name
   `ANTHROPIC_API_KEY`, value = the key from step 1. Save.

## 3. Point the game at it
In `index.html`, set `const CHECK_URL="https://bottom-feeder-check.<your-subdomain>.workers.dev";`
and push. (Or just tell Claude the Worker address.)
