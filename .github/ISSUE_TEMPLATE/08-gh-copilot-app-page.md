---
name: "Step 8 — GH Copilot App Page"
about: "Build the GH Copilot App child page"
title: "8- GH Copilot App Page"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Build a child page for **GH Copilot App**.

- Title: **GH Copilot App**
- File name: `gh-copilot-app.html`
- The page should follow the same structure and style as the home page (`index.html`).
- Use https://github.com/github/app for content.

## assigned-agent
GH-Copilot-CLI-fleet

## How to work
In Copilot CLI, use `/fleet` with the suggested prompt to coordinate parallel subtasks. Source research and content planning can run independently; keep final page edits with one agent to avoid concurrent edits to the same file.

## Before you start
Complete `1- Scaffold and Beautify the Home Page` and `2- GitHub Pages Setup`. Work directly on local `main`; do not create a branch or PR. This page can be built alongside the other topic pages, provided each file has only one editor at a time. You do not need to install the Copilot App.

## Suggested prompt
> /fleet Complete the "8- GH Copilot App Page" issue. Use independent subtasks for source research and content planning, with one agent responsible for final page edits. Update only gh-copilot-app.html, summarize the app using its official repository, match the home page style, and include a Back to Home link. Do not invent features that the source does not describe. Do not create a branch or PR, commit, push, or close the issue yet; I will review the changes first.

## Acceptance criteria
- [ ] The page provides a source-grounded introduction to the app, rather than only listing a link.
- [ ] The official repository link and the relative `Back to Home` link to `index.html` work.
- [ ] The page matches the home page and remains readable on narrow screens.

## Completion
1. Review the generated changes and preview the page locally.
2. Commit and push the reviewed changes directly to `main`, then close this issue.
