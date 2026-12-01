---
name: "Step 3 — GH Copilot in Web UI Page"
about: "Build the GH Copilot in Web UI child page"
title: "3- GH Copilot in Web UI Page"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Build a child page for **GH Copilot in Web UI**.

- Title: **GH Copilot in Web UI**
- File name: `gh-copilot-web-ui.html`
- Update only this file. Explain cloud agent and code review and include a relative **Back to Home** link.
- The page should follow the same structure and style as the home page (`index.html`).
- Include links to:
  - https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent
  - https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review

## assigned-agent
GH-Copilot-CLI-fleet

## How to work
Start Copilot CLI in the repository and use `/fleet`. Work directly on local `main`; do not create a branch or PR.

## Before you start
Complete `1- Scaffold and Beautify the Home Page` and `2- GitHub Pages Setup`. The home page changes must be on `main` before Copilot starts.

## Suggested prompt
> /fleet Complete the "3- GH Copilot in Web UI Page" issue. Research the linked sources and update only gh-copilot-web-ui.html, matching the home page and including a Back to Home link. Do not create a branch or PR, commit, push, or close the issue; I will review the changes first.

## Acceptance criteria
- [ ] The page explains both cloud agent and code review, rather than only listing links.
- [ ] Both official reference links and the relative `Back to Home` link to `index.html` work.
- [ ] The page matches the home page and remains readable on narrow screens.

## Completion
1. Review the changes and preview the page locally.
2. Leave the changes on local `main` for **4- Review the Web UI Page with Copilot**. Close this issue after the reviewed changes are committed and pushed to `main`.
