When running, the pipeline looks at a recipe log to determine how data should be grouped and reduced. Recipe logs can be generated with the following command:

`python ./hydra_pipeline.py recipe-log direc`,

where `direc` is a directory loacted in `indata/` that contains the data you want to reduce.

These recipe logs are generated based on the headers of images found in indata/direc, so it's **strongly advised** that you **check the recipe log** that was generated to ensure that it is correct and make changes where you see fit.

Recipe logs are composed of lines which represent individual instructions for how a single reduction procedure should be carried out (Read more about reduction procedures [here](https://github.com/richardseifert/Hydra_pipeline/wiki#overview-of-reductions)). Each instruction has four elements: `POINTING`, `IMAGE_TYPE`, `FILE_NAMES`, `FIBER_NUMBERS`.
* `POINTING` - An ID for the pointing that this instruction pertains to.
* `IMAGE_TYPE` - The reduction procedure to use when carrying out this instruction.
* `FILE_NAMES` - Names of files to be reduced with this reduction procedure. These files must exist in `indata/direc/`.
* `FIBER_NUMBERS` - The fibers to reduce (1 - 100).

Lines are grouped into pointings which ideally correspond to different physical pointings of the telescope during data collection. A pointing 