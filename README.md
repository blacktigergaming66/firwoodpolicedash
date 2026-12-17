# Video Share

A simple static website for sharing videos with permanent links, hosted on GitHub Pages.

## Setup

1. **Create a new repository** on GitHub (e.g. `video-share`).
2. **Upload this site** — add `index.html` to the root of the repo.
3. **Create a `/videos` folder** in the repo and upload your video files there.
4. **Edit `index.html`**:
   - Change `REPO_USER` to your GitHub username
   - Change `REPO_NAME` to your repository name
   - Add your video files to the `videos` array in the script (file name + title)
5. **Enable GitHub Pages**: Settings → Pages → Source: Deploy from a branch → `main` (or `master`) → `/root` → Save.

## How it works

- Each video in the `/videos` folder gets a permanent link:
  `https://<user>.github.io/<repo>/videos/filename.mp4`
- Anyone with the link can watch the video — no login required.
- To add more videos, just upload them to `/videos`, update the `videos` array in `index.html`, and commit.

## Notes

- GitHub repos have a soft limit of ~1 GB per repo and 100 MB per file. For larger videos, use [Git LFS](https://git-lfs.github.com/) or host videos elsewhere and link to them.
- Videos are served directly from GitHub Pages, so links are permanent as long as the repo and file exist.
