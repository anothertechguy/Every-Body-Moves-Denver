# Every Body Moves

GitHub: `anothertechguy/Every-Body-Moves-Denver`. Facts below were checked on 2026-12-11; re-check anything marked NOT CONFIRMED before relying on it.

- **Live address:** https://everybodymovesco.com and www (responded 2026-12-11)
- **Hosting:** Cloudflare Pages project `every-body-moves-denver`, connected to this GitHub repo. The contact form runs from `functions/`. This repo is PUBLIC, and an older public copy is still served at https://anothertechguy.github.io/Every-Body-Moves-Denver/ from the `gh-pages` branch.
- **How it goes live:** A push to GitHub deploys it automatically. Treat every push to `main` as live. Read `DEPLOY.md` first.
- **Build:** `npm install`, then `npm run build` (it also inlines CSS and writes the sitemap). `npm run test:contact` tests the contact form.

## Rules (client site)

- Do not push, deploy or publish from this project unless Sean says so in the current conversation. Committing locally is fine.
- Before asking, build it, check the result, and tell Sean in plain words what will change on the live site.
- After a deploy, open the live address and confirm the change is there.
- Do not change client content (prices, names, phone numbers, photos, legal text) without Sean's word.
- Never delete anything permanently.
