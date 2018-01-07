Welcome to the Hydra Reduction Pipeline wiki!

For a brief description of how to run the pipeline, visit the [Wiki](https://github.com/richardseifert/Hydra_pipeline/wiki/How-to-Run)

# Overview of Reductions

Reductions are broken down into 5 stages:
1. `flat`
    * Locate fibers
    * Generate fiber throughput map
2. `thar`
    * Determine wavelength solution
3. `skyflat`
    * Extract skyflat spectra
    * Make corrections to wavelength solution
4. `sky`
    * Extract a master sky spectrum
5. `target`
    * Extract target spectra

# Directory Structure
Data and reduction products are organized into three directories:
* `indata/`
* `calib/`
* `outdata/`

When the pipeline is reducing a directory of data (e.g. `direc`), it looks for raw data in `indata/direc/`, saves and loads intermediate reduction products to and from `calib/direc/`, and saves final products to `outdata/direc/`. While `indata/direc/` must be created by the user by moving a directory of data into `indata/` or by creating a symbolic link, `calib/direc/` and `/outdata/direc/` are created during execution.
