
# Running a local version of the web site

## Prerequisites

- ruby with bundler and jekyll plugins


## One option

- copy files from `docs` into `offline`.  Do not replace `_config.yml` or `Gemfile`.
- in the `offline` directory, run `bundle exec jekyll serve`

## Another option

- copy `_config.yml` and `Gemfile` into `docs`. Be sure not to commit and push these to github.
- in the `docs ` directory, run `bundle exec jekyll serve`