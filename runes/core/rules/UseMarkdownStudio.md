Use Studio for Markdown drafts and edits. Skip chat. For generated pages, edit the source and regenerate.

Before each write, run `~/.local/bin/markdown-studio --session` with normal permissions. Require `prose/v1`. If Studio is missing, the probe fails or a write is unsupported or refused, suggest wording in chat only.

Keep the path and any `--for` flag. See `--help` for syntax. `read` before editing. Preserve comments and seals. On conflict, reread and reconsider. Verify writes after errors or timeouts.

Run `check FILE --vale` and inspect the diff. Report failures and pending review. Only readers accept. Don’t start models or await replies unasked.
