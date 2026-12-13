# omaVOX site

(Renamed from TalkPro on 2026-12-13; the repo was `talkpro-site`.)

omaVOX's public pages, served at **akanniola.com/omavox** the same way as omaFIT's
(`omafit-waitlist`): this is its own Vercel project, and akanniola.com forwards `/omavox` to it.

- `omavox/index.html`: a short landing page
- `omavox/support.html`, `privacy.html`, `terms.html`: support, privacy policy and terms of use
- `omavox/styles.css`, `fonts/`, `logo.png`, `favicon.png`: the look (app colours, Plus Jakarta Sans)
- `vercel.json`: clean URLs (`/omavox/privacy`), `/` redirects to `/omavox`, and security headers. No scripts at all.

## Don't edit the pages by hand

The four HTML pages are generated from the omaVOX app's `src/content/legal.ts`, the same text the app shows in
Settings › About. Change the text there, then in the `omavox` repo run:

```sh
npm run legal        # writes ../omavox-site/omavox/*.html
```

and commit and push this repo. Styles, fonts and images are edited here.

## Deploy (once)

1. Push this folder to its own GitHub repo, `omavox-site`.
2. In Vercel: **Add New → Project**, import the repo. Framework preset: **Other**. No build command.
3. Open `https://<project>.vercel.app/omavox` and check the pages.

## Serve it at akanniola.com/omavox

In the **akanniola.com** project (`web_portfolio`), `vercel.json` already has these rewrites; if Vercel gave
this project a different domain than `talkpro-site-cu5g.vercel.app`, change it there:

```json
{ "source": "/omavox", "destination": "https://talkpro-site-cu5g.vercel.app/omavox" },
{ "source": "/omavox/:path*", "destination": "https://talkpro-site-cu5g.vercel.app/omavox/:path*" }
```

## Privacy

The privacy policy says the pages have no analytics, cookies or tracking. Keep it that way: don't add scripts or
third-party embeds (the Content-Security-Policy blocks them).
