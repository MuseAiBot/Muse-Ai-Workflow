# New-Repo Announce

Trigger: a new repo is created, manually.
What it does: builds a draft announcement — repo name, link, one-line pitch, and three length versions (full, 500 words, under 250 words) — and saves it as a draft file. It does not post anywhere.
Git-FED approves: the exact copy, and where it goes, before anything is posted.
File: `.github/workflows/new-repo-announce.yml`
