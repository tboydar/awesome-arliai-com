# Weekly Update Guide

This repo is designed to stay fresh: Arli AI's model catalog changes weekly (fine-tunes get added and replaced constantly), and its public monitoring API makes the changes easy to track. This guide shows how to produce a new weekly report in ~10 minutes.

## Why this works

Arli AI exposes **key-free public endpoints**:

- `GET https://api.arliai.com/model/all` — full per-model specs, 24h usage, TTFT, leaderboard ratings
- `GET https://api.arliai.com/model/busyness/live` — live busyness per model group

Every commit adds a dated `weekly/snapshot-YYYY-MM-DD.md`, and the script diffs against the previous snapshot automatically — so each week's report shows **what's new** (added/removed models, usage shifts, new ratings).

## Weekly routine (~10 min)

1. **Generate the snapshot** (diffs against last week automatically):
   ```bash
   python3 scripts/snapshot.py
   ```
   Review the output — especially `Changes since last snapshot`.
2. **Check the sitemap for new pages** (new model pages / new docs sections):
   ```bash
   curl -s https://www.arliai.com/sitemap.xml | grep -oE '<loc>[^<]*</loc>' | sed 's/<\/\?loc>//g' | grep -v '/\(ja\|id\|ko\|zh\)/' | sort > /tmp/sitemap-now.txt
   git show HEAD:docs/SITEMAP-BASELINE.txt > /tmp/sitemap-old.txt 2>/dev/null || touch /tmp/sitemap-old.txt
   diff /tmp/sitemap-old.txt /tmp/sitemap-now.txt || true
   cp /tmp/sitemap-now.txt docs/SITEMAP-BASELINE.txt   # keep baseline in repo
   ```
3. **Check official channels for announcements** (5 min):
   - Reddit: https://www.reddit.com/r/ArliAI/ (new posts by u/Arli_AI)
   - HuggingFace: https://huggingface.co/ArliAI (new model publishes)
4. **Add findings to the snapshot** manually if needed (pricing changes, policy updates, new site features). Pricing page changes can be verified against `docs/en/02-pricing.md`.
5. **Update `CHANGELOG.md`** (one bullet per notable change) and commit:

   ```bash
   git add weekly/ CHANGELOG.md docs/
   git commit -m "weekly: snapshot YYYY-MM-DD"
   git push
   ```
   > Repo rule: confirm the changed-file list with Dar before committing.

## Report template (for manual notes)

Append to the generated snapshot or create `weekly/notes-YYYY-MM-DD.md`:

```markdown
## This week's notes — YYYY-MM-DD

- New models: ...
- Removed / offline: ...
- Usage shifts: ...
- Pricing / policy changes: ...
- Community buzz (Reddit / HF): ...

> Source: <urls>
```

## What to watch

| Signal | Where | Why it matters |
|---|---|---|
| Model additions (`addedAt` in last 7 days) | `/model/all` | New fine-tunes drop frequently; big-base additions (GLM/DeepSeek class) are milestones |
| `status: false` | `/model/all` | Model taken offline — catalog shrinkage |
| Busyness leader change | `/model/busyness/live` | Shifts in what the community actually runs |
| Rating population | `/model/all` `ratingCount` | The leaderboard is gradually filling in |
| Pricing page wording | `/pricing` | Plan changes (e.g. the vanished Starter plan) |
| OpenRouter listing | openrouter.ai/arliai | If it revives, ecosystem story changes |

---

*Unofficial guide; not affiliated with Arli AI.*
