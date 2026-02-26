# Changelog

## [1.5.0] — 2026-02-26

### Added
- `/siteskills:install` slash command — install any skill from the marketplace
- `/siteskills:search` slash command — search the marketplace from within Claude
- `author.url`, `homepage`, `repository`, `license`, `keywords` to plugin.json

### Changed
- SKILL.md frontmatter now uses only the 4 officially supported fields (`name`, `description`, `compatibility`, `allowed-tools`) — removed `target-domains`, `tags`, `categories`, `version`, `license` which were rejected by the validator
- Skill descriptions rewritten to be more specific about when to invoke each skill

## [1.0.0] — 2026-02-21

### Added
- Initial release with 7 skills: caniuse, mdn-web-docs, crates-io, pypi, pub-dev, hacker-news, web-browsing
- Covers the most common developer reference sites
- Universal web-browsing skill as fallback for any unrecognized site
