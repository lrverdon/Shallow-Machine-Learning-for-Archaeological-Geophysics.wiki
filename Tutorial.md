# Tutorial
As described in the paper and the supplementary data, several open source software tools exist for shallow machine learning based semantic segmentation. In this tutorial, the use of one such software package (ilastik) is illustrated for pixel classification and the creation of objects (section 1 below). For the object classification step (also available in ilastik), as well as for manual classification, post-processing, vectorization and georeferencing, the use of the Jupyer Notebook available in this GitHub repository is demonstrated (section 3 below).<br/> 
Alternatively, for 2D and smaller 3D datasets, the Jupyter Notebook can be used for the entire workflow (including pixel classification; the implementation in the Jupyter Notebook is based on ilastik; sections 2–3 below). For large 3D datasets, there may be considerably longer computation times and larger RAM consumption when using the Jupyter Notebook for pixel classification, so that it is recommended to use ilastik and import the resulting pixel segmentation into the Jupyter Notebook for further analysis (sections 1 and 3 below).<br/> 
In this tutorial, we illustrate both options, using the magnetometer data from Boviolles presented in section 4.1 of the paper. These can be downloaded from: https://zenodo.org/records/ (hereafter referred to as ‘the Zenodo repository’), see the ‘Magnetograms’ folder. The results shown in the paper were obtained using ilastik for pixel classification and object creation.<br/>
## 1. Pixel classification and object creation in ilastik<br/>
### Step 1
Download ilastik from: https://www.ilastik.org/download. To install the programme, follow the instructions in: https://www.ilastik.org/documentation/basics/installation. What is shown in this tutorial is based on ilastik v1.4.1.<br/>
Full documentation is provided at: https://www.ilastik.org/documentation.<br/>
After installing, open ilastik and create a new project by selecting ‘Pixel Classification’ from the segmentation workflows. Enter a name for the project and save it.
### Step 2


