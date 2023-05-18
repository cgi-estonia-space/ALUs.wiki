


# Benchmark

Following was performed on AWS [p3.8xlarge instance](https://aws.amazon.com/ec2/instance-types/). Exact commands and story available here - https://github.com/cgi-estonia-space/ALUs-benchmark/blob/main/stories/run_maharashtra.sh

## Single subswath
The subswath (IW2) contains full landmass hence, a perfect example to validate processing speed, since none of the areas are masked.

| calibration_1sw_srtm3                                                                  | min      | max             | mean                 | std dev              | valid percent | processing time  |
| ----------------------------------------------------------------------------------------------- | -------- | --------------- | -------------------- | -------------------- | ------------- | ---------------- |
| S1A_IW_SLC__1SDV_20210722T005537_20210722T005604_038883_049695_2E58_tnr_Cal_IW2_deb_tc_snap.tif | 4.36E-09 | 139.63372802734 | 0.041358601134968    | 0.067379523830514    | 67.67         | 25.319           |
| S1A_IW_SLC__1SDV_20210722T005537_20210722T005604_038883_049695_2E58_tnr_Cal_IW2_deb_tc.tif      | 4.36E-09 | 139.63372802734 | 0.041358601134643    | 0.067379523766886    | 67.67         | 9.51             |
| Difference                                                                                      | 0        | 0               | 3.25003912671207E-13 | 6.36279917642923E-11 | 0             | 2.66235541535226 |

