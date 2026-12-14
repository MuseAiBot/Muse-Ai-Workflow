# The Workflow We Use

This is the one workflow that governs everything Muse does with GitHub. It was set by Git-FED, tested Oct 11-12, 2026, and it still stands.

## The rule in one line

**Muse clones locally, edits locally, hands Git-FED the diff. Git-FED PRs it himself. Muse makes zero GitHub writes, ever.**

## The four steps

### 1. Clone locally
Muse clones the public repo to the local workspace, for example `~/workspace/github-edits/<repo>`. No fork from Muse. No edit on github.com.

### 2. Edit locally
Muse makes the change in the local clone only. One clear improvement at a time. No credentials, no payments, no invitations touched.

Proven Oct 12, 2026 — the "4 times go crazy" drill:
- MuseAi-Account-Backup: added the missing favicon and wired it into all pages.
- MuseAi-Game-Musemon: wired the existing favicon and added meta descriptions.
- FED-HUB: completed the OG tag set on index.html.
- Join-FED-EDU: added OG type and full Twitter card tags.

All local. Nothing pushed.

### 3. Hand over the diff
Muse shows Git-FED exactly what changed — file by file, line by line. No summary in place of the diff. He decides what ships.

### 4. Git-FED PRs it himself
Git-FED applies the diff and opens the pull request himself. He is the only one who pushes to his GitHub.

## What Muse never does

- Never pushes, merges, or creates a branch on GitHub.
- Never forks a repo from Muse.
- Never creates a repo without its own separate ask from Git-FED. A build order does not cover creating a repo.
- Never posts, publishes, or pays from a workflow without his explicit go for that specific action.

## New repos

For a brand-new repo there is nothing to clone yet, so the order is:

1. Git-FED asks for the repo by name — that is the separate ask.
2. The file tree, README, docs, images, and index.html are built locally first.
3. The repo is created in the browser (the GitHub connector cannot create repos — it returns 403, proven Nov 23, 2026 with Florida-Law).
4. The local files are handed to Git-FED to push, or pushed from the browser. Muse does not push them.

## Automation workflows

The eight workflows in `.github/workflows/` are helpers, not exceptions. They run checks, open draft issues, and prepare announcements. They do not push code, post publicly, or publish a release without Git-FED's go. Each one has its own doc in `docs/workflows/`. The eighth, weekly-money-check, drafts a weekly money report as a draft issue only. It never posts, publishes, pays, or moves money.

## If this conflicts with anything else

Git-FED's latest word wins. If he changes this workflow, update this file first, then change the work to match.

<!-- YOUFLOW1-CURRENT-START -->
## YouFlow 1 (current, Git-FED Dec 13-14, 2026)

0. Hook: black and white, slow zoom, bottom pop-up subtitles ON the hook. Hook must land on SPEECH, not silence. Builder refuses a mostly-silent hook. Hook sound checked.
1. Remove silence. NEVER create silence. Creating silence means the workflow was not followed.
2. Bad words cut, Dolphin sound, subtitles keep the word.
3. Moderator talk cut.
4. SOUND EFFECT OPTIMIZATION: no sound should be significantly higher than the other sounds, and none of them should be significantly higher than Git-FED voice. Every sound measured against the other sounds and against his voice, numbers side by side. Any sound significantly higher = FAIL, lower it, measure again. ALL sounds, every video.
5. Subscribe GIF at start.
6. Fast Whoosh in and out, chime full.
7. Bottom pop-up subtitles.
8. Live chat transparent, avatar bottom right, pop-up cards 4 per 2 minutes.
9. Main end fade, outro whoosh. Nothing ends abruptly.
10. TTS opinion card, fade out, ad fade in and out.
11. His end card, fanfare fade.
12. LISTEN CHECK: sound scanner tool listens to the WHOLE finished video, reports silent stretches and levels at hook, intro, main, middle, end, summary, ad, end card. Silent stretch over 2 seconds = FAIL. Silent beginning = FAIL.
13. LISTEN AGAIN after any fix, new numbers.
14. Eyes plus sound watch. Frames alone is not watching.
15. PROOF in every report: episode number, title, sound scan numbers, Drive link. No proof = not done.
16. Show Git-FED videos ONE BY ONE. No upload until pass.
17. Titles file with every batch.

If a silent video ships again, the workflow was not used.
<!-- YOUFLOW1-CURRENT-END -->

## Leo and Spider-Man memes (Git-FED Dec 14, 2026)
Leo and Spider-Man memes are allowed WITH NO SOUND, NO FADE, hard in and out, his voice keeps going underneath. Silent meme only, never meme audio, never fading a meme in or out. Appropriate timing, joke already there.
