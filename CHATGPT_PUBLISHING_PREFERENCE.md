# ChatGPT Publishing Preference — Messages and Copilot Prompts

When ChatGPT drafts a standalone message for a team member or a Copilot prompt **during an active chat**, the user's preference is to save the finalized draft as its own Markdown file in this repository and commit it to the default branch as part of that request, without asking again each time.

## Where to store

- `team-messages/YYYY-MM-DD-recipient-topic.md` — messages to colleagues, reviewers, or team members.
- `copilot-prompts/YYYY-MM-DD-topic.md` — Copilot Agent prompts.
- State whether text is **draft** or **sent**; never claim to have sent a message unless it was actually sent.
- Use clear filenames, descriptive commit messages and link to the committed file in the reply.

## Important limits

- This is **not** a background watcher or an independent GitHub Action. Publishing occurs only while ChatGPT is actively handling the corresponding chat request and has working GitHub access.
- This repository is **public**. Never upload credentials, keys, actual internal source code, customer data or other sensitive corporate material. Prefer sanitized versions of work-related prompts, and use an authorized private destination when required.
- If the GitHub operation is rejected, do not claim success; provide the text and the error.
- This preference applies to ChatGPT-generated draft prompts/messages only; it does not authorize sending them to colleagues, making code changes or deploying anything.
