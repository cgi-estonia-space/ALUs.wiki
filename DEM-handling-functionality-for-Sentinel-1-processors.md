
## Copernicus DEM COG 30m

The second option for DEM that are supported beside SRTM3. For SRTM3 calculations are simpler because of the inherent property of tiles where width, height and pixel size do not change. But Copernicus DEM mission enables global coverage at better resolution (up to 30m, for some cases 10m). Issue with these tiles are that they differ in width depending on latitude range. This also influences calculations on SAR data (backgeocoding and terrain correction for ALUS) for any operation that requires DEM as an input. The baseline software SNAP has problems when the scenes cross the boundaries of the COPDEM tiles that have different width. Issues are described in this post - https://forum.step.esa.int/t/copernicus-dem-complications-when-coregistering-s1/38659 

![image](https://user-images.githubusercontent.com/98521380/223426050-ffba274c-8713-4239-9b74-91004f77e387.png)

Since ALUs S1 processor inherit a lot of the logic from SNAP the same problem persists. In the coherence estimation process the bug has been alleviated so that the chunk in backgeocoding process that crosses the DEM tiles with different width is not processed, since pixel index calculations would draw an error/out-of-bounds state and even if by some magic would acquire some value, would be wrong (see the post in SNAP forum). Below is an example of output by `alus-coh`. Scene boundaries in blue, it crosses N49-N51 tiles, where in the bottom can be seen data not processed.
![image](https://user-images.githubusercontent.com/98521380/222672775-e9ac8765-d135-429a-b307-08acaf9fb9d3.png)

In order to "fix" this, a tile resampling approach is proposed. This means that tiles that differ in width are resampled up to a resolution of the highest width of a tile in a tile set. In case of previous example - all N50 and N51 tiles would be resampled from 2400 to 3600 pixel width, based on N49 tiles' width of 3600. Height does not change. Below is an example of a scene processed such way(same processing and inputs as previous example).

![image](https://user-images.githubusercontent.com/98521380/222677375-2fdec447-3360-4707-b8e5-4ce51c4ae787.png)

This would enable calculations to run pixel indices calculations a uniform grid supported by equal pixel sizes with equal tile dimensions.


### Resampling analysis

Following tiles were resampled using alus-resa tool of the repo.

The original Copernicus_DSM_COG_10_S52_00_W073_00_DEM coastline (Isla Donoso highlighted, coordinates: -51.763658, -72.898335)

![image](https://user-images.githubusercontent.com/98521380/222351701-41205ebf-0af1-4eee-ada2-711d143097d1.png)

Below are examples of resampled tile to 3600x3600 (from original 2400x3600)

Lanczos method
![image](https://user-images.githubusercontent.com/98521380/222357320-577830f0-3dee-4041-a6c1-55b1017e4c81.png)
Linear method
![image](https://user-images.githubusercontent.com/98521380/222357439-5d157ce0-48f2-4e42-bbcc-e2315fafc3e3.png)
Nearest neighbour
![image](https://user-images.githubusercontent.com/98521380/222357523-eab3ecb3-8aeb-4d7a-8ed5-9443637af8e2.png)
Row neighbour


Based on this one can say that the simplest method suits best for preserving original coastlines

Also a supersampling approach was tested, where tile was resampled to (10800 x 10800)

Lanczos method
![image](https://user-images.githubusercontent.com/98521380/222358229-384705a0-06a6-4e22-b65c-4d54992b77dc.png)
Linear method
![image](https://user-images.githubusercontent.com/98521380/222358463-b8614d04-eb3e-4843-b083-09af34331bf6.png)
Nearest neighbour
![image](https://user-images.githubusercontent.com/98521380/222358558-664b64cb-652e-4162-a43b-341743772373.png)

Supersampling do not give much benefit, because overall coastlines would drift even more or preserve similar pattern

Finally an overall raster statistics table is presented below (gdalinfo -stats)

By default "nodata" property is not specified for a Copernicus DEM DGED COG tile, hence first all the tiles were converted using `gdal_calc.py -A ... --outfile=... --calc="A" --NoDataValue=0`

| Tile | Min | Max | Mean | Std dev | Valid pixel percentage (pixels without nodata value) |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Original S52 W073  | -1.4979214668274 | 1785.27734375 | 316.70193763971 | 275.34416787464 | 89.68 |
| lanczos_3600x3600 | -5.7198605537415 | 1785.6450195312 | 315.63932136336 | 275.49890518535 | 89.98 |
| linear_3600x3600 | -1.2428990602493 | 1785.27734375 | 316.48147863554 | 275.37380056052 | 89.74 |
| nearest-neighbour_3600x3600 | -1.4979214668274 | 1785.27734375 | 316.70213642184 | 275.35939950064 | 89.68 |
| row-neighbour_3600x3600 | -1.4979157447815 | 1785.27734375 | 316.6296521441 | 275.34836244143 | 89.7 |
| lanczos_4800x3600 | -5.0853109359741 | 1785.6450195312 | 315.64056707553 | 275.49119011947 | 89.98 |
| linear_4800x3600 | -0.73287761211395 | 1785.27734375 | 316.48269319633 | 275.36517740103 | 89.74 |
| nearest-neighbour_4800x3600 | -1.4979214668274 | 1785.27734375 | 316.70193763972 | 275.34416787466 | 89.68 |
| row-neighbour_4800x3600 | -1.4979214668274 | 1785.27734375 | 316.70193763972 | 275.34416787466 | 89.68 |
| lanczos_7200x3600 | -5.7198605537415 | 1785.6450195312 | 315.63743143212 | 275.48412913187 | 89.98 |
| linear_7200x3600 | -1.2428990602493 | 1785.27734375 | 316.47947456714 | 275.35905618737 | 89.74 |
| nearest-neighbour_7200x3600 | -1.4979214668274 | 1785.27734375 | 316.70193763966 | 275.34416787467 | 89.68 |
| row-neighbour_7200x3600 | -1.4979329109192 | 1785.27734375 | 316.70105029471 | 275.34101248788 | 89.68 |


Below is a table with absolute difference compared to original tile (cells with orange is the minimum difference out of variants)
![image](https://user-images.githubusercontent.com/98521380/223486799-744243e6-23d0-4388-92ab-055f2530bfa5.png)


Processed files and script:

* Lanczos [3600x3600](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_lanczos_3600x3600.tif) [10800x18000](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_lanczos_10800x10800.tif)
* Linear [3600x3600](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_linear_3600x3600.tif) [10800x10800](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_linear_10800x10800.tif)
* Nearest neighbour [3600x3600](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_nearest-neighbour_3600x3600.tif) [10800x10800](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_nearest-neighbour_10800x10800.tif)
* [processing script](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/resample_all_methods.sh)

#### Comparison based on calibration routine

A full scene covering the previous tile and neighboring tiles is processed.

Full command:
```
alus-cal -i S1A_IW_SLC__1SDV_20220306T235614_20220306T235642_042207_0507B2_2270.zip -o /tmp --ll info -p VV -t sigma -aoi "POLYGON((-72.827919 -51.973301,-69.389046 -51.141209,-70.393578 -49.548401,-73.725533 -50.353531000000004,-72.827919 -51.973301))" -dem "Copernicus_DSM_COG_10_S50_00_W071_00_DEM.tif Copernicus_DSM_COG_10_S50_00_W072_00_DEM.tif" -dem "Copernicus_DSM_COG_10_S51_00_W070_00_DEM.tif Copernicus_DSM_COG_10_S51_00_W071_00_DEM.tif" -dem "Copernicus_DSM_COG_10_S51_00_W072_00_DEM.tif Copernicus_DSM_COG_10_S51_00_W073_00_DEM.tif" -dem "Copernicus_DSM_COG_10_S51_00_W074_00_DEM.tif Copernicus_DSM_COG_10_S52_00_W070_00_DEM.tif" -dem "Copernicus_DSM_COG_10_S52_00_W071_00_DEM.tif Copernicus_DSM_COG_10_S52_00_W072_00_DEM.tif" -dem "Copernicus_DSM_COG_10_S52_00_W073_00_DEM.tif Copernicus_DSM_COG_10_S52_00_W074_00_DEM.tif"
```

Baseline scene is processed without resampling.

![image](https://user-images.githubusercontent.com/98521380/222706092-37e2a2c8-7159-46b3-982a-c7d736922263.png)

A visible pattern can be seen on the tile overlap (from S50 to S51)
![image](https://user-images.githubusercontent.com/98521380/222706696-3ba80fd8-022f-4672-a2da-5d16d13dd382.png)

Otherwise scene produces correct results.

Same scene was processed, but with resampling introduced to tiles (ones with S51-S52 were resampled to width 3600 based on S50 tiles' width).
Visually they produce similar results. Below the differences with the one above are illustrated. Lanczos results are not presented, because they introduce too much error on nodata areas while being similar to linear interpolation in terms of average values.

**Linear**
![image](https://user-images.githubusercontent.com/98521380/222707567-ea0533a9-e8c7-40e6-aff1-6ba86e3be843.png)

A nodata area, same as above on the tile resample showcase
![image](https://user-images.githubusercontent.com/98521380/222708123-9fa8d556-06ad-49bb-a45c-110bca0bcdf6.png)

**Nearest neighbour**
![image](https://user-images.githubusercontent.com/98521380/222707835-caee9ea4-0853-40dd-82bc-240ed9bf5205.png)

A nodata area
![image](https://user-images.githubusercontent.com/98521380/222708214-21dd1fdf-6988-4185-9ced-247a59094950.png)

Based on comparison of difference images the coastline is better represented for 'nearest neighbor' method(as was already concluded in the statistics), visually difference pictures differ, but other advantage is hard to tell. What be generally derived, that on areas where elevation changes less, the difference between resampled and non-resampled tiles processing is less (green-blue indicating less difference), while on higher elevation changes the difference grows larger (orange).

What can be concluded is that on pure raster data a visible resampling introduced error pattern is visible.

**Nearest neighbor**
![image](https://user-images.githubusercontent.com/98521380/222708941-cb18e934-ba03-47b9-b296-1b17694df420.png)

**Linear**
![image](https://user-images.githubusercontent.com/98521380/222709120-e4a4bae8-ee83-438c-8d42-f144ae613b1f.png)

Hence based on this Linear resample method is clearly more suitable. Although coastal areas do have slightly more errors.
