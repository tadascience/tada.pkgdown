# tada.pkgdown

<!-- badges: start -->
[![Lifecycle: experimental](https://img.shields.io/badge/lifecycle-experimental-orange.svg)](https://lifecycle.r-lib.org/articles/stages.html#experimental)
[![R-CMD-check](https://github.com/tadascience/tada.pkgdown/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/tadascience/tada.pkgdown/actions/workflows/R-CMD-check.yaml)
<!-- badges: end -->

The [pkgdown](https://pkgdown.r-lib.org) template of
[tada.science](https://tada.science) packages. It gives their websites the
look of tada.science: its pink, Source Sans Pro, handwritten titles, a
honeycomb down the right of the page, and the tada⬢science wordmark in the
navigation bar and the footer.

It is a
[template package](https://pkgdown.r-lib.org/articles/customise.html#template-packages):
it holds no R functions.

## Installation

```r
# install.packages("pak")
pak::pak("tadascience/tada.pkgdown")
```

## Usage

In the package's `_pkgdown.yml`:

```yaml
url: https://tada.science/<package>/

template:
  package: tada.pkgdown
```

and in its `DESCRIPTION`, so that the website workflow installs the
template:

```
Config/Needs/website: tadascience/tada.pkgdown
```

The package's own `_pkgdown.yml` is merged over the template's
[`inst/pkgdown/_pkgdown.yml`](inst/pkgdown/_pkgdown.yml): it sets its home,
reference and articles, and may override the navigation bar or the footer.
Styles of its own go in `pkgdown/extra.scss`, compiled after the template's
[`inst/pkgdown/extra.scss`](inst/pkgdown/extra.scss).

Favicons and the logo stay in each package: `pkgdown/favicon/` and
`man/figures/logo.svg`.
