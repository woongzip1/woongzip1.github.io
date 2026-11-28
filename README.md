# woongzip1.github.io

Personal homepage of Woongjib Choi: <https://woongzip1.github.io>

Built with Jekyll on the [al-folio](https://github.com/alshedivat/al-folio) theme, heavily restyled.
Pushing to `main` builds and deploys the site through GitHub Actions (`.github/workflows/deploy.yml`).

## Where things live

| What                        | File                                                           |
| --------------------------- | -------------------------------------------------------------- |
| About page (bio, portrait)  | `_pages/about.md`, portrait at `assets/img/prof_pic.jpg`       |
| News on the About page      | `_news/announcement_*.md`                                      |
| Publications                | `_bibliography/papers.bib` (`selected={true}` shows on About)  |
| CV                          | `assets/pdf/CV.pdf` (rendered inline on `/cv/`)                |
| More about me               | `_pages/hobby.md`, with `_data/updates.yml`, `_data/gallery.yml` |
| Contact icons               | `_data/socials.yml`                                            |
| Site settings               | `_config.yml`                                                  |
| Styles                      | `_sass/` (colours and fonts in `_variables.scss`, `_themes.scss`) |

Images in `assets/img/` get resized `.webp` copies at build time (480/800/1400 px), so commit only the original.
Strip location data from phone photos before adding them.

## Run locally

Needs Ruby 3.3 and ImageMagick.

```bash
bundle install
LANG=C.UTF-8 bundle exec jekyll serve
```

Then open <http://localhost:4000>. `LANG=C.UTF-8` matters on machines whose default locale is not UTF-8:
without it the BibTeX parser fails on non-ASCII characters.
