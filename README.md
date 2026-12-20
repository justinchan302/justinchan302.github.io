# Personal portfolio site

A Jekyll site for GitHub Pages: home page, project cards, one page per project, and a dated updates feed.

## Publish it (about 5 minutes)

1. On GitHub, create a **public** repo named `<your-username>.github.io`.
2. Put these files in it and push to `main`.
3. In the repo, go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After a minute the site is live at `https://<your-username>.github.io`.

Custom domain: add it under Settings → Pages, point your DNS at GitHub, and set `url:` in `_config.yml`.

## Make it yours

1. Edit `_config.yml`: name, tagline, lab, email, links.
2. Replace `assets/img/portrait.svg` with your photo (update the path in `index.html`), and put your CV at `assets/files/cv.pdf`.
3. Edit `about.md`.
4. Add updates in `_data/updates.yml` (newest first).

## Add a project

Copy `_projects/printed-actuator.md` to a new file, e.g. `_projects/my-gearbox.md`, and edit the front matter:

| Field | What it does |
|---|---|
| `title`, `summary`, `year`, `status` | Card and page header |
| `cover` | Card image and page hero (4:3 works best) |
| `featured: true` | Show on the homepage (first 3, by `order`) |
| `order` | Sort order (lower = first) |
| `video` | Short looping MP4 in `assets/video/` (keep it under a few MB) |
| `youtube` | YouTube video ID, if you'd rather embed |
| `model` | GLB file in `assets/models/` to enable the interactive 3D viewer |
| `specs` | Key/value table of specs |
| `links` | Buttons: CAD, code, paper, etc. |

The text below the front matter is regular Markdown or HTML.

### Tips for hardware pages
- Lead with motion: a looping video of the actuator working beats a still image.
- Export CAD to **GLB** (Fusion 360, SolidWorks and Onshape can export STEP/STL; convert to GLB in Blender, or with an online converter) and keep files under ~10 MB.
- Compress images (about 1600 px wide is plenty). Put long videos on YouTube.
- Check with your advisor before posting unpublished work.

## Preview locally (optional)

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000. You can skip this and just push to GitHub.
