# TalkPro site

TalkPro's public pages, served at **akanniola.com/talkpro** the same way as omaFIT's
(`omafit-waitlist`): this is its own Vercel project, and akanniola.com forwards `/talkpro` to it.

- `talkpro/index.html`: a short landing page
- `talkpro/support.html`, `privacy.html`, `terms.html`: support, privacy policy and terms of use
- `talkpro/styles.css`, `fonts/`, `logo.png`, `favicon.png`: the look (app colours, Plus Jakarta Sans)
- `vercel.json`: clean URLs (`/talkpro/privacy`), `/` redirects to `/talkpro`, and security headers. No scripts at all.

## Don't edit the pages by hand

The four HTML pages are generated from the TalkPro app's `src/content/legal.ts`, the same text the app shows in
Settings › About. Change the text there, then in the `talkpro` repo run:

```sh
npm run legal        # writes ../talkpro-site/talkpro/*.html
```

and commit and push this repo. Styles, fonts and images are edited here.

## Deploy (once)

1. Push this folder to its own GitHub repo, `talkpro-site`.
2. In Vercel: **Add New → Project**, import the repo. Framework preset: **Other**. No build command.
3. Open `https://<project>.vercel.app/talkpro` and check the pages.

## Serve it at akanniola.com/talkpro

In the **akanniola.com** project (`web_portfolio`), `vercel.json` already has these rewrites; if Vercel gave
this project a different domain than `talkpro-site-cu5g.vercel.app`, change it there:

```json
{ "source": "/talkpro", "destination": "https://talkpro-site-cu5g.vercel.app/talkpro" },
{ "source": "/talkpro/:path*", "destination": "https://talkpro-site-cu5g.vercel.app/talkpro/:path*" }
```

## Privacy

The privacy policy says the pages have no analytics, cookies or tracking. Keep it that way: don't add scripts or
third-party embeds (the Content-Security-Policy blocks them).
