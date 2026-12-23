# youzertaleemi.github.io — موقع يوزر تعليمي

النسخة الستاتيك من موقع يوزر تعليمي، مستضافة مجانًا على GitHub Pages.
اللينك: https://youzertaleemi.github.io/

## What this repo is

The published site is the files at the repository root (`index.html`, `main.js`,
`main.css`, `kit.css`, `kit.js`, `assets/`, `favicon.svg`, fonts). GitHub Pages
serves them from `main` with HTTPS enforced. Nothing else runs here: no server,
no build step on GitHub, no cost.

The site is a single-page React app (Arabic, RTL) built from the Youzer Taalimi
File project with the Instinct Files kit (`@instinct/files` components + React),
so the standalone copy behaves like the hosted File at
https://files.instinct.com/i22v7dijfltv.

Design: the playful kid-friendly look (sky-blue background, mascots, coloured
subject cards, letter-badged quiz answers) comes from `src/App.tsx` +
`src/style.css` + `src/Mascots.tsx` in the source project.

## Rebuilding after a change

1. Get the project source (the hosted File revision):
   `tools file checkout --file-id file-01M936Q7YETXATB11WSF6S62H3 --path /downloads/site`
2. Install esbuild once: `cd /downloads/build && npm i esbuild`
3. Build: `node /downloads/build/build.mjs` (writes `/downloads/dist`)
4. Copy `dist/*` over this repo's root, commit, push to `main`.
5. Pages redeploys in about a minute. Verify https://youzertaleemi.github.io/

## Behaviour that must stay true

- Arabic and RTL throughout, playful colours, big touch targets, mobile first.
- Login screen: student name + school year only (no age, no password), then the
  subject cards. Name and grade are posted to Web3Forms on login; the chosen
  subject is posted once per visit when the student picks it.
- Web3Forms access key `d1cde9dc-d35e-4d8d-93c6-3778f70f8f98` emails the owner
  at yuossfwael2@gmail.com.
- The skip button ("تخطّي وادخل من غير بيانات") stays visible and sends nothing.
- The notice under the form stays honest: an external service sends the data,
  no "safe" or "only the owner sees it" claim.
- Inquiry and complaint buttons open wa.me/201149046914 with a prefilled message.
- Footer: © 2026 يوزر تعليمي / من إعداد وتطوير المبرمج يوسف وائل / سياسة الخصوصية
  and الشروط والأحكام open short honest panels.

## Account

GitHub account `youzertaleemi` (yuossfwael2@gmail.com). The password and a
deploy token are in the Instinct Vault; the token only needs the `repo` scope.
