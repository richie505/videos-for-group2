# Group 2 videos: how a worker session makes them

Repo: richie505/videos-for-group2 (this one; branch main). Tools: richie505/Group-app, branch claude/prep-app-android-321u0c
(public, read only from here). Order: worklist.json (Prelims subjects, then Mains, app order; Current Affairs left out).
A worker owns slice K of N: the worklist items with n % N == K. A page is done when videos/<id>.mp4 exists.

1. Setup (once):
   git clone --depth 1 -b claude/prep-app-android-321u0c https://github.com/richie505/Group-app /home/user/Group-app
   bash /home/user/Group-app/tools/video/setup.sh
2. Loop until the slice is empty:
   - `python3 /home/user/Group-app/tools/video/worker.py todo <this repo> K N` lists the slice's pages still without a video, in order.
   - Take the next 3 pages. For each, start a helper with the Agent tool, model "sonnet", giving it SCRIPT_PROMPT.md with
     <ID>, <Group-app> = /home/user/Group-app and <videos repo> = this repo's path filled in. Run the 3 helpers at the same time.
     Helpers never use the Anthropic API and never run git.
   - Check each script loads and passes the checks in SCRIPT_PROMPT.md; send it back to its helper if not.
   - For each script, in order: `python3 /home/user/Group-app/tools/video/worker.py build <this repo> <ID>` (voice, drawings,
     render, compress; about 10 minutes). If the voice service keeps failing, wait a minute and run it again.
   - Look at 3 frames of each new video (ffmpeg -ss 20/90/150 ... -frames:v 1) before committing: drawings inside the frame,
     text readable, nothing overlapping badly. Fix the script and rebuild if not.
   - Commit scripts/<ID>.json and videos/<ID>.mp4 for the finished pages, `git pull --no-rebase origin main`, push to main.
     (Other workers push here too: never force-push; only add your own files.)
   - Every 10 videos, send a one-line progress report (slice, done, total, last id) to the parent session with send_message.
3. Do not touch the Group-app repo. Do not build APKs.
