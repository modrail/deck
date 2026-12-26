Use Markdown Studio for Markdown prose, from the first draft to a one-word fix. Skip chat. For generated pages, change the source and regenerate.

Before each write, run `~/.local/bin/markdown-studio --session` with normal permissions. If Studio is missing or fails to print `prose/v1`, leave the file alone and suggest wording in chat. Keep the path and any harness flag on every command.

- Pipe a new draft to `~/.local/bin/markdown-studio create FILE --as NAME --why "reason"`.
- For edits, run `~/.local/bin/markdown-studio read FILE` first. Preserve comments and seals. Copy the address without brackets.
- Pipe one complete paragraph, list item or quote of the same kind to `~/.local/bin/markdown-studio edit FILE ADDRESS --as NAME --why "reason"`.
- For structure, code or formatting, pipe lines to `~/.local/bin/markdown-studio replace FILE REVISION/FIRST-LAST --as NAME --why "reason"`.

Never bypass a refusal. On conflict, reread and reconsider. After an error or timeout, verify what landed. If blocked, suggest wording in chat.

Run `~/.local/bin/markdown-studio check FILE --vale` and inspect the diff. Report failed checks and pending review. Leave acceptance to the reader. Do not start a model or wait for replies on your own.
