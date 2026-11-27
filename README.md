# Yang Yang — academic website

Personal academic website of Yang Yang, Assistant Professor, School of Artificial Intelligence, The Chinese University of Hong Kong, Shenzhen.

Live website: https://yyt1002.github.io/

Built with [Academic Pages](https://github.com/academicpages/academicpages.github.io) and Jekyll. The upstream MIT license is retained in LICENSE.

## Editing

- `_pages/about.md`: homepage biography.
- `_pages/research.md`: research.
- `_pages/publications.html`: publication list.
- `_publications/`: publication entries.
- `_pages/contact.md`: contact and prospective-student information.
- `_config.yml`: profile, affiliation, email, and site metadata.
- `_data/navigation.yml`: navigation.
- `assets/css/personal.css`: personal styles.
- `files/`: downloadable BibTeX citations.

## Local preview

Requires Ruby 4.0 and Bundler.

```sh
bundle install
bundle exec jekyll serve --host 127.0.0.1
```

## Deployment

Pushes to `main` automatically build and deploy using the GitHub Actions workflow in `.github/workflows/jekyll.yml`. Repository Settings → Pages should use GitHub Actions. The production URL is configured in `_config.yml`; the workflow takes the base path from GitHub Pages settings.
