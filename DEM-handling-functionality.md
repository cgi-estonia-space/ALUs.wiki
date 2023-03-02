
### DEM resampling analysis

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

Based on this one can say that the simplest method suits best for preserving original coastlines

Also a supersampling approach was tested, where tile was resampled to (10800 x 10800)

Lanczos method
![image](https://user-images.githubusercontent.com/98521380/222358229-384705a0-06a6-4e22-b65c-4d54992b77dc.png)
Linear method
![image](https://user-images.githubusercontent.com/98521380/222358463-b8614d04-eb3e-4843-b083-09af34331bf6.png)
Nearest neighbour
![image](https://user-images.githubusercontent.com/98521380/222358558-664b64cb-652e-4162-a43b-341743772373.png)

Supersampling do not give much benefit, because overall coastlines would drift even more or preserve similar pattern

Processed files and script with the command available at:
Lanczos [3600x3600](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_lanczos_3600x3600.tif) [10800x18000](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_lanczos_10800x10800.tif)
Linear [3600x3600](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_linear_3600x3600.tif) [10800x10800](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_linear_10800x10800.tif)
Nearest neihgbour [3600x3600](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_nearest-neighbour_3600x3600.tif) [10800x10800](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/Copernicus_DSM_COG_10_S52_00_W073_00_DEM_nearest-neighbour_10800x10800.tif)
[processing script](https://alus-goods-set.s3.eu-central-1.amazonaws.com/alus_repo_docs/wiki/dem_resample/resample_all_methods.sh)




