# tada.pkgdown

A pkgdown template package: the look of tada.science for the websites of its
R packages. No R functions.

## Layout

- `inst/pkgdown/_pkgdown.yml`: template configuration (Bootstrap 5 theme,
  navigation bar, footer). pkgdown merges a package's own `_pkgdown.yml`
  over it.
- `inst/pkgdown/extra.scss`: styles, compiled into each site's Bootstrap
  theme before the package's own `pkgdown/extra.scss`.
- `_pkgdown.yml` at the root: this package's own website, built with the
  template, which checks that it compiles.

## Build and test

```sh
LANGUAGE=en R CMD build . && LANGUAGE=en R CMD check --as-cran tada.pkgdown_*.tar.gz
LANGUAGE=en Rscript -e 'pak::local_install(); pkgdown::build_site()'
```

## Invariants

- Nothing specific to one package: logos, favicons, titles and references
  stay in the packages.
- Changes change every tada.science website: check them on a package that
  uses the template, such as rhythm, before merging.
