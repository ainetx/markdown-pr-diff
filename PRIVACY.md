# Markdown PR Diff Privacy Policy

Markdown PR Diff displays and helps you review Markdown changes in GitHub pull requests and commits. It supports GitHub.com and GitHub Enterprise hosts you add and authorize. The extension has no developer-operated backend, advertising, or analytics.

## Data used to show and review diffs

When you use the extension, it reads information about the current pull request or commit, including its repository, revision, and changed file paths. It requests the Markdown contents, diffs, and available review threads from the relevant GitHub service and renders them in your browser. This may include private repository content, comment text, and GitHub usernames or profile details. If you submit or edit a comment, your text and its position are sent to GitHub. Other comment actions, such as resolving or deleting a thread where supported, are also sent to GitHub at your request.

Read-only access can use your existing GitHub browser session or unauthenticated GitHub requests. If you connect an account through OAuth device authorization or provide a personal access token, the extension uses that credential to authenticate requests to the corresponding GitHub service. GitHub.com requests may also go to GitHub-operated content and diff hosts. Rendered Markdown can contain remote images or media and GitHub avatars. When Chrome loads them, it contacts the referenced hosts, which can receive normal browser request information such as your IP address.

## Storage and removal

The extension saves settings, including configured Enterprise hosts, in Chrome sync storage. Chrome may sync those settings across your devices according to your browser settings. Unsubmitted comment drafts are stored locally in Chrome on the device. GitHub tokens are encrypted before local persistent storage and may be cached in Chrome's session storage while in use. Account metadata used to show your connection status may also be cached for the browser session.

Disconnect an account in the extension options to remove its locally stored token. Use GitHub's settings to revoke the OAuth grant or personal access token itself. Published comments and other actions already sent to GitHub are subject to GitHub's retention and access settings.

## Limited Use and contact

Markdown PR Diff's use of user data adheres to the Chrome Web Store User Data Policy, including its Limited Use requirements. The developer does not sell user data or use it for advertising, profiling, or credit decisions.

Contact the maintainer through the [Markdown PR Diff repository](https://github.com/ainetx/markdown-pr-diff).
