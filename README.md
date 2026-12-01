# redink.games

The Red Ink Games website: plain HTML, hosted free on GitHub Pages.

- `index.html`: studio home
- `lexorum/`: Lexorum page, plus `privacy/` and `support/`
- `app-ads.txt`: list of authorised ad sellers for all apps (needs the AdMob publisher ID)
- `CNAME`: tells GitHub Pages the site lives at redink.games

To add a new app later: copy the `lexorum` folder, rename it, edit the text, and add a card to `index.html`.

## Publishing

1. On github.com, create a public repository called `redink.games`.
2. "uploading an existing file": drag in everything from this folder (keep the folder structure), then Commit.
3. Repository Settings → Pages: Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
4. Settings → Pages → Custom domain: `redink.games`, Save. Tick "Enforce HTTPS" once it's offered.
5. In Cloudflare → redink.games → DNS, add these records (Proxy status: DNS only, grey cloud):
   - `A` `@` `185.199.108.153`
   - `A` `@` `185.199.109.153`
   - `A` `@` `185.199.110.153`
   - `A` `@` `185.199.111.153`
   - `CNAME` `www` `<your-github-username>.github.io`
6. Wait 10–60 minutes, then open https://redink.games.

## Links for App Store Connect

- Privacy policy: https://redink.games/lexorum/privacy/
- Support: https://redink.games/lexorum/support/
- Marketing/developer website: https://redink.games
