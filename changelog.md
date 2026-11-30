# Changelog

All notable changes, features, and fixes for this project are documented in this file.

---

## [Unreleased]

### Documentation

- Added Simplified Chinese project and contribution guides and bilingual feedback templates.

### Changed

- Keep background controls inactive while the quick launcher is open, label its search field, and return focus on dismissal. 快速启动器打开时停用背景控件，搜索框提供无障碍名称，关闭后恢复原焦点。

- The activity section links to the public profile when a star snapshot has a missing or invalid date or repository list. 星标快照缺少有效日期或仓库列表时，活动区会保留公开个人资料链接。

- Standardized workflow and job titles in `.github/workflows/deploy.yml` to Title Case.
- Use the dated public inventory shared with the profile for star counts and chart scope. Link directly to premove practice and describe GimSell’s inventory preview.

- Display the same dated public star history as the profile, with separate owner totals. Added VANTAGE with creator credit and updated FaceOff’s arena description.
- Restored the Star History chart section in `readme.md` and `src/main.ts`, replacing the embedded contribution hexagon block.
- Standardized documentation filenames (`readme.md`, `license`), security policy (`security.md`), `.gitignore` layout, and `.github/` templates.

### Fixed

- Restored the dynamic Star History chart (including `BigBrainDevBros/VANTAGE`) and live total stars counter in `src/main.ts` and `src/styles/main.css`.
- Updated the repository directory tree in `readme.md` to reference `public/favicon.jpg` and `public/manifest.webmanifest`.

---

## [1.0.0] - Initial Release

### Added

- **Personal Hub Site**: Initial Vite and TypeScript developer portfolio site with interactive project explorer, theme switching, and GitHub Pages deployment workflow.
