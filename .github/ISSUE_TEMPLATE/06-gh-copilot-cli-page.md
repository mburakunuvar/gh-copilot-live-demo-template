---
name: "Step 6 — GH Copilot CLI Page"
about: "Build the GH Copilot CLI child page"
title: "6- GH Copilot CLI Page"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Build a child page for **GH Copilot CLI**.

- Title: **GH Copilot CLI**
- File name: `gh-copilot-cli.html`
- The page should follow the same structure and style as the home page (`index.html`).
- Use https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview for content.

## assigned-agent
GH-Copilot-CLI-fleet

## How to work
Start Copilot CLI in the repository and use `/fleet`. Work directly on local `main`; do not create a branch or PR.

## Before you start
Complete `1- Scaffold and Beautify the Home Page` and `2- GitHub Pages Setup`. This page can be built alongside the other topic pages, provided each file has only one editor at a time.

## Suggested prompt
> /fleet Complete the "6- GH Copilot CLI Page" issue. Update only gh-copilot-cli.html, explain a terminal-based Copilot workflow using the linked reference, match the home page style, and include a Back to Home link. Do not create a branch or PR, commit, push, or close the issue yet; I will review the changes first.

## Acceptance criteria
- [ ] The page explains a practical terminal workflow, rather than only listing a link.
- [ ] The official reference link and the relative `Back to Home` link to `index.html` work.
- [ ] The page matches the home page and remains readable on narrow screens.

## Completion
1. Review the generated changes and preview the page locally.
2. Commit and push the reviewed changes directly to `main`, then close this issue.
