When running, the pipeline looks at a recipe log to determine how data should be grouped and reduced. Recipe logs can be generated with the following command:

`python ./hydra_pipeline.py recipe-log direc`,

where `direc` is a directory loacted in `indata/` that contains the data you want to reduce.

These recipe logs are generated based on the headers of images found in indata/direc, so it's **strongly advised** that you **check the recipe log** that was generated to ensure that it is correct and make changes where you see fit.

Recipe logs are composed of lines where each line describes a single reduction procedure to carry out (Read more about reduction procedures [here](https://github.com/richardseifert/Hydra_pipeline/wiki#overview-of-reductions)).