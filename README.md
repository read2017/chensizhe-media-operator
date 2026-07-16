# chensizhe-media-operator

Codex skill for the "沉思哲｜AI私教搭建" account media operation workflow.

## What It Does

This skill helps with:

- Searching media and AI-related trends
- Generating topic ideas
- Maintaining `chensizhe/content/topic-list.md`
- Creating detailed scripts and drafts
- Writing Xiaohongshu, Douyin, and WeChat Channels copy
- Producing cover prompts and 6-9 image-card prompts
- Updating publishing data and periodic reviews

## Install

Copy this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R chensizhe-media-operator ~/.codex/skills/
```

Restart Codex or refresh skills if needed.

## Entry Point

The skill definition is in `SKILL.md`.

## Notes

The skill expects or creates this content workspace in the active project:

```text
chensizhe/content/
  topic-list.md
  topics/
  hotspots/
  reviews/
  assets/
```
