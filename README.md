# Project tools

Small browser tools for people working on tech projects that use Jira and GitHub. Each tool is a single HTML file with no build step, no server and no dependencies. Open it in a browser and it works.

| Tool | File | What it does |
| --- | --- | --- |
| Jira ticket opener | [JiraHelper/jira-open.html](JiraHelper/jira-open.html) | Type `ABC-123` (or just `123`) and it opens that Jira ticket in a new tab. |
| PR finder | [GitHubHelper/github-prs.html](GitHubHelper/github-prs.html) | Type a ticket key and it opens the GitHub pull requests whose titles mention it. |

Both tools keep a history of the tickets you looked up and can be used straight from the Chrome address bar.

## Install

1. Clone the repo somewhere permanent. The Chrome shortcuts below point at the file's location, so moving the folder later breaks them.

   ```bash
   git clone https://github.com/chris-sloan/project-tools.git
   ```

2. Open each HTML file in your browser, for example by dragging it into a Chrome window or double-clicking it in Finder.
3. Bookmark each page so you can get back to it.
4. Fill in the setup screen the first time each tool opens (see below).
5. Optionally add the address-bar shortcuts (see below).

### Jira ticket opener setup

- **Jira URL**: your Jira site, for example `https://yourcompany.atlassian.net`. A pasted ticket link also works; the tool keeps only the site part.
- **Default project key** (optional): for example `ABC`. With this set you can type `123` instead of `ABC-123`.

### PR finder setup

- **Repository or organisation**: `owner/repo` to search one repo, or `owner` to search every repo in an organisation. Separate several with commas. For GitHub Enterprise, start with the host, for example `github.acme.com/acme/app`.
- **Default project key** (optional): same as the Jira tool.
- **Open PRs only** (in Settings after setup): hides closed and merged PRs.

With a single repo, the tool opens that repo's pull request list, which matches the key as a prefix (so `ABC-12` also lists `ABC-123`). With several repos or an organisation, it opens GitHub's PR search, which matches the key exactly.

### Address-bar shortcuts (Chrome)

Each tool can be triggered from the address bar without opening the page first.

1. Open the tool and expand **Settings**.
2. Copy the **Address-bar shortcut URL**. It looks like `file:///.../jira-open.html?t=%s`.
3. In Chrome, go to **Settings → Search engine → Manage search engines and site search → Site search → Add**.
4. Give it a name, a shortcut and paste the URL. Single letters are quickest to type: `j` for Jira and `g` for GitHub PRs.
5. Type `j ABC-123` or `g ABC-123` in the address bar. With a default project key set, `j 123` and `g 123` work too.

Other browsers that support custom search keywords (Firefox bookmarks with a keyword, Edge, Arc) work the same way with the same URL.

## Where settings are stored

Settings and history are saved in the browser's localStorage, under keys starting `jira-open.` and `github-prs.`. They are not synced, not in the repo and not shared between browsers or machines. On a new machine or browser, run the setup screen again.

If the browser blocks localStorage for local files, a yellow banner appears and settings last only until the tab closes. Try another browser if that happens.

## Updating

```bash
git -C /path/to/project-tools pull
```

Reload the open tabs afterwards. Settings and history are kept because the file path does not change.

## License

MIT. Anyone can use, copy, change and share the code. See [LICENSE](LICENSE).
