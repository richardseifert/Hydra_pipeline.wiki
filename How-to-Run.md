# Requirements
* numpy (1.11.3)
* astropy (1.2.1)
* scipy (0.18.1)

# Quick Rundown

1) Move a directory with FITS images to be reduced into the `indata/` directory.

2) Run the command `python hydra_pipeline.py recipe-log direc`, where `direc` is a directory in `indata/` where the data is stored.

3) View the recipe log generated, located at `recipes/direc.recipe`. Make any changes you see fit.

4) Type the command, 

   `python hydra_pipeline.py full-reduce direc`.

   Which is equivalent to typing the following commands in order,

   `python hydra_pipeline.py flat direc`.

   `python hydra_pipeline.py thar direc`.

   `python hydra_pipeline.py sky direc`.

   `python hydra_pipeline.py target direc`.

5) Wait patiently. The current status is always printed to the screen. a log of reductions is saved in `outdata/direc/output.txt` and updates in real time.

6) Reduced data is saved in `outdata/direc/`

# Recipe Logs
When running, the pipeline looks at a recipe log to determine how to reduce the data. The recipe log tells the pipeline which images to use for each stage of the reduction, as well as which fibers should be used. Recipe logs can be generated with the following command:

`python ./hydra_pipeline.py recipe-log direc`,

where `direc` is a directory loacted in `indata/` that contains the data you want to reduce.

These recipe logs are generated based on the headers of images found in indata/direc, so it's **strongly advised** that you **check the recipe log** that was generated to ensure that it is correct and make changes where you see fit.


# Directory Structure
As the pipeline runs, it creates a directory in both `calib/` and `outdata/` in which to store results of the reduction.
