# Setup (once, use the browser in desktop mode on your phone)

1. **GitHub** (free): make a new PUBLIC repository. Add these files with "Add file > Create new file",
   using the same names, including `.github/workflows/studio.yml`.
   Public means anyone can see your code and videos waiting for approval. Keys in Secrets stay hidden.
2. **Gemini key:** aistudio.google.com > Get API key. Secret: `GEMINI_API_KEY`.
3. **Telegram:** message @BotFather, send /newbot. Secret: `TELEGRAM_TOKEN`.
   Send your bot "hi", open `https://api.telegram.org/bot<TOKEN>/getUpdates`,
   copy the number after `"chat":{"id":`. Secret: `TELEGRAM_CHAT_ID`.
4. **YouTube:** console.cloud.google.com > new project > enable "YouTube Data API v3".
   OAuth consent screen: External, then **Publish app** (in Testing the login dies after 7 days).
   Credentials > OAuth client ID > Web application, redirect URI
   `https://developers.google.com/oauthplayground`. Secrets: `YT_CLIENT_ID`, `YT_CLIENT_SECRET`.
   Open developers.google.com/oauthplayground > gear > "Use your own OAuth credentials".
   Scopes: `https://www.googleapis.com/auth/youtube.upload https://www.googleapis.com/auth/youtube.readonly`
   Authorize, exchange the code, copy the refresh token. Secret: `YT_REFRESH_TOKEN`.
5. **Instagram (do later):** switch to a Creator account. At developers.facebook.com create an app,
   add Instagram API with Instagram Login, generate a token for your account.
   Secrets: `IG_TOKEN`, `IG_USER_ID`. The token expires in about 60 days; make a new one then.

Secrets go in repo Settings > Secrets and variables > Actions.

## Start
Actions tab > studio > Run workflow > make. The video arrives on Telegram. Tap Post it or Reject.
Posting happens at the next check, usually within 30 to 60 minutes (GitHub can be late).
To post now: Run workflow > check.

Change your topic in `studio.yml` (NICHE). The on-screen font supports English.

GitHub pauses schedules in a public repo after 60 days with no repository activity. Re-enable in the Actions tab.
Instagram posting and the live accounts are untested. Do one YouTube test first and check it shows as public.
