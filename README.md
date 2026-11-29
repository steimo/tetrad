<h1 align="center"><img src="assets/favicon.svg" alt="" width="32" height="32" align="absbottom"><br>Tetrad of Media Effects</h1>

<p align="center">Try it at <a href="https://steimo.github.io/tetrad/">steimo.github.io/tetrad</a></p>

A worksheet for working through the Tetrad of Media Effects by Marshall and Eric McLuhan — a framework for analyzing how any medium or technology enhances, obsolesces, retrieves, and reverses. You name a technology and fill in the four effects yourself, with your notes flowing into the diagram, where the text in each quadrant can be scrolled if it runs long.

## Install

Prerequisites:

- Ruby 2.7.0 or newer
- Bundler (`gem install bundler`)

```bash
git clone https://github.com/steimo/tetrad
cd tetrad
bundle install
bundle exec jekyll serve --livereload --baseurl ""
```

Open **http://localhost:4000**.

> The `--baseurl ""` flag serves the site at the root for local development.
> In production it's hosted under `/tetrad` (see `_config.yml`), so without
> the flag the dev server would only respond at `http://localhost:4000/tetrad/`.

## Contributing

Ideas, bug reports and pull requests are all welcome. For bigger changes, it helps to open an issue first so we can talk it through.

## Credits

The tetrad of media effects was developed by Marshall McLuhan and Eric McLuhan
and published in *Laws of Media: The New Science* (University of Toronto Press, 1988).
This is an independent project and is not affiliated with or endorsed by the
McLuhan Estate or The McLuhan Institute.
