# /window

Makes the Claude Code session on your PC viewable from the device you're using now.

## Use
Type `/window` in a Claude Code session.

## What you do on your PC (one time)
Pick one:

**Claude desktop app**
1. Settings -> Claude Code -> Remote Control.
2. Turn it on.
3. Add the folder you want to work in (e.g. your Blender gate project folder).

**Terminal**
1. `cd` into the project folder.
2. Run `claude remote-control` and leave it running.
3. The session shows up in the Claude Code app / claude.ai/code on your other device.

## What /window does
1. Looks at which PC folders are available and online.
2. If none, tells you the steps above and waits.
3. Once one is online, requests it. You approve the attach.
4. Reports: attached, refused, or no answer.

## Limits
- The PC must be on, with Claude running and Remote Control enabled.
- Home directory, hidden folders and ~/Library can't be shared.
- One computer and folder per session.
