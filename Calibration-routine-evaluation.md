


# Benchmark

Following was performed on AWS [p3.8xlarge instance](https://aws.amazon.com/ec2/instance-types/). Exact commands and story available here - https://github.com/cgi-estonia-space/ALUs-benchmark/blob/main/stories/run_maharashtra.sh

## Single subswath
The subswath (IW2) contains full landmass hence, a perfect example to validate processing speed, since none of the areas are masked.

| calibration_1sw_srtm3                                                                  | min      | max             | mean                 | std dev              | valid percent | processing time  |
| ----------------------------------------------------------------------------------------------- | -------- | --------------- | -------------------- | -------------------- | ------------- | ---------------- |
| S1A_IW_SLC__1SDV_20210722T005537_20210722T005604_038883_049695_2E58_tnr_Cal_IW2_deb_tc_snap.tif | 4.36E-09 | 139.63372802734 | 0.041358601134968    | 0.067379523830514    | 67.67         | 25.319           |
| S1A_IW_SLC__1SDV_20210722T005537_20210722T005604_038883_049695_2E58_tnr_Cal_IW2_deb_tc.tif      | 4.36E-09 | 139.63372802734 | 0.041358601134643    | 0.067379523766886    | 67.67         | 9.51             |
| Difference                                                                                      | 0        | 0               | 3.25003912671207E-13 | 6.36279917642923E-11 | 0             | 2.66235541535226 |

| calibration_1sw_copdem                                                                  | min      | max             | mean                 | std dev              | valid percent | processing time |
| ----------------------------------------------------------------------------------------------- | -------- | --------------- | -------------------- | -------------------- | ------------- | --------------- |
| S1A_IW_SLC__1SDV_20210722T005537_20210722T005604_038883_049695_2E58_tnr_Cal_IW2_deb_tc_snap.tif | 1.38E-09 | 96.673011779785 | 0.043002644066854    | 0.068440809284713    | 67.68         | 74.042          |
| S1A_IW_SLC__1SDV_20210722T005537_20210722T005604_038883_049695_2E58_tnr_Cal_IW2_deb_tc.tif      | 1.38E-09 | 96.673011779785 | 0.043002644066667    | 0.068440809284715    | 67.68         | 9.524           |
|                                                                                                 | 0        | 0               | 1.86996251816396E-13 | 1.99840144432528E-15 | 0             | 7.7742545149097 |

What can be clearly drawn is the processing speed difference with SNAP when SRTM3 and COPDEM 30m are used. COPDEM 30m has higher resolution, hence more pixel calculations are required in order to interpolate values for the raster. For GPU higher computing intensity does not matter and the processing time is equal, while CPU based solution clearly slows down. For this processing routine only terrain correction is affected.

Pixel by pixel comparison using tool called [rastcomp](https://github.com/cgi-estonia-space/rastcomp) results are below.
| DEM single subswath | bad pixels % | pixels different % | avg relative difference PPM |
|------------------------|--------------|--------------------|-----------------------------|
| SRTM3 | 0 | 1.615699 | 2.689596141238527 |
| COPDEM 30m | 0 | 0.288575 | 0.087527928773048 |

The match between pixels is superb. There are always little differences for floating point calculations between different ICs, but for calibration this is especially good. Again, COPDEM 30m results shine, since higher spatial resolution when interpolating pixel values gives less room for errors when approximating.

Below are colored relative difference rasters (differing pixels are hard to spot).

![](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/rastcomp_rel_err_legend.png)

**SRTM3**

![image](https://github.com/cgi-estonia-space/ALUs/assets/98521380/16197852-2bf3-434e-9170-3514e190d37f)

**COPDEM 30m**

![image](https://github.com/cgi-estonia-space/ALUs/assets/98521380/4cfdf9a7-ac78-4616-a893-a6599064eae9)



