# leonardolupori.github.io

Personal website, built with [Jekyll](https://jekyllrb.com) by GitHub Pages. Every change on the `main` branch is online after about a minute.

## How to change something

| What | Where |
| --- | --- |
| All texts and links | `_data/content.yml` |
| Colours, fonts and layout | `assets/style.css` |
| Structure of the home page | `index.html` |
| Menu and page frame | `_layouts/default.html` |
| Drawing of the cells | `_includes/cells.svg` |
| Let search engines list the site | `public: true` in `_config.yml` |

To add a file such as a CV, put it in `assets/` and use its address (for example `/assets/cv.pdf`) in `_data/content.yml`.

## See it on your computer (optional)

This needs [Ruby](https://www.ruby-lang.org).

```
gem install jekyll -v 3.10.0
gem install kramdown-parser-gfm webrick
jekyll serve
```

Then open <http://localhost:4000>.

## Fonts

Fraunces, Figtree and Reenie Beanie are free fonts under the SIL Open Font License. The licenses are in `assets/fonts/`.
