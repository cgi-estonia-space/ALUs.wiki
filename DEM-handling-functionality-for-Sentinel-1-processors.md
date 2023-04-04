
## Copernicus DEM COG 30m

The second option for DEM that are supported beside SRTM3. For SRTM3 calculations are simpler because of the inherent property of tiles where width, height and pixel size do not change. But Copernicus DEM mission enables global coverage at better resolution (up to 30m, for some cases 10m). Issue with these tiles are that they differ in width depending on latitude range. This also influences calculations on SAR data (backgeocoding and terrain correction for ALUS) for any operation that requires DEM as an input. ~~The baseline software SNAP has problems when the scenes cross the boundaries of the COPDEM tiles that have different width. Issues are described in this post~~ - https://forum.step.esa.int/t/copernicus-dem-complications-when-coregistering-s1/38659 (has been fixed now - https://senbox.atlassian.net/browse/SNAP-3471)

![image](https://user-images.githubusercontent.com/98521380/223426050-ffba274c-8713-4239-9b74-91004f77e387.png)

Since ALUs S1 processor inherit a lot of the logic from SNAP the same problem persists. In the coherence estimation process the bug has been alleviated so that the chunk in backgeocoding process that crosses the DEM tiles with different width is not processed, since pixel index calculations would draw an error/out-of-bounds state and even if by some magic would acquire some value, would be wrong (see the post in SNAP forum). Below is an example of output by `alus-coh`. Scene boundaries in blue, it crosses N49-N51 tiles, where in the bottom can be seen data not processed.
![image](https://user-images.githubusercontent.com/98521380/222672775-e9ac8765-d135-429a-b307-08acaf9fb9d3.png)

In order to "fix" this, a tile resampling approach is implemented. This means that tiles that differ in width are resampled up to a resolution of the highest width of a tile in a tile set. In case of previous example - all N50 and N51 tiles would be resampled from 2400 to 3600 pixel width, based on N49 tiles' width of 3600. Height does not change. Below is an example of a scene processed such way(same processing and inputs as previous example).

![image](https://user-images.githubusercontent.com/98521380/222677375-2fdec447-3360-4707-b8e5-4ce51c4ae787.png)

This would enable calculations to run pixel indices calculations a uniform grid supported by equal pixel sizes with equal tile dimensions.


### Resampling analysis

Following tiles were resampled using alus-resa tool of the repo.

An overall raster statistics table is presented below (gdalinfo -stats)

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
![image](https://user-images.githubusercontent.com/98521380/223487706-0e886aa6-89a4-4a13-98b6-b670bd3f2dac.png)

Based on statistics one can say that the simplest method suits best for preserving original coastlines. Also when resampling width is a double, quadruple (2 powers) larger than original then added pixels will almost mirror the original pixel values with nearest-neighbour and row-neighbour resampling logic. 'Row-neighbour' is a custom one developed in ALUs where each resampled pixel mirrors the input row by row, no
column wise interpolation is done.

One of the most important aspects would be coastline mirroring (the nodata values distribution). Below are examples of coastlines produced by Linear, Nearest-Neighbour and Row-Neighbour resamplings.

The original Copernicus_DSM_COG_10_S52_00_W073_00_DEM coastline (Isla Donoso highlighted, coordinates: -51.763658, -72.898335)

![image](https://user-images.githubusercontent.com/98521380/222351701-41205ebf-0af1-4eee-ada2-711d143097d1.png)

Resampled tile to 3600x3600 (from original 2400x3600)

Linear method
![image](https://user-images.githubusercontent.com/98521380/223491251-860ec10c-fd50-490e-85e2-6d7b7091af5a.png)

Nearest neighbour
![image](https://user-images.githubusercontent.com/98521380/223491450-3d4fe398-6ebc-4f86-9a1d-e1d2f49e69ee.png)

Row neighbour
![image](https://user-images.githubusercontent.com/98521380/223491535-7f74b969-faba-400f-9da7-55d97af9b3a9.png)


Resampled tile to 4800x3600 (from original 2400x3600)

Linear method
![image](https://user-images.githubusercontent.com/98521380/223492357-00fe5537-9372-4f0e-ae22-a7ec4b38b924.png)

Nearest neighbour
![image](https://user-images.githubusercontent.com/98521380/223492276-76bf9d14-bc17-485b-937d-133e459c6c21.png)

Row neighbour
![image](https://user-images.githubusercontent.com/98521380/223492122-034a8e47-935e-4e56-ab87-19f87b6bc6ae.png)



Processed files and script are listed at - https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample

#### Comparison based on calibration routine

A full scene covering the previous tile and neighboring tiles is processed.

Full command:
```
alus-cal -i S1A_IW_SLC__1SDV_20220306T235614_20220306T235642_042207_0507B2_2270.zip -o /tmp --ll info -p VV -t sigma --aoi "POLYGON((-72.827919 -51.973301,-69.389046 -51.141209,-70.393578 -49.548401,-73.725533 -50.353531000000004,-72.827919 -51.973301))" --dem "Copernicus_DSM_COG_10_S50_00_W071_00_DEM.tif Copernicus_DSM_COG_10_S50_00_W072_00_DEM.tif" --dem "Copernicus_DSM_COG_10_S51_00_W070_00_DEM.tif Copernicus_DSM_COG_10_S51_00_W071_00_DEM.tif" --dem "Copernicus_DSM_COG_10_S51_00_W072_00_DEM.tif Copernicus_DSM_COG_10_S51_00_W073_00_DEM.tif" --dem "Copernicus_DSM_COG_10_S51_00_W074_00_DEM.tif Copernicus_DSM_COG_10_S52_00_W070_00_DEM.tif" --dem "Copernicus_DSM_COG_10_S52_00_W071_00_DEM.tif Copernicus_DSM_COG_10_S52_00_W072_00_DEM.tif" --dem "Copernicus_DSM_COG_10_S52_00_W073_00_DEM.tif Copernicus_DSM_COG_10_S52_00_W074_00_DEM.tif"
```

Baseline scene is processed without resampling.

![image](https://user-images.githubusercontent.com/98521380/222706092-37e2a2c8-7159-46b3-982a-c7d736922263.png)

A visible pattern can be seen on the tile overlap (from S50 to S51)
![image](https://user-images.githubusercontent.com/98521380/222706696-3ba80fd8-022f-4672-a2da-5d16d13dd382.png)

Otherwise scene produces correct results.

Same scene was processed, but with resampling introduced to tiles (ones with S51-S52 were resampled to width 3600 based on S50 tiles' width).
Visually they produce similar results. Below the differences with the one above are illustrated. Lanczos results are not presented, because they introduce too much error on nodata areas while being similar to linear interpolation in terms of average values.

Legend

![image](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/rastcomp_rel_err_legend.png)

**Linear**
![image](https://user-images.githubusercontent.com/98521380/222707567-ea0533a9-e8c7-40e6-aff1-6ba86e3be843.png)

A nodata area, same as above on the tile resample showcase
![image](https://user-images.githubusercontent.com/98521380/222708123-9fa8d556-06ad-49bb-a45c-110bca0bcdf6.png)

**Nearest neighbour**
![image](https://user-images.githubusercontent.com/98521380/222707835-caee9ea4-0853-40dd-82bc-240ed9bf5205.png)

A nodata area
![image](https://user-images.githubusercontent.com/98521380/222708214-21dd1fdf-6988-4185-9ced-247a59094950.png)

**Row neighbour**
![image](https://user-images.githubusercontent.com/98521380/223639368-482d6206-dc1a-4870-b309-7db78fe9fc39.png)

A nodata area
![image](https://user-images.githubusercontent.com/98521380/223640177-ba04d5ea-6077-429c-b876-67be693ee48c.png)



Based on comparison of difference images the coastline is better represented for 'nearest neighbor' and 'row neighbour' method(as was already concluded in the statistics). What be generally derived, that on areas where elevation changes less, the difference between resampled and non-resampled tiles processing is less (green-blue indicating less difference), while on higher elevation changes the difference grows larger (orange).

What can be concluded is that on pure raster data a visible resampling introduced error pattern is visible for nearest neighbour.

**Nearest neighbor**
![image](https://user-images.githubusercontent.com/98521380/222708941-cb18e934-ba03-47b9-b296-1b17694df420.png)

**Linear**
![image](https://user-images.githubusercontent.com/98521380/222709120-e4a4bae8-ee83-438c-8d42-f144ae613b1f.png)

**Row neighbour**
![image](https://user-images.githubusercontent.com/98521380/223502954-fd3efd0a-5c12-4d1f-a27c-1c461892864f.png)

**Original without resampling (tile 2400x3600)**
![image](https://user-images.githubusercontent.com/98521380/223503340-96f5bf83-a27b-4fa9-8de6-a2364df613aa.png)

Below is a table that shows nodata area mismatch first ('Bad pixels') and then the overall pixel difference
![image](https://user-images.githubusercontent.com/98521380/223640498-663fea05-45b3-4fac-bd06-316d2db2560e.png)

The 'row neighbor' resample technique is having least difference with the non resampled tiles' processing, indicated in orange.

#### Comparison based on coherence estimation routine

Finally a coherence scene is compared based on the scene in the beginning of this topic. Only linear and row neighbour resampling strategies are compared. Current scene is less 'mountainous'.

Processing command:
```
alus-coh -r S1B_IW_SLC__1SDV_20210615T054959_20210615T055026_027363_0344A0_83FE.SAFE -s S1B_IW_SLC__1SDV_20210721T055001_20210721T055028_027888_0353E2_E1B5.SAFE --orbit_dir flood_in_belgium_germany/aux/ -p VH --dem "Copernicus_DSM_COG_10_N49_00_E004_00_DEM.tif Copernicus_DSM_COG_10_N49_00_E005_00_DEM.tif Copernicus_DSM_COG_10_N49_00_E006_00_DEM.tif Copernicus_DSM_COG_10_N49_00_E007_00_DEM.tif Copernicus_DSM_COG_10_N50_00_E003_00_DEM.tif Copernicus_DSM_COG_10_N50_00_E004_00_DEM.tif Copernicus_DSM_COG_10_N50_00_E005_00_DEM.tif Copernicus_DSM_COG_10_N50_00_E006_00_DEM.tif Copernicus_DSM_COG_10_N50_00_E007_00_DEM.tif Copernicus_DSM_COG_10_N51_00_E003_00_DEM.tif Copernicus_DSM_COG_10_N51_00_E004_00_DEM.tif Copernicus_DSM_COG_10_N51_00_E005_00_DEM.tif Copernicus_DSM_COG_10_N51_00_E006_00_DEM.tif Copernicus_DSM_COG_10_N51_00_E007_00_DEM.tif" -o flood_in_belgium_germany/alus/S1B_IW_SLC__1SDV_20210615T054959_20210615T055026_027363_0344A0_83FE_Orb_Stack_IW123_coh_deb_mrg_tc.tif --ll info
```
**Original non resampled processed**

![image](https://user-images.githubusercontent.com/98521380/222672775-e9ac8765-d135-429a-b307-08acaf9fb9d3.png)

**Linear resampled DEM tiles**

![image](https://user-images.githubusercontent.com/98521380/223661967-08a77d53-0b8d-42dd-a079-46e71b11009f.png)

**Row Neighbour resampled DEM tiles**

![image](https://user-images.githubusercontent.com/98521380/223662553-92a7ee8a-9f80-48db-a635-4246a8cbb582.png)

Notice red areas - they cannot be processed by backgeocoding when DEM tiles' width do not align, but can be processed when DEM tiles are resampled. Also notice small area on the right bottom which seems cut out but is actually matching exactly with the original non resampled results due to being able to process it since it has distance from the tiles' overlap region.

Linear resampled DEM tiles nodata area

![image](https://user-images.githubusercontent.com/98521380/223662957-1c5b1d3e-e1fd-4f8d-beb3-948e9bd45b75.png)

Row neighbour resampled DEM tiles nodata area

![image](https://user-images.githubusercontent.com/98521380/223662894-6c29e50b-08fc-4a14-b7d9-436d626c0a75.png)

Finally stats of the differences

| Method | Bad pixels | Bad pixels % | Avg relative difference % | Avg relative difference median ppm |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Linear | 38635302 | 7.600501 | 2.509619 | 6498.420611 |
| Row neighbour | 38604483 | 7.594438 | 1.698171 | 3386.448370 |

'Bad pixels' is high due to the red areas not processed by non resampled approach, but slight advantage is clear for row neighbour method, because some coastal areas being better represented compared to initial non resampled approach. Pixel difference statistics is much better than calibration scene one, first due to the terrain properties, second for coherence values it represents less problem due to the fact that pixels are aligned from 0-1 values according to coherent property therefore difference due to the DEM tiles being resampled becomes marginalized. Again, custom 'Row neighbour' technique enables more similar results to the original than other resampling methods.

