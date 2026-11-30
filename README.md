# Ishan Mishra: research profile

Source for https://ishan2059.github.io, built on the [AcademicPages](https://github.com/academicpages/academicpages.github.io) Jekyll template (theme unchanged).

What's left to fill is in [TODO.md](TODO.md).

## Where things live

| Page | File |
|------|------|
| About (home) | `_pages/about.md` |
| Research | `_pages/research.md` |
| Projects list | `_pages/portfolio.html` |
| Each project | `_portfolio/0N-name.md` (sorted by `order:` in the front matter) |
| CV | `_pages/cv.md` |
| Writing | `_pages/writing.md` |
| Sidebar, site settings | `_config.yml` |
| Top navigation | `_data/navigation.yml` |
| PDFs | `files/` |
| Photo, images | `images/` |

## Editing

Edit any file on github.com (pencil icon) or locally, then commit to `master`. The GitHub Actions workflow in `.github/workflows/jekyll.yml` rebuilds and deploys the site in 1–2 minutes. Progress shows in the repo's **Actions** tab.

## Deploying from scratch

1. Create a public repo named exactly `Ishan2059.github.io`.
2. Push this folder to its `master` branch:
   ```
   git init -b master
   git add -A
   git commit -m "Initial site"
   git remote add origin https://github.com/Ishan2059/Ishan2059.github.io.git
   git push -u origin master
   ```
3. In the repo, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. Wait for the "Deploy Academic Pages template site to Pages" run to finish in **Actions**. The site is then live at https://ishan2059.github.io.

## Optional: custom subdomain (e.g. research.ishanmishra.com.np)

1. At your DNS provider for `ishanmishra.com.np`, add a record: type `CNAME`, name `research`, value `ishan2059.github.io`.
2. In the repo, go to **Settings → Pages → Custom domain**, enter `research.ishanmishra.com.np` and save. With the GitHub Actions source, this setting does the job, and a `CNAME` file in the repo is not needed.
3. Once the DNS check passes, tick **Enforce HTTPS**.
4. Change `url` in `_config.yml` to `https://research.ishanmishra.com.np` and commit.
