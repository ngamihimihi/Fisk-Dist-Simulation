# Log-Logistic Distribution Simulation Study

## Github link: 

https://github.com/ngamihimihi/Fisk-Dist-Simulation

## Overview

This project investigates pseudorandom number generation from the Log-Logistic (Fisk) distribution and compares Maximum Likelihood Estimation (MLE) and Probability-Weighted Moments (PWM) for parameter estimation.

## Requirements

- R
- RStudio 
- LaTeX distribution (TinyTeX recommended)

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/ngamihimihi/Fisk-Dist-Simulation.git
```

### 2. Open the R Project

Open the `.Rproj` file in RStudio. This activates the project-specific environment managed by `renv`.

### 3. Restore R package dependencies

Install `renv` if it is not already installed:

```r
install.packages("renv")
```

Restore all required R packages and their recorded versions:

```r
renv::restore()
```

### 4. Install LaTeX (if not already available)

The report uses PDF output through `bookdown::pdf_document2`. A LaTeX distribution is therefore required.

Install TinyTeX using:

```r
install.packages("tinytex")
tinytex::install_tinytex()
```

## Running the Analysis

Open `Fisk-distribution-simulation.Rmd` in RStudio and click **Knit** to generate the PDF report.

Alternatively, run:

```r
rmarkdown::render("Fisk-distribution-simulation.Rmd")
```

## Reproducibility

The project uses `renv` to manage R package dependencies. Package versions are recorded in `renv.lock`, allowing other users to restore the same package environment using `renv::restore()`.
