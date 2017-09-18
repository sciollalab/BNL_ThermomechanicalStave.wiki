## Camera calibration 
Camera calibration consists of three stages: 
1. Checking optical axis alignment
2. Optimizing image capture height to ensure sharp images
3. Determining the pixel-to-micron conversion to interpret camera coordinates in the real world. 

The current camera calibration is Version 2, consistent with the V2+ of the code. Version 1 documentation is provided as legacy.

The camera's vignette allows us to assess the optical axis' alignment quality, since we use a coaxial light as our primary illumination. The coaxial light travels the same optical path as it passes out of the optics and reflects off of a piece of test silicon, lying flat on the granite table surface. An aligned axis, perpendicular to the test silicon surface, shows a symmetric, centred vignette. The optical alignment is relatively stable, and should be checked on the order of once a week or once every few weeks. There was no guiding software for this check in V1 of the code.

### Version 2
1. [Optical alignment check](https://github.com/sciollalab/BNL_ThermomechanicalStave/wiki/Detect-Brightness-Maximum) facilitated by determining the brightest part of the image and then assessing its eccentricity. The user can either run this VI independently, or run it through the visual inspection tool in Utils/Standalone, [ContinousStageAndCameraV2](https://github.com/sciollalab/BNL_ThermomechanicalStave/blob/master/Utils/Standalone/ContinousCameraStageV2.vi).
2. 

### Version 1


---
## Stave basis calibration 
Calibrating the stave-stage basis transformation requires that we determine the stave's origin in XYZ stage coordinates and the angle of the stave with respect to the stage's x axis. The approach consists of locating several characteristics of the stave along a line (either locking points or bus tape fiducial circles), and running a fit to those positions to determine the origin and angle. 