# Max Demirdilek's academic website

This repository contains the source for my personal academic website:

**https://maxdemirdilek.github.io/**

## Technology

The site is built with Jekyll and hosted by GitHub Pages.

## Local preview

### 1. Install Ruby and Bundler

Use a Ruby version supported by the repository. Then install dependencies:

```bash
bundle install
```

### 2. Start the local server

```bash
bundle exec jekyll serve
```

Open the address printed in the terminal, usually:

```text
http://127.0.0.1:4000/
```

### 3. Build the site

```bash
bundle exec jekyll build
```

## Content

- Main page: `_pages/about.md`
- Research: `_pages/research.md`
- CV data: `assets/json/resume.json`
- Images: `assets/img/`
- PDFs and 3D files: `assets/pdf/`
- Project entries: `_projects/`
- News entries: `_news/`

The site is based on the [al-folio Jekyll theme](https://github.com/alshedivat/al-folio). The upstream template documentation is retained in its original files where useful.

## Editing

Edit a Markdown or Liquid file, preview it locally, and verify that:

- the Jekyll build succeeds;
- every new link works;
- images have useful alternative text;
- the page works on mobile and desktop widths;
- no personal or sample placeholder information remains.
