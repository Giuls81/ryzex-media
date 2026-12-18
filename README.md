# RyzeX Media

Public image assets for RyzeX Trade social-media posts.

These images are referenced by `ryzex-publisher` when scheduling product posts on Facebook (via Buffer). They live on GitHub Pages so Buffer's crawler can fetch them from a stable public URL.

Base URL: https://giuls81.github.io/ryzex-media/

## Assets

| Product | Filename |
|---|---|
| Apex AI | `apexai.png` |
| Dip Raider | `diprider.png` |
| Hero Sailor | `herosailor.png` |
| Pulse Hunter | `pulsehunte.png` |
| RyzeX Signals | `signals.png` |
| Strategy Finder | `strategyfinder.jpg` |
| Trend Sniper | `trendsniper.png` |

## Updating an asset

1. Replace the file in this repo (same filename)
2. Commit + push to `main`
3. GitHub Pages rebuilds within 1-2 minutes
4. Buffer will pick up the new image on the next scheduled post that references it

## Reels (video, 9:16)

Product reels for Facebook (Buffer posts them as `reel`). Folder `reel/`, one file per product:
`reel/<id>-v1.mp4` with id = `pulse-hunter`, `trend-sniper`, `hero-sailor`, `dip-raider`, `apex-ai`,
`ryzex-signals`, `strategy-finder` (1080x1920, H.264 + AAC, faststart).

Example: https://giuls81.github.io/ryzex-media/reel/pulse-hunter-v1.mp4

A new cut gets a new name (`-v2.mp4`), never overwrite a published one. Do not delete the images: they are the fallback.
