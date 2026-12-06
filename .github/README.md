# Notes Template

This is a starter notes repository for **Notes Editor** — plain markdown files with nested pages, toggles, checklists, and private GitHub sync.

## Get started

1. Click **Use this template** → **Create a new repository**.
2. Choose **Private**. Your notes are your own; keep the copy private.
3. Install Notes Editor on Windows or Android and choose **Sync with GitHub**.
4. Follow the app's setup guide to create a fine-grained GitHub token limited to your new notes repository, then connect.

When you connect your first device, the app downloads these starter pages and uploads any notes you already have. You can edit or delete the starter pages whenever you like.

## Using AI agents with your notes

> **Warning:** Read this before giving any AI agent access to your notes repository.
>
> - Giving an agent access sends your note contents to that AI provider.
> - Use a separate fine-grained token per agent, limited to this repository, so each agent can be revoked on its own.
> - Start with **read-only** access (`Contents: Read-only`) unless you want the agent to edit notes.
> - Keep passwords, API keys, recovery codes, and other secrets out of your notes.

Because your notes are plain markdown files in GitHub, any coding or assistant agent that can read or commit to this repository works alongside the app — Notes Editor treats an agent's commits like another device syncing.

Point your agent at [`NOTES-FORMAT.md`](../NOTES-FORMAT.md) so it follows the folder layout, page naming rules, toggles, and inbox conventions.
