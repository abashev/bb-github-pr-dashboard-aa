Open **My PRs** in bb to see all your pull requests and reviews.

## A fork of GitHub PR Dashboard

GitHub PR Dashboard [AA] is a fork of Muhammad Ahsan's [GitHub PR Dashboard](https://github.com/ahsan7162/bb-github-pr-dashboard) 0.3.6.

- Click a total on **Open** to filter PRs across repositories. Click again to clear the filter.
- In **Files**, use **Wrap lines** and **Hide whitespace** below the layout switch in either **Inline** or **Side by side**. Long lines wrap by default. Whitespace changes stay visible until you hide them. Both settings are saved.
- Jira links open in Jira Board [AA], then fall back to Jira Board or your Jira site.
- This fork has separate settings. Disable the original to avoid duplicate pages and alerts.

## The list

- **Open**, **Review requested** (you or a team you are on), **Reviewed**, **Assigned**, **Merged** and **Closed** tabs with counts, grouped by repository, newest first.
- A coloured stripe highlights the main blocker on each PR. See failing jobs, conflicts, unresolved comments and pending reviews at a glance.
- **Reviewed** keeps open PRs you reviewed with your verdict, and turns amber when the author pushes after your review or it was dismissed.
- Search by title, #number, repo or author. Hide repos per tab, fold a repo, or Collapse all; all remembered. On Merged and Closed, search reaches your whole history (up to 1,000).
- Keys: j and k move, Enter opens, / searches.
- A github.com PR link clicked anywhere in bb opens here.

## A pull request

- A header with its state, branches (click to copy), +/- lines, reviewers, labels, place in a stack, and blockers; a pencil edits the title. [ and ] step between PRs.
- **Overview** first: the description (a pencil edits it), then comments and reviews, with a box for yours.
- **Checks** by pipeline and job, failing first, with error annotations and log links.
- **Files**: a file list beside the diff, inline or side by side, with threads under their lines. Comment on a line or a range, or start a review and finish it as Comment, Approve or Request changes.
- **Commits** with CI, marking those since your review.
- **Comments**: unresolved first, each with its diff, replies and who it waits on. Reply, resolve or unresolve.
- **Fix with agent** on an unresolved thread or failed job picks it; a bar sends the picks as one prompt to the bb thread on the PR's branch, or a filled-in New thread in its project.
- A menu to link the PR to a thread, ask about it, explain it, fix all findings, copy it or close it.
- Mark a draft Ready for review, close or reopen a PR, and merge it once every check is green.

## Alerts

- Every 5 minutes (adjustable), the plugin checks your open PRs and alerts you when a CI job starts failing or someone else comments or reviews.
- Each alert shows as a toast, a count on **My PRs** and a "New since you last looked" list, plus a notification through bb's Push notifications plugin.
- The bell on My PRs picks what alerts you, the interval and bots to ignore.

## How it works

Requests go to GitHub from the bb server, only for what you open and for alert checks. Nothing is written to GitHub except what you send. Alerts stay on your bb server; notifications pass each alert's headline and PR title to Push notifications.

## Requirements

- A GitHub account. By default the plugin uses the [GitHub CLI](https://cli.github.com) login on the machine running bb (`gh auth login`); with several gh accounts, pick one on My PRs.
- Or a personal access token: `repo` scope (classic), or Pull requests read and write plus Checks read (fine-grained), authorized for SAML SSO organizations. Write access is used only when you click.
- Alerts run while the bb server runs. Notifications need bb's Push notifications plugin.
- github.com only; GitHub Enterprise Server is not supported yet.
