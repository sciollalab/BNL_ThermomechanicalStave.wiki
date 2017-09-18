Primary author: Hannah Herde (hherde@brandeis.edu)

![Ensuring sharp images](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.020.jpeg?raw=true)

### Approach
1. Scan height interval around nominal camera focus
2. Extract sharpness metric as a function of camera height
3. Optimize this sharpness metric to find the camera height corresponding to best focus

_The sharpness metric was updated between version 1 and version 2, to favour a more robust metric with quicker processing time._

### Defining the sharpness metric (v1)
Bus tape feature bright circular contacts at regular intervals along their length. The circles have a black edge and gold or copper contact centres. The strong contrast between their interiors and exteriors provides an opportunity to assess the overall sharpness of the image.
![Fitting a circle to the bus tape fiducial](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.022.jpeg?raw=true)
![Extract the intensity as a function of the radius from the centre of the fitted circle.](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.023.jpeg?raw=true)
![Measure edge length](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.024.jpeg)
![Edge length comparison example](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.025.jpeg)
[https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Documentation/figures/0_Calibration/Camera/Height/BuildTMStave_Camera-Height.026.jpeg?raw=true](Example of the set of edge lengths vs camera height)