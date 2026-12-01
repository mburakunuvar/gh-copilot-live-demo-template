---
name: "Step 4 — Review the Web UI Page with Copilot"
about: "Review the Web UI page locally with Copilot CLI fleet"
title: "4- Review the Web UI Page with Copilot"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Use Copilot CLI fleet to review the Web UI page changes from Step 3 locally before committing and pushing them. This is a local agent review, not GitHub's PR-based Copilot Code Review feature.

## assigned-agent
GH-Copilot-CLI-fleet

## Before you start
- The Step 1 home page changes are on `main`, and `2- GitHub Pages Setup` is complete.
- The `3- GH Copilot in Web UI Page` changes are available on local `main`.

## How to work
Run the following in Copilot CLI, then evaluate the findings yourself and preview the page. Do not create a branch or PR.

> /fleet Review the local Step 3 Web UI page changes against its issue requirements. Check the content, links, responsiveness, and accessibility; report actionable findings without committing or pushing. I will decide which suggestions to apply.

## Acceptance criteria
- [ ] Copilot CLI fleet reviewed the Step 3 changes locally.
- [ ] You reviewed the final diff and previewed the page before committing.
- [ ] This issue records a brief summary of the feedback and how you handled it, or that no findings were reported.

## Completion
After reviewing and applying any accepted fixes, commit and push the changes directly to `main`. Record the review summary and commit in this issue, then close both the Step 3 issue and this issue.
