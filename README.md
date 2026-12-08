# Mahsa Geshvadi: personal website

A single-page site: `index.html` (all HTML, CSS and JavaScript in one file) plus `cv.pdf`.

## Put it online with GitHub Pages (about 5 minutes)

1. Sign in to GitHub and create a **new public repository** named exactly
   `mahsageshvadi.github.io` (your username + `.github.io`).
2. In the new repo, click **Add file > Upload files**, drag in `index.html`, `cv.pdf`,
   `photo.jpg` and this `README.md`, then click **Commit changes**.
3. Go to **Settings > Pages**. Under "Build and deployment", set **Source** to
   "Deploy from a branch", choose branch **main** and folder **/ (root)**, then **Save**.
4. Wait a minute or two. Your site will be live at **https://mahsageshvadi.github.io**.

To update the site later, edit `index.html` on GitHub (pencil icon) or upload a new
version. Changes go live a minute after you commit.

## Things to fill in

**Your photo:** save it as `photo.jpg` (same folder as `index.html`) and upload it with
the other files. A portrait-style photo works best (taller than wide, at least 900 px tall);
it is cropped to fill the right side of the top box. Until you add it, a placeholder with your
initials shows instead.

Search `index.html` for these and replace them:

- `https://scholar.google.com/` with your Google Scholar profile URL (appears once in the header).
- The music visualization **Demo** link (currently your GitHub profile) with the
  project repo or a demo video.
- When the CVPR paper is public, add a `<p class="more"><a href="...">Paper</a></p>`
  line under its description, like the other papers.
- Replace `cv.pdf` with your newest CV whenever it changes (keep the same file name).

## Customizing

- **Colors** are at the top of the `<style>` block, under `:root`. `--accent` is the soft
  butter yellow behind your photo (also the small dot for your current job).
  Change that one value to try another color.
- **Fonts:** IBM Plex Sans for text and IBM Plex Mono for small details (venues, dates), loaded
  from Google Fonts at the top of `index.html`.
- **Adding a paper:** copy one `<li> ... </li>` block inside `<ul class="work">` and edit it.
- **Adding a job:** copy one `<li>` inside `<ol class="timeline">`. The newest job goes first.

## Optional: your own domain

Buy a domain (for example `mahsageshvadi.com`), then in **Settings > Pages > Custom domain**
enter it and follow GitHub's DNS instructions.
