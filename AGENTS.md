# dsh-locale-ko — Agent Notes

Unofficial Korean UI language pack bundle (`dsh-plugin-locale-ko`) for DeepSeek Harness (DSH 0.2+, official desktop app and `npx dsh web`). Legacy 0.1.x / Microsoft Store support has been dropped.

## Build and Sync

- Always run `git pull` before starting work—the repository may be updated across sessions.
- Source files live in `src/` (`ko-dict.json`, `ko-static.json`, `client.template.js`) and `locale/{en,zh,ko}.json`.
- Rebuild `lib/client.js` after editing dictionaries or template:
  - `node src/build.mjs`
  - `KO_DEBUG=1 node src/build.mjs` (exposes `window.__KO_LOCALE__` for inspecting loaded dictionaries)
- When refreshing keys for a new DSH release, inspect both default-loaded namespaces and lazily loaded dictionaries in `node_modules/@deepseek-ai/*/lib/*.js`, plus plugin metadata in `locale/en*.json`.

## Localization Rules

- Keep product names, model names, feature names, tier/grade names, permission mode names (`Read Only`, `Workspace Write`, `Full access`), and technical identifiers in their original English spelling—do not translate them by dictionary meaning, and do not add Hangul transliterations or parenthetical glosses.
- Translate ordinary-sense UI text naturally for context.
- Keep `README.md` without a translation-principles section (intentional).

## Safety and Conventions

- Never modify or range-delete app-managed configuration files (such as `~/.dsh/profiles/*/cordis.patch.yml`); if any script touches an app-managed YAML/JSON file, edit only its own exact lines, diff before and after, and validate syntax.
- Never add `Co-Authored-By:` AI trailers to commits or AI-generated footers to PR descriptions. Commit solely under the repository's configured git author identity.
- Write every user-facing reply and summary in Korean; keep code and English documentation in their existing language.
- On Windows, delete user files/folders via the Recycle Bin rather than permanent removal (tracked `git rm` and self-created temporary files are exempt).
