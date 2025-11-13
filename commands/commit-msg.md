Write a git commit message based on staged changes.

Process:
1. First, run `git diff --cached` to see what changes are staged.
2. Analyze the staged changes to understand what was modified.
3. Write a concise and descriptive commit message.

Commit message format:
- Use 1-3 bullet points as needed (don't force exactly 3)
- Only include meaningful changes, avoid filler items
- Use `-` for bullet points
- Keep messages concise and descriptive
- Focus on what changed and why it matters

Constraints:
- Never execute `git commit` commands
- Only write the commit message, don't execute git operations
- Base the message on actual staged changes, not assumptions

Example format:
```
Brief summary of changes

- Specific change 1
- Specific change 2 (if needed)
```
