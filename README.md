# loreapplication.github.io

The root of `https://loreapplication.github.io/`. It exists for one file:
`.well-known/apple-app-site-association`, which tells iOS which Lore pages open the Lore app
(Universal Links). Apple reads it only from the root of the domain, so it can't live in the
`Lore` repo's `gh-pages` branch, which serves `/Lore/`.

- App: `84B3JYWRP9.com.noahbutler.LoreApp` (Team ID and bundle ID from `LoreApp.xcodeproj`).
- Opens the app: `/Lore/reset-password.html` (password reset) and `/Lore/invite*` (invite and night links).
- `.nojekyll` is needed: without it GitHub Pages skips folders that start with a dot.
- The file has no extension and must be served with no redirect. GitHub Pages serves it as
  `application/octet-stream`, which iOS accepts.

The same file is kept in the Lore repo at `docs/password-reset-site/apple-app-site-association`;
change both together. See `docs/universal-links.md` and `docs/password-reset.md` there.

The Lore site itself (`/Lore/`: invite page, privacy policy, terms) is the `gh-pages` branch of
LoreApplication/Lore and keeps working beneath this one.
