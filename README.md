# montage-skills

Agent skills for [Montage](https://ukumi.ai) covering video import, finding and exporting clips, social scheduling, and transcript-based writing and research via the Montage MCP server.

## Install

```bash
npx skills add ukumi-ai/montage-skills
```

Or find them on [skills.sh](https://skills.sh).

## Skills

| Skill | What it does |
|-------|--------------|
| [start-here](skills/start-here/SKILL.md) | See what Montage can do with your videos and pick a next step. |
| [import-video](skills/import-video/SKILL.md) | Import a video from a Google Drive or Dropbox link and report when it's ready. |
| [find-clips](skills/find-clips/SKILL.md) | Find the best clips for Shorts, Reels, TikTok or LinkedIn and save them as editable clips. |
| [export-clips](skills/export-clips/SKILL.md) | Render clips into downloadable files, optionally with a public share link. |
| [schedule-posts](skills/schedule-posts/SKILL.md) | Write captions and schedule clips on your social accounts through an approval you confirm. |
| [repurpose-recording](skills/repurpose-recording/SKILL.md) | Turn one recording into posts, a blog, a newsletter, show notes or a summary. |
| [research-recordings](skills/research-recordings/SKILL.md) | Answer a question across recordings with timestamped quotes. |

These skills require a connected Montage MCP server. Available workflows depend on the capabilities the connected server reports.

## Adding a skill

Drop a new directory under `skills/<name>/` containing a `SKILL.md` with `name` and `description` frontmatter, then push to `main`.
