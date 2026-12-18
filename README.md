# MapRoulette Docs

Documentation site for MapRoulette.org 

If you would like to contribute to this documentation, thank you!
* If you want to fix a typo, update something that's out-of-date, or add a page or section on a new topic, please feel free to open a PR. Though if you want to add a new page or make large changes to existing content, you should probably open an issue first to gather feedback on your proposed changes.
* If you have a video or article we should link to, feel free to open an issue and we will look at the best way to include it.

## Technical Details

This site is built using [Jekyll](https://jekyllrb.com/), and deployed to GitHub Pages by a GitHub Actions workflow on every push to `main`.

To build the website and preview it locally:

1. Install the Ruby version listed in `mise.toml`. With [mise](https://mise.jdx.dev/), run `mise install`.
2. Run `bundle install` to install Jekyll and the other dependencies listed in the Gemfile.
3. Run `bundle exec jekyll serve` to build and serve the site.
4. Go to http://localhost:4000 in your browser.

Jekyll rebuilds the site when you edit Markdown files, templates or styles, so refresh the page to see your changes. If you change `_config.yaml` or anything in `_plugins/`, restart Jekyll.

Search uses [Pagefind](https://pagefind.app/), which indexes the built site. To try search locally, run `npx pagefind@1.6.0 --site _site` (needs Node) after Jekyll has built the site. Jekyll leaves the index in place when it rebuilds, but it won't pick up your edits until you run Pagefind again.
