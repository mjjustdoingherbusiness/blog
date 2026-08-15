# MJ's personal blog

A minimal, static essay site built with HTML and CSS. It has no framework, JavaScript, package manager, or build step.

## Pages

- `index.html`: Homepage and essay index
- `about.html`: About page
- `posts/why-i-built-listahan.html`: First essay
- `posts/what-store-owners-actually-want.html`: Second essay
- `style.css`: Shared typography and responsive layout
- `.nojekyll`: Tells GitHub Pages to serve the files directly

## Publishing

In the repository's **Settings → Pages**, choose **Deploy from a branch**, then select the `main` branch and the `/ (root)` folder.

The published site will be available at:

https://mjjustdoingherbusiness.github.io/blog/

## Adding an essay

1. Copy an existing file in `posts/` and rename it with a short, lowercase filename.
2. Change the title, date, description, and essay text.
3. Add the essay title, date, and link to the correct year on `index.html`.
