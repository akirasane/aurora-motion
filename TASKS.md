## 2026-12-08 Use IBM Plex fonts (Mono for code, Sans Thai for text)

- [x] Install IBM Plex Mono for the current user
- [x] Update VS Code settings.json
- [x] Update .crossnote/style.less and media/mpe-style.less
- [ ] User checks the result after restarting VS Code

Open: not yet verified on screen. Next step: restart VS Code and check editor, terminal and Ctrl+Shift+V.

## 2026-12-08 Pack theme, fonts and styles into one installable bundle

- [x] package.json 0.7.0 with configurationDefaults (fonts, motion)
- [x] install.ps1 and a test for it (passes in PowerShell 7 and 5.1)
- [x] Bundle fonts with their OFL licenses
- [x] Build vsix and zip, update README

Open: full install (fonts, extensions) not run on a clean machine; 0.7.0 not installed here. Next step: try dist/aurora-bundle-0.7.0.zip on another machine or user account.

## 2026-12-08 Reset VS Code before a trial install

- [x] Back up, then remove theme, effects patch, font settings, preview style and IBM Plex Mono
- [ ] User runs install.ps1 from vscode-themes\install-test and checks the result

## 2026-12-08 Prepare a public Marketplace build (vscode-themes\aurora-public)

- [x] New icon, package.json, README, LICENSE, CHANGELOG
- [x] Package and check contents
- [ ] User supplies publisher ID, adds screenshots, uploads

Open: publisher is a placeholder (YOUR-PUBLISHER-ID); rebuild with 'npx @vscode/vsce package' after setting it. No screenshots yet.

## 2026-12-08 Push source to GitHub

- [x] Create private repo akirasane/aurora-motion with both builds (backups and packages ignored)

Publisher set to omelettesalmon and vsix rebuilt. Left: user uploads the vsix; screenshots.

## 2026-12-08 Merge both builds into one repo

- [x] Root = Marketplace extension, personal files in extras/
- [x] Update installer, test, rebuild vsix and zip
- [x] Commit and push

Open: full install from the new zip not run yet. Next step: user runs vscode-themes\install-test\install.ps1 and uploads the vsix.

## 2026-12-08 CI that builds a downloadable VSIX

- [x] Add .github/workflows/vsix.yml (release per version)
- [x] Push and confirm the run and release

## 2026-12-08 Marketplace publish step in CI

- [x] Add Entra ID publish step (off until AZURE_CLIENT_ID and AZURE_TENANT_ID are set)
- [ ] User sets up the Azure identity, or uploads the release vsix by hand

## 2026-12-08 Make the repository public

- [x] Publish clean single-commit history; old history kept in private repo aurora-motion-private
