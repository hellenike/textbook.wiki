
# Running a local version of the web site

## Prerequisites

- ruby with bundler and jekyll plugins



## One option

- copy files from `docs` into `offline`.  Do not replace `_config.yml` or `Gemfile`.
- in the `offline` directory, run `bundle exec jekyll serve`.  (First time, you may need to run `bundle install`)

## Another option

- copy `_config.yml` and `Gemfile` into `docs`. Be sure not to commit and push these to github.
- in the `docs ` directory, run `bundle exec jekyll serve` (First time, you may need to run `bundle install`)