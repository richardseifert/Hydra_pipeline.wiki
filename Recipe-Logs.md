When running, the pipeline looks at a recipe log to determine how data should be grouped and reduced. Recipe logs can be generated with the following command:

`python ./hydra_pipeline.py recipe-log direc`,

where `direc` is a directory loacted in `indata/` that contains the data you want to reduce.

These recipe logs are generated based on the headers of images found in indata/direc, so it's **strongly advised** that you **check the recipe log** that was generated to ensure that it is correct and make changes where you see fit.

Recipe logs are composed of lines which represent individual instructions for how a single reduction procedure should be carried out (Read more about reduction procedures [here](https://github.com/richardseifert/Hydra_pipeline/wiki#overview-of-reductions)). Each instruction has four elements: `POINTING`, `IMAGE_TYPE`, `FILE_NAMES`, `FIBER_NUMBERS`.
* `POINTING` - An ID for the pointing that this instruction pertains to.
* `IMAGE_TYPE` - The reduction procedure to use when carrying out this instruction.
* `FILE_NAMES` - Names of files to be reduced with this reduction procedure. These files must exist in `indata/direc/`.
* `FIBER_NUMBERS` - The fibers to reduce (1 - 100).

## Pointings

<span style="color:red">\*\*\*Some basic intro to what I mean by "pointing"***</span>.

Shown below is an example of a short recipe log with only two pointings. One is a skyflat pointing and the other is a science pointing. 

```
#POINTING,IMAGE_TYPE,FILE_NAMES,FIBER_NUMBERS
1,flat,test.fits Feb15_17002.fits Feb15_17003.fits Feb15_17004.fits Feb15_17006.fits Feb15_17007.fits,2 3 5 6 7 9 10 11 14 15 17 20 21 23 24 26 27 28 29 31 32 33 35 36 37 38 39 41 42 43 44 45 47 49 50 51 52 53 54 56 57 62 66 67 69 70 72 74 76 77 78 80 81 82 85 87 88 89 90 91 92 94 96
1,comp,Feb15_17001.fits,2 3 5 6 7 9 10 11 14 15 17 20 21 23 24 26 27 28 29 31 32 33 35 36 37 38 39 41 42 43 44 45 47 49 50 51 52 53 54 56 57 62 66 67 69 70 72 74 76 77 78 80 81 82 85 87 88 89 90 91 92 94 96
1,skyflat,Feb15_17008.fits Feb15_17009.fits Feb15_17010.fits Feb15_17011.fits Feb15_17012.fits Feb15_17013.fits,2 3 5 6 7 9 10 11 14 15 17 20 21 23 24 26 27 28 29 31 32 33 35 36 37 38 39 41 42 43 44 45 47 49 50 51 52 53 54 56 57 62 66 67 69 70 72 74 76 77 78 80 81 82 85 87 88 89 90 91 92 94 96

2,flat,Feb15_17014.fits Feb15_17015.fits,2 3 5 10 15 16 18 24 26 27 28 29 31 35 37 41 43 44 50 57 62 63 67 71 72 76 77 80 86 94 96 97 98 100
2,comp,Feb15_17016.fits Feb15_17020.fits,2 3 5 10 15 16 18 24 26 27 28 29 31 35 37 41 43 44 50 57 62 63 67 71 72 76 77 80 86 94 96 97 98 100
2,sky,Feb15_17017.fits Feb15_17018.fits Feb15_17019.fits,10 15 24 37 57 63 94 96 97
2,object,Feb15_17017.fits Feb15_17018.fits Feb15_17019.fits,2 3 5 16 18 26 27 28 29 31 35 41 43 44 50 62 67 71 72 76 77 80 86 98 100
```

The pointings, denoted by `1` and `2`, have two recipes in common; the `flat` and `comp` recipes (order never matters). These are necessary recipes for pointings to be reduced. This is because the procedures for `flat` and `comp` produce intermediate reduction products that are used in the other three reduction procedures, `skyflat`, `target`, and `sky`.