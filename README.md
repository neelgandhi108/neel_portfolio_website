# Neel Gandhi — Personal Academic & Engineering Portfolio

Personal website for **Neel Gandhi** (AI/ML Engineer at Google, M.S. CS at Dartmouth, Ex-Goldman Sachs & Mercedes-Benz USA), built with Jekyll and the [AcademicPages](https://github.com/academicpages/academicpages.github.io) theme.

Live URL (once hosted on `neelgandhi108.github.io`): **https://neelgandhi108.github.io/**

## Local Development

```bash
bundle install
bundle exec jekyll serve --port 4000
```

Then open `http://localhost:4000/` in your browser.

## Repository Structure

- `_config.yml` — Site metadata, author sidebar profile, and collections configuration.
- `_data/navigation.yml` — Top navigation bar links.
- `_pages/` — Core pages (`about.md`, `experience.md`, `achievements.md`, `publications.md`, `portfolio.html`, `cv.md`).
- `_publications/` — 9 research publications with verified Crossref DOIs, citations, abstracts, and figures.
- `_portfolio/` — 8 flagship AI/ML, quantitative finance, robotics, and healthcare projects.
- `_sass/_custom.scss` — Light-mode visual polish and print-friendly CV styles.
- `images/` — Profile photo, favicons, project thumbnails, and publication figures.

## Optional Updates

- **OpenReview link**: Set `author.openreview` in `_config.yml` to display an OpenReview link in the left sidebar.
- **Downloadable CV PDF**: Place an updated PDF at `files/cv.pdf` and uncomment the download link in `_pages/cv.md`.

## License

Built on [AcademicPages](https://github.com/academicpages/academicpages.github.io) (a fork of [Minimal Mistakes](https://mademistakes.com/work/minimal-mistakes-jekyll-theme/)), licensed under the MIT License (see `LICENSE`).
