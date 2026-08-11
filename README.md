# kanakdas.me

Personal academic website for Kanak Das, built with Jekyll and hosted on
GitHub Pages.

## Local development

Install the locked dependencies, then start the preview server:

```sh
RBENV_VERSION=3.1.2 rbenv exec bundle install
RBENV_VERSION=3.1.2 rbenv exec bundle exec jekyll serve --livereload
```

The site is available at <http://127.0.0.1:4000>.

Run a production-style build with:

```sh
RBENV_VERSION=3.1.2 JEKYLL_ENV=production rbenv exec bundle exec jekyll build
```

Homepage content lives in `_data/home.yml` and `_data/publications.yml`. The
homepage markup is in `index.html`, the shared site shell is in
`_layouts/default.html`, and the site-specific styles are in
`assets/css/style.scss`.

The sources under `archive/` preserve older public routes that are no longer
linked from the main navigation. Historical posts and projects remain in the
Jekyll-standard `_posts/` and `_projects/` directories.

The original portfolYOU theme is available under the MIT License in
[`LICENSE`](LICENSE).
