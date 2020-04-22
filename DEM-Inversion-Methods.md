The table below is a (probably not comprehensive) list of the different methods for computing the differential emission measure.

| Name | Reference | Notes | Source code |
|:----|:---------|:-----|:---|
| MCMC | [Vinay & Kashyap (1998)](http://adsabs.harvard.edu/abs/1998ApJ...503..450K) | Easily leverage many Python MCMC implementations | [PINTofALE](http://hea-www.harvard.edu/PINTofALE/) |
| demreg | [Hannah & Kontar (2012)](http://adsabs.harvard.edu/abs/2012A%26A...539A.146H) | | https://github.com/ianan/demreg |
| sparse AIA | [Cheung et al. (2015)](http://adsabs.harvard.edu/abs/2015ApJ...807..143C) | | http://www.lmsal.com/~cheung/AIA/tutorial_dem/ |
| sparse Bayesian | [Warren et al. (2017)](http://iopscience.iop.org/article/10.3847/1538-4357/aa5c34/meta) | | |
| `xrt_dem_iterative2.pro` | [Weber et al. (2004)](http://adsabs.harvard.edu/abs/2004IAUS..223..321W), [Golub et al. (2004)](http://adsabs.harvard.edu/abs/2004ASPC..325..217G) | | SSW; [https://hesperia.gsfc.nasa.gov/ssw/hinode/xrt/idl/util/xrt_dem_iterative2.pro](https://hesperia.gsfc.nasa.gov/ssw/hinode/xrt/idl/util/xrt_dem_iterative2.pro) |
| Fast DEM Inversion | [Plowman et al. (2012)](https://arxiv.org/abs/1204.6306) | | http://solar.physics.montana.edu/plowman/firdems.tgz|
| Pottasch method | [Pottasch (1963)](https://ui.adsabs.harvard.edu/#abs/1963ApJ...137..945P/abstract) | | |
| EM loci method | see [Veck et al. (1984)](https://academic-oup-com.ezproxy.rice.edu/mnras/article/210/2/443/951224) | Find loci of curves defined by ratio of intensity to contribution function; these are upper limits for DEM | |
| A. Leonard Python method | [Leonard and Morgan (2014)](https://arxiv.org/pdf/1412.6483.pdf) | In Python | https://github.com/SolarDrew/CoronaTemps |
| DeepEM | [Wright et al. (2019)](http://helioml.org/04/Differential_Emission_Measurements.html) | NN trained on sparse basis pursuit with PyTorch | https://github.com/PaulJWright/DeepEM |


Also see [Aschwanden et al. (2015)](https://link.springer.com/article/10.1007/s11207-015-0790-0) for a comparison of many of these methods as well as section 7 of [Del Zanna and Mason (2018)](https://doi.org/10.1007/s41116-018-0015-3) for a brief overview of some methods.
