# blossom-rt.github.io

[![pages-build-deployment](https://github.com/blossom-rt/blossom-rt.github.io/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/blossom-rt/blossom-rt.github.io/actions/workflows/pages/pages-build-deployment)

Source repository for the personal academic and project website of **Jiahao Song (宋家豪)**, undergraduate student in Data Science and Big Data Technology at the College of Mathematics, Physics and Artificial Intelligence, China University of Petroleum-Beijing at Karamay.

Live site: https://blossom-rt.github.io

## Structure

| Path | Description |
| :--- | :--- |
| `_pages/about.md` | Homepage (`About Me`) |
| `_pages/portfolio.html`, `_portfolio/` | Categorized project showcase (9 projects, sorted by `order`) |
| `_pages/cv.md` | Online CV |
| `_includes/`, `_sass/` | Custom project cards, circular portfolio pagination, and contrast-theme styles |
| `images/` | Portrait avatar and curated project visuals (`images/projects/`) |
| `_config.yml`, `_data/navigation.yml` | Site configuration and top navigation |

## Local Preview (Docker)

```bash
docker compose up
```

Then open `http://localhost:4000`. Markdown and SCSS changes rebuild automatically via Jekyll live-reload; edits to `_config.yml` require restarting the container:

```bash
docker compose restart
```

## Credits & License

Built with [Jekyll](https://jekyllrb.com/) and [AcademicPages](https://github.com/academicpages/academicpages.github.io), a fork of [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/). Licensed under the [MIT License](LICENSE).
