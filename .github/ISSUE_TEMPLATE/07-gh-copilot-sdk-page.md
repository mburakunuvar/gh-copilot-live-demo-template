---
name: "Step 7 — GH Copilot SDK Page"
about: "Build the GH Copilot SDK child page"
title: "7- GH Copilot SDK Page"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Build a child page for **GH Copilot SDK**.

- Title: **GH Copilot SDK**
- File name: `gh-copilot-sdk.html`
- The page should follow the same structure and style as the home page (`index.html`).
- Use https://github.com/github/copilot-sdk?utm_source=blog-cli-sdk-repo-cta&utm_medium=blog&utm_campaign=cli-sdk-jan-2026 for content.

## assigned-agent
GH-Copilot-CLI-fleet

## How to work
In Copilot CLI, use `/fleet` with the suggested prompt to coordinate parallel subtasks. Source research and content planning can run independently; keep final page edits with one agent to avoid concurrent edits to the same file.

## Before you start
Complete `1- Scaffold and Beautify the Home Page` and `2- GitHub Pages Setup`. Work directly on local `main`; do not create a branch or PR. This page can be built alongside the other topic pages, provided each file has only one editor at a time. You do not need to install the SDK.

## Suggested prompt
> /fleet Complete the "7- GH Copilot SDK Page" issue. Use independent subtasks for source research and content planning, with one agent responsible for final page edits. Update only gh-copilot-sdk.html, explain what the SDK enables using the linked repository, match the home page style, and include a Back to Home link. Do not create a branch or PR, commit, push, or close the issue yet; I will review the changes first.

## Acceptance criteria
- [ ] The page explains the SDK's purpose and an integration use case, rather than only listing a link.
- [ ] The official repository link and the relative `Back to Home` link to `index.html` work.
- [ ] The page matches the home page and remains readable on narrow screens.

## Completion
1. Review the generated changes and preview the page locally.
2. Commit and push the reviewed changes directly to `main`, then close this issue.
