---
name: "Step 8 — GH Copilot Code Review Page"
about: "Add a child page explaining GitHub Copilot code review"
title: "8- GH Copilot Code Review Page"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Expand the starter page `gh-copilot-code-review.html`, keeping the title **GH Copilot Code Review**. Match the other topic pages and use the [official GitHub Copilot code review overview](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review).

Explain what Copilot reviews, what feedback it provides, and how a person evaluates suggestions before merging. Add a **GH Copilot Code Review** link to `index.html` and a relative **Back to Home** link to the new page.

## assigned-agent
GH-Copilot-CLI-fleet

## Before you start
Complete `1- Scaffold and Beautify the Home Page` and `2- GitHub Pages Setup`. Work directly on local `main`; do not create a branch or PR. This page can be built alongside the other topic pages, provided each file has only one editor at a time.

## How to work
Start Copilot CLI in the repository folder and use `/fleet`. Keep source research and content planning independent, and have one agent make the final edits.

## Suggested prompt
> /fleet Complete the "8- GH Copilot Code Review Page" issue. Research the official overview and plan the content in parallel. Have one agent expand the starter gh-copilot-code-review.html and add its navigation link to index.html. Explain how Copilot's review feedback can assist a developer. Match the existing pages, link to the official overview, and include a Back to Home link. Do not create a branch or PR. Commit and push the changes to main, then close the issue.

## Acceptance criteria
- [ ] The page explains Copilot code review and the developer's role in evaluating its feedback.
- [ ] The official reference, the home page link to the new page, and the `Back to Home` link work.
- [ ] The page matches the other topic pages and remains readable on narrow screens.

## Completion
1. Commit and push the changes directly to `main`.
2. Close this issue after the changes are on `main`.
