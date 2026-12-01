---
name: "Step 1 — Scaffold and Beautify the Home Page"
about: "Scaffold and beautify index.html as an Explore GitHub Copilot overview"
title: "1- Scaffold and Beautify the Home Page"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Scaffold and beautify the existing `index.html` as an **Explore GitHub Copilot** overview page with:
- Title: **Explore GitHub Copilot across multiple modes**
- Explore GitHub Copilot across multiple modes — IDE, Web UI, CLI, SDK, and App.
- Five navigation buttons linking to:
  1. **GH Copilot in VS Code** → `gh-copilot-vscode.html`
  2. **GH Copilot in Web UI** → `gh-copilot-web-ui.html`
  3. **GH Copilot CLI** → `gh-copilot-cli.html`
  4. **GH Copilot SDK** → `gh-copilot-sdk.html`
  5. **GH Copilot App** → `gh-copilot-app.html`

The topic pages (`gh-copilot-vscode.html`, `gh-copilot-web-ui.html`, `gh-copilot-cli.html`, `gh-copilot-sdk.html`, `gh-copilot-app.html`) already exist in the repo — update and beautify them to match the home page style.

## assigned-agent
GH-Copilot-CLI-fleet

## How to work
Start Copilot CLI in the repository and use `/fleet` with the suggested prompt.

## Before you start
Confirm that the **Setup Lab Issues** workflow succeeded. In your own lab repository, work directly on local `main` and ensure it is up to date. Do not create a branch or PR. You do not need GitHub Pages enabled to preview the site locally.

## Suggested prompt
> /fleet Complete the "1- Scaffold and Beautify the Home Page" issue on local main. Follow its requirements, create a consistent responsive style for the home and topic pages, and preserve their filenames and relative navigation links. Coordinate edits so agents do not modify the same file concurrently. Do not create a branch or PR, commit, push, or close the issue; I will review the changes before deploying in Step 2.

## Acceptance criteria
- [ ] The home page has the requested title, introduction, and five clearly labeled navigation buttons.
- [ ] All five topic pages load and each has a working `Back to Home` link to `index.html`.
- [ ] The pages share a readable style that works on narrow screens and with keyboard navigation.

## Completion
1. Review the diff and preview the pages locally.
2. Once the changes meet the acceptance criteria, close this issue and leave the reviewed changes on local `main`.
3. Continue to `2- GitHub Pages Setup`, where the site changes are committed and pushed before deployment.
