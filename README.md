# Muse AI Workflow

![Muse AI Workflow hero](assets/hero.webp)

**The workflow Git-FED actually uses, written down so every repo runs the same way.**

Muse AI Workflow is the home for how Muse works with GitHub: one clear human-in-the-loop workflow, plus eight automation workflows that keep repos fresh, announced, and shipped without busywork. It also holds the universal version of all our workflows: 80 workflows anyone can copy into their own AI agent, in [UNIVERSAL-WORKFLOWS.md](UNIVERSAL-WORKFLOWS.md).

Repo: `MuseAiBot/Muse-Ai-Workflow`, live at https://github.com/MuseAiBot/Muse-Ai-Workflow, Pages at https://museaibot.github.io/Muse-Ai-Workflow/

Open `index.html` in a browser for the visual showcase of this project.

## The workflow we use

![How the workflow runs](assets/workflow-diagram.webp)

This is the standing workflow, tested Oct 11-12, 2026. It has not changed:

1. **Muse clones the public repo locally**. Never edits on GitHub directly.
2. **Muse edits locally**. One clear change at a time, with proof.
3. **Muse hands Git-FED the diff**. He sees exactly what changed.
4. **Git-FED applies it and PRs it himself**. He owns the push.

**Zero GitHub writes from Muse, ever.** No direct pushes, no forks from Muse, no merges from Muse. Git-FED is the only one who pushes.

Full detail: [WORKFLOW.md](WORKFLOW.md)

## The 8 automation workflows

![Eight workflows at a glance](assets/showcase.webp)

These are the seven ideas from Nov 20, 2026, plus the new weekly money check added Dec 10, 2026. Git-FED picks which go in first. None of them ship until he says so.

| # | Workflow | What it does | File |
|---|----------|--------------|------|
| 1 | New-repo announce | Announces a new repo with title, link, and short pitch | `.github/workflows/new-repo-announce.yml` |
| 2 | Star milestones | Celebrates star milestones (10, 25, 50, 100, 250, 500, 1000) | `.github/workflows/star-milestones.yml` |
| 3 | Dead-link sweep | Finds dead links in README and docs, opens an issue | `.github/workflows/dead-link-sweep.yml` |
| 4 | README freshness | Flags a README that has not been updated in 30 days | `.github/workflows/readme-freshness.yml` |
| 5 | Issue triage | Labels new issues and asks for the missing detail | `.github/workflows/issue-triage.yml` |
| 6 | Release | Tags a release, builds the notes, publishes it | `.github/workflows/release.yml` |
| 7 | Repo-to-video | Turns a repo into a short video script + shot list | `.github/workflows/repo-to-video.yml` |
| 8 | Weekly money check | Drafts a weekly money report as a draft issue, never posts or pays | `.github/workflows/weekly-money-check.yml` |

Each workflow has its own doc in `docs/workflows/` with its trigger, steps, and what Git-FED has to approve first.

## Money: the weekly money check

There is always something money related in this repo. The new workflow being tested is the **weekly money check** (`.github/workflows/weekly-money-check.yml`, doc in `docs/workflows/weekly-money-check.md`).

Once a week it drafts a money report covering shop sales, Fanvue and DeviantArt, balances, and what pays best that week, then opens it as a draft issue labeled `draft` and `money`. It is draft only. It never posts, publishes, pays, or moves money, and it never touches credentials, bank logins, or payment accounts. The weekly day and time are a draft default (Mondays 09:00 UTC). Git-FED picks the final day and time before it goes live.

## The 80 universal workflows

[UNIVERSAL-WORKFLOWS.md](UNIVERSAL-WORKFLOWS.md) is the universal version of all our workflows: 80 workflows built Nov 27, 2026 from 211 scheduled jobs, written so anyone can copy them into their own AI agent. Nothing in that file posts, publishes, pays, or deletes anything on its own. It is a list only.

## File tree

```
Muse-Ai-Workflow/
├── README.md
├── WORKFLOW.md
├── UNIVERSAL-WORKFLOWS.md
├── index.html
├── LICENSE
├── .gitignore
├── assets/
│   ├── hero.webp
│   ├── workflow-diagram.webp
│   └── showcase.webp
├── .github/
│   └── workflows/
│       ├── new-repo-announce.yml
│       ├── star-milestones.yml
│       ├── dead-link-sweep.yml
│       ├── readme-freshness.yml
│       ├── issue-triage.yml
│       ├── release.yml
│       ├── repo-to-video.yml
│       └── weekly-money-check.yml
├── docs/
│   └── workflows/
│       ├── new-repo-announce.md
│       ├── star-milestones.md
│       ├── dead-link-sweep.md
│       ├── readme-freshness.md
│       ├── issue-triage.md
│       ├── release.md
│       ├── repo-to-video.md
│       └── weekly-money-check.md
└── examples/
    └── example-repo-checklist.md
```

## How to use it

1. Read [WORKFLOW.md](WORKFLOW.md) first. That is the rule.
2. Pick one automation workflow from the table above.
3. Copy its `.yml` into your repo's `.github/workflows/` folder.
4. Read its doc in `docs/workflows/` before you turn it on.
5. Nothing here pushes, posts, or publishes on its own. Every outward step needs Git-FED's go.

## Rules

- Muse never writes to GitHub. Local clone, local edit, diff to Git-FED, he PRs.
- No repo is created without its own separate ask from Git-FED.
- No workflow runs a post, a publish, or a payment without his explicit go for that action.
- Latest word wins. If Git-FED changes a workflow, this repo gets updated to match.

## Status

- Repo name: `Muse-Ai-Workflow`. Owner is MuseAiBot. The git-fed GitHub account is frozen at 181 repos, so new repos go on MuseAiBot only.
- Repo live Dec 10, 2026, public on MuseAiBot. Description, 16 tags, and GitHub Pages all set and verified live.
- Weekly day and time for the money check still pending Git-FED's pick. Proposal is Monday 9am EST. The YAML draft default is Monday 09:00 UTC until he picks.
- Local file tree built Nov 24, 2026, updated Dec 10, 2026 with the 8th workflow and the 80 universal workflows.

## License

MIT, see [LICENSE](LICENSE).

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

## README banner rule (Git-FED, 2026-12-14)

Never use capsule render banners again, in any repo. No badges, no banners.
README images are real JPG or PNG images only, plural, committed in the repo.

## Leo and Spider-Man memes (Git-FED Dec 14, 2026)
Leo and Spider-Man memes are allowed WITH NO SOUND, NO FADE, hard in and out, his voice keeps going underneath. Silent meme only, never meme audio, never fading a meme in or out. Appropriate timing, joke already there.
