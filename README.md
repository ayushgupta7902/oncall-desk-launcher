# On-call desk launcher

A one-file redirect page. The on-call desk runs inside claude.ai, which can't open `claude://` links, so its
"Open in Claude Code" and "Resume RCA" buttons open this page with the Claude Code link after `#`.
The page opens that link in the Claude desktop app.

- Accepts only `claude://code/new?…` and `claude://code/continue?session=local_…` links.
- `continue` links reopen an existing session on your own computer and carry no prompt, so they open straight away.
- `new` links carry a prompt that anyone could have put in the link, so the page shows every part of it
  (rendered as plain text) and opens Claude Code only when you click **Open Claude Code**.
- The link sits after `#`, so it is never sent to GitHub; the page clears it from the tab's address on load.
- No data is stored, logged or sent anywhere.
