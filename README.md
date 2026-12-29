# Work zone demo page

Static, single-page site for the poster QR code. No build step and no external services: `index.html` plus the files in `assets/`.

## Preview locally

```powershell
python -m http.server 8000
```

Open <http://localhost:8000>.

## Publish with GitHub Pages

1. Create a new **public** repository for this folder only. Do not publish the private pipeline repository.
2. Push these files to the `main` branch.
3. In the repository: **Settings -> Pages -> Build and deployment -> Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Open the published URL, then generate the QR code from that exact HTTPS address.

## Assets

| File | Purpose |
|---|---|
| `assets/demo_720p.mp4` | Video shown on the page (small, phone friendly) |
| `assets/demo_1080p.mp4` | Full HD download linked under the video |
| `assets/demo_poster.jpg` | Frame shown before playback |
| `assets/pipeline_overview.png` | Slide image from the ITS Midwest webinar |

Videos are encoded as H.264/AAC with the index at the start of the file so playback begins quickly.
