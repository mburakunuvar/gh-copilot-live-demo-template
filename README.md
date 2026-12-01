> [!IMPORTANT]
> **Do not fork or clone the template for this exercise.** Create your own repository using **Use this template**, allow about a minute for setup, and refresh the browser.

# GitHub Copilot in Action

This beginner lab uses **Copilot CLI fleet** to build and publish a website about GitHub Copilot. The ten exercises are created as GitHub issues when you create your repository from this template.

Work directly on your lab repository's `main` branch. Do not create exercise branches or pull requests. Review the agents' changes before committing and pushing them; fleet does not replace your own review.

## Preparation

1. Select **Use this template → Create a new repository**. Choose your own account or the organization provided by your instructor, set the default branch to `main`, and choose public visibility.
2. Allow about a minute, refresh, and check that all ten exercise titles appear under **Issues**. If they do not, follow **Issue setup and recovery** below.
3. Open **Code → Codespaces → Create codespace on main** and wait for the environment to load. Trust the repository if prompted. The dev container includes GitHub CLI and Copilot CLI.
4. In the terminal, ensure local `main` is up to date, authenticate GitHub CLI if necessary, and start Copilot CLI:

   ```bash
   git pull --ff-only origin main
   copilot --name "gh-copilot-lab"
   ```

   Approve tool requests as appropriate. For each exercise, use its suggested `/fleet` prompt in Copilot CLI. Issue numbers may differ from step numbers; find exercises by their titles.

## Issue setup and recovery

GitHub does not copy issues when creating a repository from a template. The **Setup Lab Issues** action runs on the initial push to `main` and creates the ten exercises from `.github/ISSUE_TEMPLATE/`. These files are the source of truth for new student repositories; edits or extra issues made only in the template repository's Issues tab are not copied.

The action skips template repositories and forks. It runs in each student's repository using its built-in `GITHUB_TOKEN` with `issues: write`; no personal access token or extra secret is needed. Later pushes and manual reruns create only missing exercises, matching titles across both open and closed issues. They do not duplicate, reopen, or overwrite existing exercises.

If issues are missing:

1. In the student's repository, open **Actions** and enable workflows if GitHub prompts you. Also ensure **Settings → General → Features → Issues** is enabled.
2. Open **Setup Lab Issues → Run workflow**, select `main`, and run it.
3. Check the run's summary for the number of exercises created or kept. If it fails, inspect the logs; an organization policy blocking Actions or issue-write access requires help from an administrator.

## Exercises

| Step | Issue | Fleet task |
| --- | --- | --- |
| 1 | [Scaffold and Beautify the Home Page](.github/ISSUE_TEMPLATE/01-home-page.md) | Create the shared style and navigation |
| 2 | [GitHub Pages Setup](.github/ISSUE_TEMPLATE/02-pages-setup.md) | Publish and verify the initial site |
| 3 | [GH Copilot in Web UI Page](.github/ISSUE_TEMPLATE/03-gh-copilot-web-ui-page.md) | Build the Web UI page |
| 4 | [Review the Web UI Page with Copilot](.github/ISSUE_TEMPLATE/04-copilot-code-review.md) | Review the Step 3 changes locally |
| 5 | [GH Copilot in VS Code Page](.github/ISSUE_TEMPLATE/05-gh-copilot-vscode-page.md) | Build the VS Code page |
| 6 | [GH Copilot CLI Page](.github/ISSUE_TEMPLATE/06-gh-copilot-cli-page.md) | Build the CLI page |
| 7 | [GH Copilot SDK Page](.github/ISSUE_TEMPLATE/07-gh-copilot-sdk-page.md) | Build the SDK page |
| 8 | [GH Copilot App Page](.github/ISSUE_TEMPLATE/08-gh-copilot-app-page.md) | Build the app page |
| 9 | [GH Copilot Code Review Page](.github/ISSUE_TEMPLATE/09-gh-copilot-code-review-page.md) | Build the code review page and add its home-page link |
| 10 | [Verify GitHub Pages](.github/ISSUE_TEMPLATE/10-pages-verification.md) | Verify the completed deployed site |

### Steps 1–2: Scaffold and publish

Run the Step 1 `/fleet` prompt from its issue. Review the diff and preview the pages locally, then close the issue, leaving the reviewed changes on local `main`.

For Step 2, first open **Settings → Pages** on GitHub. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, and save. This may immediately publish the current remote `main`. If you cannot change the settings, ask your instructor or repository administrator.

Run the Step 2 `/fleet` prompt, which uses the workspace `deploy2pages` skill. Review and approve its commands. It commits and pushes the reviewed site changes, verifies the deployment, and closes the setup issue with the URL and deployed commit. If verification fails, the issue stays open.

### Steps 3–9: Build and review the topic pages

After Steps 1 and 2, the topic-page tasks in Steps 3 and 5–9 can run in parallel. Use the prompts in the issues, or coordinate them in a single fleet request:

```text
/fleet Complete the page tasks in issues titled 3, 5, 6, 7, 8, and 9. Assign each page to one editor; only the Step 9 editor should update index.html. Follow each issue's requirements. Work directly on main, without creating branches or pull requests. Do not commit, push, or close issues until I review the changes.
```

Once Step 3's page is ready, run the Step 4 `/fleet` prompt to review it locally. This is a local agent review, not the PR-based GitHub Copilot Code Review feature. Evaluate the findings, make any accepted fixes, and preview the pages.

After review, commit and push the intended changes directly to `main`. Close the completed page issues and record the Step 4 review summary and commit before closing it. Changes may be committed together; do not close an issue until its changes have been pushed. GitHub Pages updates when `main` is pushed.

### Step 10: Verify the deployed site

When Steps 1–9 are complete and their changes are on `main`, run the Step 10 `/fleet` prompt. Check the latest deployment, then open the live URL in a browser and verify the home page, all six topic pages, and their navigation. Record the URL and results in the issue and close it when all acceptance criteria are met.

## References

- [GitHub Copilot CLI](https://docs.github.com/en/copilot/get-started/cli-quickstart)
- [Fleet mode](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/fleet-mode)
- [GitHub Copilot surfaces](https://docs.github.com/en/copilot/get-started/where-to-use-github-copilot)
