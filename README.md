# rachis project news source

[![Copier](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/copier-org/copier/master/img/badge/badge-grayscale-inverted-border-orange.json)](https://github.com/copier-org/copier)

## Development instructions

The following sub-sections illustrate how to develop this documentation.

### Create the development environment

To build this documentation locally for development purposes, first create your development environment.

```
cd news.rachis.org
conda env create -n news.rachis.org --file environment-files/readthedocs.yml
conda activate news.rachis.org
q2doc refresh-cache
```

### Build the book

Next, build the book:

```
make html
```

`make html` also runs `add_plausible.py` on the build output, before the data are copied in: it adds the snippet for the Plausible site `news.rachis.org` at https://stats.rachis.org to every page, because the book theme's `analytics_plausible` option can't add the inline `plausible.init()` call that the tracker needs.
The tracker ignores visits from `localhost`, so local builds record nothing (as do `make live` and the preview targets, which skip the script); remove the script and its line in the `Makefile` once the theme can add the snippet itself.

### Serve the book locally

Finally, run the following to serve the built documentation locally:

```
make serve
```

### Live preview during development

Alternatively, run the following to serve the book with live reload, so edits to source files appear in the browser without rebuilding:

```
make live
```

This uses `jupyter book start`, which serves the site at http://localhost:3000 by default.
Note that this serves through the live MyST theme, so run `make html` for a final check before publishing.

Have fun! 🍇
