# Requirements
* numpy (1.11.3 or better)
* astropy (1.2.1 or better)
* scipy (0.18.1 or better)

# Quick Start

1) Move a directory (e.g. `direc`) with raw Hydra data into the `indata/` directory. From now on, `direc` refers to this directory.

2) Run the command `python hydra_pipeline.py recipe-log direc`. [More about recipe logs](https://github.com/richardseifert/Hydra_pipeline/wiki/Recipe-Logs).

3) View the recipe log generated, located at `recipes/direc.recipe`. Make any changes you see fit based on which files and fibers you want to be reduced.

4) Type the command, 

   `python hydra_pipeline.py full-reduce direc`,

   which is equivalent to typing the following commands in order:

   `python hydra_pipeline.py flat direc`,

   `python hydra_pipeline.py thar direc`,

   `python hydra_pipeline.py sky direc`,

   `python hydra_pipeline.py skyflat direc`,

   `python hydra_pipeline.py target direc`.

5) Wait patiently. The current status is always printed to the screen. a log of reductions is saved in `outdata/direc/output.txt` and updates in real time.

6) Reduced data is saved in `outdata/direc/`


