When running, the pipeline looks at a recipe log to determine how data should be grouped and reduced. Recipe logs can be generated with the following command:

`python ./hydra_pipeline.py recipe-log direc`,

where `direc` is a directory loacted in `indata/` that contains the data you want to reduce.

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

These recipe logs are generated based on the headers of images found in indata/direc, so it's **strongly advised** that you **check the recipe log** that was generated to ensure that it is correct and make changes where you see fit.



Shown below is an example recipe log,

    #POINTING,IMAGE_TYPE,FILE_NAMES,FIBER_NUMBERS
    ,zero,Feb13_16043.fits Feb13_16071.fits,
    1,flat,Feb13_16018.fits,2 4 5 6 7 8 13 15 16 17 18 20 21 23 25 26 27 28 29 31 33 35 37 39 40 41 42 43 44 47 50 51 52 54 57 58 61 62 63 64 65 67 69 70 71 73 74 76 78 79 82 83 84 85 86 87 88 91 96 97 98 99
    1,comp,Feb13_16019.fits Feb13_16023.fits,2 4 5 6 7 8 13 15 16 17 18 20 21 23 25 26 27 28 29 31 33 35 37 39 40 41 42 43 44 47 50 51 52 54 57 58 61 62 63 64 65 67 69 70 71 73 74 76 78 79 82 83 84 85 86 87 88 91 96 97 98 99
    1,sky,Feb13_16020.fits Feb13_16021.fits Feb13_16022.fits,2 7 17 28 33 39 41 52 67 83 97
    1,object,Feb13_16020.fits Feb13_16021.fits Feb13_16022.fits,4 5 6 8 13 15 16 18 20 21 23 25 26 27 29 31 35 37 40 42 43 44 47 50 51 54 57 58 61 62 63 64 65 69 70 71 73 74 76 78 79 82 84 85 86 87 88 91 96 98 99
    2,flat,Feb13_16029.fits,2 5 6 10 15 16 17 18 21 24 26 27 28 32 33 37 38 39 40 41 42 43 44 51 57 58 61 62 63 64 66 67 71 73 76 77 78 81 82 83 84 85 87 88 90 91 94 96 98
    2,comp,Feb13_16024.fits Feb13_16028.fits,2 5 6 10 15 16 17 18 21 24 26 27 28 32 33 37 38 39 40 41 42 43 44 51 57 58 61 62 63 64 66 67 71 73 76 77 78 81 82 83 84 85 87 88 90 91 94 96 98
    2,sky,Feb13_16025.fits Feb13_16026.fits Feb13_16027.fits,16 17 32 33 38 42 43 77 82 94 96
    2,object,Feb13_16025.fits Feb13_16026.fits Feb13_16027.fits,2 5 6 10 15 18 21 24 26 27 28 37 39 40 41 44 51 57 58 61 62 63 64 66 67 71 73 76 78 81 83 84 85 87 88 90 91 98

This hypothetical data consists of two pointings, 1 and 2. For each of these pointings, four types of images have been taken: flat, comp, sky, and object. Bias images have also been taken, denoted by IMAGE_TYPE = zero, but these images are not specific to any one pointing, so they have no value for POINTING.

Each line details one step of the reduction. It specifies the pointing, the image type, the filenames of images to use, and the numbers of fibers reduce.