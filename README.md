# andrewstephenfletcher.com

My personal website: a blog about what I'm learning in AI safety, plus side projects. Built with [Quarto](https://quarto.org/).

## Structure

- `index.qmd`: home page
- `blog/posts/<post-name>/index.qmd`: blog posts, each with its own images and research notebooks
- `projects/`: project pages
- `_quarto.yml`: site settings, including the list of pages that get built
- `styles.css`: styling
- `references.bib`: shared bibliography

Notebooks are kept next to the posts they support, but are not published on the site.

## Working on the site

Requires [Quarto](https://quarto.org/docs/get-started/) and [uv](https://docs.astral.sh/uv/).

```bash
uv sync                          # install Python dependencies
uv run quarto preview            # preview locally
uv run quarto publish gh-pages   # build and publish
```

The live site is served from the `gh-pages` branch.

## Credits

Originally based on the [Quarto academic website template](https://github.com/drganghe/quarto-academic-website-template) by Gang He.
