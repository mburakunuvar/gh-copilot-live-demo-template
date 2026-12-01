---
name: "Step 9 — Verify GitHub Pages"
about: "Verify the completed site on GitHub Pages"
title: "9- Verify GitHub Pages"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Verify the completed site published by GitHub Pages.

## assigned-agent
GH-Copilot-CLI-fleet

## How to work
Use Copilot CLI `/fleet` to inspect the repository and deployment status, then perform the final check in your browser. Work directly on `main`; do not create a branch or PR.

## Before you start
- Steps 1–8 are complete, including `8- GH Copilot Code Review Page`.
- All page changes are on `main`.

Find exercises by their titles in the README, not by issue number. GitHub issue numbers may differ from lab step numbers.

## Suggested prompt
> /fleet Help me complete the "9- Verify GitHub Pages" exercise. Find the issues for Steps 1–8 by their numbered titles in the README, check that they are complete and the page changes are on main, inspect the latest Pages deployment, and report the live URL. Do not create a branch or PR. Record the URL and close this issue after verification.

## Steps

1. Confirm the issues for Steps 1–8 are closed and the page changes are on `main`.
2. Wait for the latest GitHub Pages deployment to complete. Check **Settings → Pages** and the **Actions** tab if the site has not updated.
3. Open the URL shown in **Settings → Pages**. Verify the home page, all six topic links (including **GH Copilot Code Review**), and each `Back to Home` link. Use the deployed URL, not only local files.
4. Record the live URL and verification results in this issue.

## Acceptance criteria
- [ ] The latest GitHub Pages deployment succeeds.
- [ ] All seven pages load at the deployed URL and all navigation links work.
- [ ] The pages have a consistent style, are readable on a narrow screen, and support keyboard navigation.
- [ ] This issue records the live URL and the verification results.

## Completion
Record the URL and verification results, then close this issue. The lab is complete.
