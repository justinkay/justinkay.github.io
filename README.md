# Justin Kay's website

A plain HTML and CSS site hosted at <https://justinkay.github.io/>, preserving
the original Jekyll site's layout, typography, and colors.
No Jekyll, Ruby, Sass, package installation, or build step is required. The only
JavaScript on the main pages is the existing Google Analytics tag.

## Edit the site

- `index.html`: biography, contact links, news, and six selected publications,
  with a Google Scholar link to the full list.
- `news.html`: the full news archive rendered from the original news layout.
- `style.css`: the original site's CSS, shared by the homepage and news archive.
- `images/`: local publication logos, diagrams, and the Caltech Fish Counting image,
  poster and presentation video. The profile photo is loaded from GitHub.
- `sitemap.xml`: the main pages to index; update it if you add or rename pages.

Edit content directly in the HTML. Add news to both `index.html` and `news.html`.
News and publication entries are table rows (`<tr>`), newest first. Keep the
existing row structure and inline styles when adding entries to preserve the
layout. Publication rows include an image cell and a text cell.
News dates use numeric year and month, for example `<time datetime="2026-12">2026-12</time>`.

The homepage shows the seven newest news rows. Keep older rows in the
`<details class="older-news">` table below them; the Show more / Show less
control works without JavaScript. `news.html` keeps the full archive visible.

## Preview locally

Double-click `index.html` to open it directly in your browser. Asset paths are
relative, so the same files work locally and on GitHub Pages.

You can also serve this directory:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit <http://127.0.0.1:8000>. Stop the server with Ctrl+C.

## GitHub Pages

GitHub Pages serves plain HTML, CSS, JavaScript, and media files. The empty
`.nojekyll` file in the repository root disables Jekyll processing, so GitHub
publishes the files directly.

In **Settings → Pages → Build and deployment**, use:

- **Source:** Deploy from a branch
- **Branch:** `master`
- **Folder:** `/ (root)`

Commit the HTML, CSS, media, and `.nojekyll`, then push to `master` to deploy.
No custom GitHub Actions workflow is needed. The migration is local until those
changes are committed and pushed.

The original `CNAME` file was empty, so there is no custom-domain configuration
to carry over. If you add a custom domain later, configure it in Pages settings
and update the canonical URLs, sitemap, and `robots.txt`.

See GitHub's [static-site publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site#static-site-generators).

## Credits

This repo began as a fork of [Leonid Keselman's Jekyll fork](https://github.com/leonidk/new_website)
of [Jon Barron's website](https://jonbarron.info/). The Jekyll layouts, data files,
posts, and Sass sources have been converted to static files; their history
remains in Git.

Publication images are stored locally in `images/`, so the site does not depend
on external image URLs. The MoveBench logo is the original animated GIF supplied
by Justin. The ACORN logo comes from the
[ACORN project page](https://timm.haucke.xyz/publications/acorn/), and the Scrub Data
framework figure comes from the [Scrub Data repository](https://github.com/justinkay/scrubdata#readme),
scaled down for use as a thumbnail.
The Align and Distill diagram is a local copy of the image supplied by Justin.
The Consensus-Driven entry uses its original overview figure.
