Primary author: Hannah Herde (hherde@brandeis.edu)

![Ensuring sharp images](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.020.jpeg?raw=true)

### Approach
1. Scan height interval around nominal camera focus
2. Extract sharpness metric as a function of camera height
3. Optimize this sharpness metric to find the camera height corresponding to best focus
The sharpness metric was updated between version 1 and version 2, to favour a more robust metric with quicker processing time.

### Motivation to update the sharpness metric
![Why change the metric](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.027.jpeg?raw=true)
The v1 sharpness metric assessed only one edge in the entire image, ignoring all other information in the image. Further, the v1 metric was _hindered_ in sharper images, which had more definition/structure inside the contact. The v2 metric leverages all image information and boasts a substantially shorter processing time.

### Defining the sharpness metric (v2)
![A new metric](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.028.jpeg?raw=true)
If the image is composed of many edges and it is sharp, then the histogram of the overall distribution of pixel intensities should show distinct peaks for the dark and light components. On the other hand, if the image is out of focus, then there will be little separation of the components. The whole image will look gray, and the histogram will be a lump. 

![Contrast measurement example](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.029.jpeg?raw=true)
The blurry image (left) looks gray, while its histogram shows no distinguishing features. All the pixels are clustered around the same pixel values, so the standard deviation is small. The crisp image (right) shows distinct alternation between dark and light strips, and the spread in its histogram reflects that separation. The standard deviation of the intensity in this image is larger than that of the blurry image. Further tuning the camera gain could improve the quality of this image even more.

![Contrast measurement](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.030.jpeg?raw=true)
Plotting the standard deviation of each image's intensity against its capture height produces a Gaussian. We can extract the location of the mean to establish the calibrated camera working height above the sample. This method is substantially faster and more accurate. 