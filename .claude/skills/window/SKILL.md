---
name: window
description: Set up the user's Claude Code session on their PC so it can be viewed and driven from another device (phone, tablet, claude.ai/code). Use when the user types /window or asks to make their PC session viewable remotely.
---

# /window

Goal: make a Claude Code session running on the user's PC viewable from the device they are on now.

This cannot be done from a cloud session alone. Remote Control must be started on the PC itself. No tool here starts it.

## Steps

1. Check the current state first. Call `list_computer_folders`.
   - Folder listed with `online: true` -> go to step 4.
   - `online: false` -> tell the user the PC is not connected (Claude not running there, or Remote Control off). Go to step 2.
   - Empty list -> go to step 2.
2. Give the user these instructions in a few lines (see README.md in this folder):
   - Desktop app: Settings -> Claude Code -> Remote Control -> turn on, and add the project folder.
   - Terminal alternative: `cd` into the project folder on the PC and run `claude remote-control`. Leave it running. The session then appears in the Claude Code app.
3. Stop and wait for the user to say it's done. Do not poll or sleep. Then call `list_computer_folders` again.
4. Call `request_computer_folder` with the folder's `environment_id`, `computer_name` and `folder` copied exactly. The user approves the attach on their side.
5. Report the state in one line: attached, refused, or did_not_answer. If not attached, say what is blocked and do not re-ask in chat.

## Rules
- Never show `environment_id` values to the user; name the computer and folder.
- A session attaches to one computer and one folder at a time. To change, the user disconnects first or starts a new session.
- Folders in `cannot_be_used` can't be requested; relay the explanation given.
- Don't mock or invent PC state if it can't be reached.
