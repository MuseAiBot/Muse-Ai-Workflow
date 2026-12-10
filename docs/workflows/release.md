# Release

Trigger: Git-FED creates a tag, for example v0.1.0.
What it does: builds release notes from the commits since the last tag and drafts the release. It does not publish until Git-FED says so.
Git-FED approves: the tag, the notes, and the publish.
File: `.github/workflows/release.yml`
