
# Benchmark

Following was performed on AWS [p3.8xlarge instance](https://aws.amazon.com/ec2/instance-types/).\
Exact commands and story available here - https://github.com/cgi-estonia-space/ALUs-benchmark/blob/main/stories/run_maharashtra.sh \
Using ALUs version 1.6 available here - https://github.com/cgi-estonia-space/ALUs/releases/tag/v1.6.0
SNAP version - 9.3.0

## Single subswath

The subswath (IW2) contains full landmass hence, a perfect example to validate processing speed, since none of the areas are masked.

| coherence_1sw_srtm3                                                                           | min                  | max                  | mean                 | std dev              | valid percent | processing time  |
| ----------------------------------------------------------------------------------------------------- | -------------------- | -------------------- | -------------------- | -------------------- | ------------- | ---------------- |
| S1B_IW_SLC__1SDV_20210615T054959_20210615T055026_027363_0344A0_83FE_Orb_Stack_IW1_coh_deb_tc_snap.tif | 3.25E-07             | 0.9982516169548      | 0.24495544725691     | 0.17109892445358     | 60.65         | 54.002           |
| S1B_IW_SLC__1SDV_20210615T054959_20210615T055026_027363_0344A0_83FE_Orb_Stack_IW1_coh_deb_tc.tif      | 5.97E-06             | 0.9982390999794      | 0.24502154781951     | 0.17107058190715     | 60.65         | 11.229           |
|                                                                                                       | 5.64537683089836E-06 | 1.25169753999455E-05 | 6.61005626000077E-05 | 2.83425464299991E-05 | 0             | 4.80915486686259 |

Pixel by pixel comparison using tool called [rastcomp](https://github.com/cgi-estonia-space/rastcomp) results are below.
| DEM single subswath | bad pixels % | pixels different % | avg relative difference PPM |
|------------------------|--------------|--------------------|-----------------------------|
| SRTM3 | 0.000001 | 60.606648 | 1205.585935904053486 |

Pixel by pixel comparison shows that almost all pixels differ by some decimal point. But the average relative difference is actually around 0.1%. There are always little differences for floating point calculations between different ICs. These differences come from the interpolation of orbital information interpolation that are used by back-geocoding. Also some differences are introduced by coherence operation. Below is a colored average relative difference.

![](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/rastcomp_rel_err_legend.png)

![image](https://github.com/cgi-estonia-space/ALUs/assets/98521380/d6faa053-5015-48c3-8d19-670d11676a76)

Spots of difference accumulated from floating point calculations. See details - https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/GPU-GSTP-MPR-0008.pdf

![image](https://github.com/cgi-estonia-space/ALUs/assets/98521380/3581e3f9-03db-4e6c-a83f-d88740880902)



