# sem

This is the R package `sem`, maintained by Zhenghua Nie and the package
contributors.

This repository is a migration of the `sem` project from
[R-Forge](https://r-forge.r-project.org/projects/sem/). The package provides
functions for fitting general linear structural equation models, including
models with observed and latent variables using the RAM approach, as well as
structural equations in observed-variable models using two-stage least squares.

## Installation

Install the stable release from [CRAN](https://CRAN.R-project.org/package=sem):

```r
install.packages("sem", dependencies = TRUE)
```

To install the development version directly from GitHub:

```r
# install.packages("remotes")
remotes::install_github("ZhenghuaNie/sem")
```

## Documentation

The package documentation is available on
[CRAN](https://CRAN.R-project.org/package=sem). Once installed, view the
package overview and help topics with:

```r
help(package = "sem")
```
