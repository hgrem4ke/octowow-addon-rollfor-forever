# Changelog

## 2026-12-26 — Forever client fixes

- RaidRes exports (plain JSON) can be imported, as well as compressed softres.it exports.
- Reserved items are printed with their name and link instead of a bare item code.
- No more Lua errors on values the client hides (chat messages, sender names, target name and GUID). Hidden chat messages are ignored, so a hidden roll would not be counted.

## 2026-12-25 — Initial import

- Files imported exactly as installed on OctoWoW Forever.
- Backup files (`*.luabck*`, `*.bak`) are not part of the repository.
- Added an English README describing how the addon works.
