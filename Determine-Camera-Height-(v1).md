Primary author: Hannah Herde (hherde@brandeis.edu)

![Ensuring sharp images](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.020.jpeg?raw=true)

### Approach
1. Scan height interval around nominal camera focus
2. Extract sharpness metric as a function of camera height
3. Optimize this sharpness metric to find the camera height corresponding to best focus

_The sharpness metric was updated between version 1 and version 2, to favour a more robust metric with quicker processing time._

### Defining the sharpness metric (v1)
Bus tape feature bright circular contacts at regular intervals along their length. The circles have a black edge and gold or copper contact centres. The strong contrast between their interiors and exteriors provides an opportunity to assess the overall sharpness of the image. If the image is sharp, then the transition between light and dark occurs quickly, and the edge is short. 

![Fitting a circle to the bus tape fiducial](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.022.jpeg?raw=true)
First, we identify the centre of the bus tape fiducial. The centre matters because it serves as the point of reference around which we calculate the intensity. The average intensity at a given radius from the centre is normalized by the number of pixels at that radius (ie, we will plot the intensity per pixel as a function of radius). A pattern match preceding the circular fit reduces the search area for the fit, and establishes an adaptive region of interest for the subsequent analysis. Overall, this makes the code more flexible and quicker. Finally, the circular fit result establishes the area of the image to be analyzed from this point onward. 

![Extract the intensity as a function of the radius from the centre of the fitted circle.](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.023.jpeg?raw=true)
Normalized intensity as a function of radius looks like a traditional error function, or s-curve. The steepness of the transition corresponds to the edge length. Unfortunately, the histogramming process necessary to build the s-curve is quite time-consuming.

![Measure edge length](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.024.jpeg)
By taking the derivative of the intensity versus radius, we reveal the underlying Gaussian associated with the edge. The width of the Gaussian is the width of the edge. 

![Edge length comparison example](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.025.jpeg)
This example shows how the Gaussian for the edge in the blurry image (left) is wider than the Gaussian corresponding to the clear image (right). The effect is subtle, contributing to the limited resolution of this measurement. A true contrast measurement can achieve a resolution on the height as good as 50 microns, while this method is reliable to 100-150 microns at best. Lighting conditions also affect the measurement, particularly if they emphasize structure within the contact. The structure in the contact would be a good indicator of the image quality, but in this particular method, the structure perturbs the Gaussian and disrupts the fitting procedure. 

![Example of the set of edge lengths vs camera height](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.026.jpeg?raw=true)
Having extracted each edge width from each image, we can plot edge width as a function of camera height. The shape reflects a quadratic. We fit the quadratic and extract its minimum to optimize our camera height, since the smallest width corresponds to the fastest transition between light and dark as we move off of the bus tape fiducial contact.