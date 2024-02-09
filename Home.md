# Welcome to the MESH-Dev wiki!

> [!TIP]
> This Wiki contains developer information for MESH. For user documentation, visit the MESH user wiki on GCcollab! https://wiki.gccollab.ca/MESH


> [!WARNING]
> Information on this and the GCcollab wiki are still being populated, as our resources are migrated from formerly being hosted by the [University of Saskatchewan](https://wiki.usask.ca/display/MESH). A temporary snapshot from November 2023 is still available here: https://hpfx.collab.science.gc.ca/~dap000/MESH/

Common tasks:
* [Compiling the code](wiki/Compiling-the-MESH-code#compiling-the-code)
  * [Windows using MSYS/Mings-w64](wiki/Compiling-the-MESH-code#compiling-for-windows-using-mingw-w64-in-msys-with-gnugcc-and-gnugfortran)

## About MESH

MESH (Modélisation Environnementale communautaire - Surface Hydrology) is the hydrology land-surface scheme (HLSS) of Environment and Climate Change Canada's (ECCC's) community environmental modelling system ([Pietroniro et al., 2007](https://doi.org/10.5194/hess-11-1279-2007); [Wheater et al., 2022](https://doi.org/10.1002/hyp.14557)), and is complimentary to ECCC's GEM-Hydro modelling platform. MESH is purposefully a bilingual acronym, demonstrating its Canadian origin. 

MESH allows different surface component models to co-exist within the same modelling framework so that they can easily be compared for the same experiment using exactly the same forcings, interpolation procedures, grid, time period, time-stepping and output specifications. An important feature of MESH is its ability to read atmospheric forcings from files instead of obtaining them from an atmospheric model, and its support of many type of files structures and formats. This makes it possible to test changes to the land surface schemes of numerical weather prediction models in an offline mode, and to drive the HLSS with forcing data from other sources such as direct observations or reanalysis products. MESH has been used for advancing hydrological representation, notably of cold regions processes, for multi-decadal climate analyses, for flow forecasting, both in research and operationally, and as a testing platform to distribute some of ECCC's numerical models to its partners.

Early stages and recent evolution of Environment Canada's atmospheric-hydrologic-land-surface modelling system are described in [Pietroniro et al., 2007](https://doi.org/10.5194/hess-11-1279-2007) and [Wheater et al., 2022](https://doi.org/10.1002/hyp.14557). A conceptual framework for model development was initiated using different degrees of model coupling that range from a linked loosely-coupled model requiring separate calibration of the land-surface and hydrological components to a completely integrated model linking together an atmospheric model, land-surface scheme and hydrological model including two-way coupling between the land-surface and atmosphere ([Pietroniro, 2001](https://books.google.ca/books?id=H0d9RSxTDQUC&pg=PA27); [Voisin et al., 2002](https://static1.squarespace.com/static/58b98f7bd1758e4cc271d365/t/5cbf680ffa0d603163537f4a/1556047887834/13+N.+Voisin%2C+H.G.+Leighton%2C+E.D.+Soulis%2C+J.+Feng.pdf); [Fassnacht and Soulis, 2002](https://doi.org/10.3137/ao.400402); [Snelgrove et al., 2005](https://www.researchgate.net/profile/Eric-Soulis/publication/253165529_The_application_of_hydrological_models_in_MAGS_lessons_learned_for_PUB/links/559ecea308aeffab5687cd31/The-application-of-hydrological-models-in-MAGS-lessons-learned-for-PUB.pdf); [Seglenieks & Soulis, 2008](https://link.springer.com/chapter/10.1007/978-3-540-75136-6_24); [Yirdaw et al., 2009](https://doi.org/10.1002/hyp.7450)).

MESH has evolved from the WATCLASS model, which added lateral hillslope hydrology to the physically-based Canadian LAnd Surface Scheme (CLASS, now [CLASSIC](https://cccma.gitlab.io/classic_pages/)) and linked it to the 2-D hydrologic routing scheme of [WATFLOOD](http://www.watflood.ca/) as an early example of linking numerical atmospheric weather prediction systems and hydrological models within a single integrated system, to becoming a robust framework that supports many hydrological modelling applications.