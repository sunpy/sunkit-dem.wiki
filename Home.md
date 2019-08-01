## DEM inversion methods
The table below is a (probably not comprehensive) list of the different methods for computing the differential emission measure.

| Name | Reference | Notes | Source code |
|:----|:---------|:-----|:---|
| MCMC | [Vinay & Kashyap (1998)](http://adsabs.harvard.edu/abs/1998ApJ...503..450K) | Easily leverage many Python MCMC implementations | [PINTofALE](http://hea-www.harvard.edu/PINTofALE/) |
| demreg | [Hannah & Kontar (2012)](http://adsabs.harvard.edu/abs/2012A%26A...539A.146H) | | https://github.com/ianan/demreg |
| sparse AIA | [Cheung et al. (2015)](http://adsabs.harvard.edu/abs/2015ApJ...807..143C) | | http://www.lmsal.com/~cheung/AIA/tutorial_dem/ |
| sparse Bayesian | [Warren et al. (2017)](http://iopscience.iop.org/article/10.3847/1538-4357/aa5c34/meta) | | |
| `xrt_dem_iterative2.pro` | | XRT DEM model. Does not seem to have a reference in literature? | SSW |
| Fast DEM Inversion | [Plowman et al. (2012)](https://arxiv.org/abs/1204.6306) | | http://solar.physics.montana.edu/plowman/firdems.tgz|
| Pottasch method | [Pottasch (1963)](https://ui.adsabs.harvard.edu/#abs/1963ApJ...137..945P/abstract) | | |
| EM loci method | see [Veck et al. (1984)](https://academic-oup-com.ezproxy.rice.edu/mnras/article/210/2/443/951224) | Find loci of curves defined by ratio of intensity to contribution function; these are upper limits for DEM | |
| A. Leonard Python method | [Leonard and Morgan (2014)](https://arxiv.org/pdf/1412.6483.pdf) | In Python | https://github.com/SolarDrew/CoronaTemps |


Also see [Aschwanden et al. (2015)](https://link.springer.com/article/10.1007/s11207-015-0790-0) for a comparison of many of these methods as well as section 7 of [Del Zanna and Mason (2018)](https://doi.org/10.1007/s41116-018-0015-3) for a brief overview of some methods.


## Implementation
The idea would be that the package provides the infrastructure and the different methods are implemented as plugins. This could be, e.g. as subclasses of a base method class. Some would be provided by the package, but any arbitrary method could be used by a user.

Initially, we would need to develop the infrastructure to allow for this plugin architecture. Ideally, both the input **and** output would be an `NDCube` object.

A rough outline of the steps one would go through to calculate the DEM is as follows:

1. Input a multiwavelength observation. This could be a single pixel, an average over many pixels, or a a grid of pixels (0, 1, or 2 dimensions). The 3rd (or 2nd or 1st) dimension would be wavelength. This could also be a channel in the case of a broadband imager, though I don't think that distinction need be made.
2. Input the response functions or contributions for each channel or wavelength. Again this distinction is not that important. The only requirement is that the number of response (contribution) functions is equal to the number of wavelengths (channels). 
3. Run the inversion method. This is the plugin part. To select the method, this could either be a string when creating the model instance (for a builtin method) or by providing a class or a function. How does astropy handle plugins? This could be a good guide...
4. Return an `NDCube` object, this time with the 3rd axis as temperature.
