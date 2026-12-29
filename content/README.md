# Content

End-to-end AI content pipeline — from ideation to published carousel to performance retro.

## Workflows

| Workflow | Trigger | What It Produces | Status |
|----------|---------|------------------|--------|
| [**WeeklyIdeation**](./weekly-ideation/) | Weekly | Evidence-backed content ideas aligned with voice & channel rules | ✅ Active |
| [**ContentRetro**](./content-retro/) | Weekly | Multi-channel post performance analysis, pattern insights, metrics sync | ✅ Active |
| [**ContentEditor**](./content-editor/) | `"Review my video script"` | Script/edit review, 12-point quality gate, clip inventory | ✅ Active |
| [**VideoThumbnailGenerator**](./video-thumbnail-generator/) | `"Generate a thumbnail for my video"` | Branded 1920×1080 LinkedIn video thumbnail (face + screen + hook) | ✅ Active |
| [**Byte**](./byte/) | `"Byte sobre [news/idea]"` | Recordable 20–40s Spanish short-form video script (IG/TikTok) from a news item or idea | ✅ Active |
| [**ContentPackageGenerator**](./content-package-generator/) | `"Create the post for [title]"` | LinkedIn post + 7-slide carousel + video script (evolved into modular voice & visual skills) | 📦 Legacy / Modularized |

## Example

**Input:**
```
"Create the post for 'Why I built an AI operating system'"
```

**Output:**
- 1 LinkedIn post written in my voice (not generic AI tone)
- 7-slide editorial carousel with composited images (Gemini-generated)
- 45-second video script for short-form content
- Total cost: ~$0.87 per package
- Notion page updated: status moves from Backlog → Drafted

## How it works

Modular content skills enforce strict editorial voice and channel rules, stage drafts and media without auto-publishing, preflight and quality-gate short-form videos, and composite branded thumbnails. WeeklyIdeation surfaces evidence-backed topics aligned with active pillars, and ContentRetro syncs weekly analytics back to Notion and Google Sheets to show what actually resonates.

## Stack

Multi-model LLMs · Python · Pillow / ffmpeg · Notion API · Buffer (drafts only) · Google Drive & Sheets
