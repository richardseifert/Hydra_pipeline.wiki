When running, the pipeline looks at a recipe log to determine how data should be grouped and reduced. Recipe logs can be generated with the following command:

`python ./hydra_pipeline.py recipe-log direc`,

where `direc` is a directory loacted in `indata/` that contains the data you want to reduce.



These recipe logs are generated based on the headers of images found in indata/direc, so it's **strongly advised** that you **check the recipe log** that was generated to ensure that it is correct and make changes where you see fit.



This hypothetical data consists of two pointings, 1 and 2. For each of these pointings, four types of images have been taken: flat, comp, sky, and object. Bias images have also been taken, denoted by IMAGE_TYPE = zero, but these images are not specific to any one pointing, so they have no value for POINTING.

Each line details one step of the reduction. It specifies the pointing, the image type, the filenames of images to use, and the numbers of fibers reduce.