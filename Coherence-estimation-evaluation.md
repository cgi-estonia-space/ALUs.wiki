
# Benchmark

The sections below describe comparison of ALUs-generated Sentinel-1 coherence products to respective SNAP-generated products. 

The benchmarking exercise was performed on AWS [p3.8xlarge instance](https://aws.amazon.com/ec2/instance-types/).\
The exact commands and story available here - https://github.com/cgi-estonia-space/ALUs-benchmark/blob/main/stories/run_maharashtra.sh \
The benchmarking exercise uses ALUs version 1.6, available here - https://github.com/cgi-estonia-space/ALUs/releases/tag/v1.6.0 \
SNAP version - 9.3.0

Input scenes:
* S1A_IW_SLC__1SDV_20210703T055050_20210703T055117_038609_048E45_35F7
* S1B_IW_SLC__1SDV_20210721T055001_20210721T055028_027888_0353E2_E1B5

## Single subswath

A single subswath level benchmark was performed on ... (product name shown in table below). The subswath (IW2) contains full landmass, hence it provides a perfect example to validate processing speed, since none of the areas are masked out during the terrain correction step. Although reference and secondary scenes are in offset which would lessen the calculations (6 bursts out of the 9 maximum).

The two tables below show the pixel value comparison for Coherence estimation routine outputs.

| 1sw_srtm3                                                                           | min                  | max                  | mean                 | std dev              | valid percent | processing time  |
| ----------------------------------------------------------------------------------------------------- | -------------------- | -------------------- | -------------------- | -------------------- | ------------- | ---------------- |
| SNAP | 3.25E-07             | 0.9982516169548      | 0.24495544725691     | 0.17109892445358     | 60.65         | 54.002           |
| ALUs      | 5.97E-06             | 0.9982390999794      | 0.24502154781951     | 0.17107058190715     | 60.65         | 11.229           |
| Difference                                                                                                     | 5.64537683089836E-06 | 1.25169753999455E-05 | 6.61005626000077E-05 | 2.83425464299991E-05 | 0             | 4.80915486686259 |

Pixel by pixel comparison of SNAP and ALUs outputs using a tool called [rastcomp](https://github.com/cgi-estonia-space/rastcomp) results are shown below.
| DEM single subswath | bad pixels % | pixels different % | avg relative difference PPM |
|------------------------|--------------|--------------------|-----------------------------|
| SRTM3 | 0.000001 | 60.606648 | 1205.585935904053486 |

Pixel by pixel comparison shows that almost all pixels differ by some decimal point, but the average relative difference is actually around 0.1%. There are always little differences for floating point calculations between different ICs. These differences come from the interpolation of orbital information interpolation that are used by back-geocoding. Also some differences are introduced by coherence operation. Below is a colored average relative difference.

![](https://private-user-images.githubusercontent.com/98521380/390694720-6abab687-e440-4071-ab8b-b523882aedc9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzI3ODg2MTMsIm5iZiI6MTczMjc4ODMxMywicGF0aCI6Ii85ODUyMTM4MC8zOTA2OTQ3MjAtNmFiYWI2ODctZTQ0MC00MDcxLWFiOGItYjUyMzg4MmFlZGM5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDExMjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQxMTI4VDEwMDUxM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTYyMThiZDYyNDVlMDg2MDViYzY5MjY5ZDlhNWRhYTY5MGI0N2I5OTBkZmI3Y2FkYmMwYTI3YzUzMzBiMTc5YTQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.jtr6_7JgotxqYgfLLosCoa0Pyb2LP9PPxYUluGQQBRU)

![image](https://github.com/cgi-estonia-space/ALUs/assets/98521380/d6faa053-5015-48c3-8d19-670d11676a76)

Spots of difference accumulated from floating point calculations. See details - https://github.com/user-attachments/files/17943084/GPU-GSTP-MPR-0008.pdf

![image](https://github.com/cgi-estonia-space/ALUs/assets/98521380/3581e3f9-03db-4e6c-a83f-d88740880902)

## Whole scene (3 subswaths)

Contains almost full landmass hence, a perfect example to validate processing speed, some coastal area to test the masking. Reference and secondary scenes are in offset which would lessen the calculations (6 bursts out of the 9 maximum).

| 3sw_srtm3                                                                                               | min                 | max                  | mean                 | std dev              | valid percent | processing time  |
| ----------------------------------------------------------------------------------------------------------------- | ------------------- | -------------------- | -------------------- | -------------------- | ------------- | ---------------- |
| SNAP | 4.58E-06            | 0.99834734201431     | 0.25892419297226     | 0.17795706947082     | 67.59         | 143.63           |
| ALUs      | 7.72E-06            | 0.99834555387497     | 0.25899367138914     | 0.17797288287752     | 67.59         | 39.516           |
| Difference                                                                                                                | 3.1410768315255E-06 | 1.78813933993105E-06 | 6.94784168799867E-05 | 1.58134067000104E-05 | 0             | 3.63473023585383 |

Pixel by pixel comparisons

| DEM single subswath | bad pixels % | pixels different % | avg relative difference PPM |
|------------------------|--------------|--------------------|-----------------------------|
| SRTM3 | 0.000018 | 67.563642 | 1519.594611569152221 |

Again, same conclusions can be drawn as before, although since data amount is trice over the single subswath, the I/O speed does influence the difference between CPU and GPU based solution.

Below is a colored average relative difference.

![image](https://github.com/cgi-estonia-space/ALUs/assets/98521380/dc151b08-5cf9-42e7-8146-65b877cf7623)

## Practical GPU gains

Below is a screenshot from one of the NVIDIA provided profilers. This one show kernels run (on the left) along with the total GPU time in percentage consumed by that calculation. On the right side is the total (which is longer from usual because of the profiling overhead) time and also GPU specific stuff like "Compute Utilization" which is marked in red. From that we can conclude that the current implementation would be able to process 3 subswaths around ~68% faster, if the implementation could harness GPU all the time. In the main timeline view a lot of gaps can be seen. Hence a ~40 second processing time for a whole Sentinel-1 scene could be up to 13 seconds only. This was measured on a personal computer with NVIDIA GeForce GTX 1660 Ti GPU. On a cloud/grid level GPU where floating point calculations throughput is not capped, this would mean smaller "Compute Utilization" and hence even faster theoretical processing time. Also those devices have more memory, hence multiple scenes (or subswaths) could be processed in parallel

[For better resolution click picture source](https://github.com/cgi-estonia-space/ALUs/assets/98521380/7c21eb62-6d8d-4e1f-8742-880668282163)
![coherence_nvvp](https://github.com/cgi-estonia-space/ALUs/assets/98521380/7c21eb62-6d8d-4e1f-8742-880668282163)



