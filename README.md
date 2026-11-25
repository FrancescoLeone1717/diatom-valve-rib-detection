# diatom-valve-ribsdetection
<p align="justify">
This code analyzes TEM images of diatom valves in an automated fashion using a custom-made algorithm written in Python to detect radial ribs and transverse connection between radial ribs.<br>
  This python code uses Python 3.9.2 and several packages (numpy, pandas, matplotlib, scikit-image, mahotas, opencv-python (cv2), networkx, scipy, plantcv, skan), version requirements are specified in a text file accompanying the code.<br>
  The rib detection algorithm proceeds in three steps:<br>
  In a first step, the valve was segmented into a binary mask subtracting a background image, obtained through morphological reconstruction, followed by Otsu thresholding. The valve center was then determined as the center-of-mass of the binary valve mask, while the effective valve radius was computed as $r_{\text{eff}} = \sqrt{A/\pi}$, assuming an approximately circular valve geometry, where A is the mask area.  A central region-of-interest was defined by automatically excluding the valve margin and central annulus. Specifically, this region-of-interest was bounded by two concentric rings centered on the valve center: the outer ring was obtained by morphological erosion of the valve mask and the inner ring was defined as a circle with a radius equal to 30% of the outer ring’s radius. Only ribs and transverse connection within the region-of-interest were included in the analysis.<br>
  In a second step, histogram equalization was applied to the region-of-interest, followed by a Meijering filter [2], which is commonly used to detect continuous ridges. The resulting silica network was segmented using a manually determined threshold, which defines a binary mask. Importantly, the threshold was kept constant across all valves across all conditions.<br>
  In a third step, the binary skeleton mask was converted into a graph representation using the skan Python package, which identifies skeleton pixels as nodes or edges based on 8-connectivity. Pixels with three neighbors were classified as branch points, pixels with one neighbor as endpoints, and chains of pixels with exactly two neighbors were collapsed into edges connecting the nearest branch points and/or endpoints.<br>
  The resulting graph was then constructed using the networkx Python package, based on the branch-point/endpoint connectivity table produced by the skan Python package.
To classify edges of this graph as either radial ribs or transverse connections, a modified minimum spanning tree algorithm was applied. Specifically, edge weights were defined based on length of each segment length and its angle relative to the radial direction.  

  
[1] Yen J.C., Chang F.J., and Chang S. (1995) “A New Criterion for Automatic Multilevel Thresholding” IEEE Trans. on Image Processing, 4(3): 370-378. DOI:10.1109/83.366472 <br>
[2]  Meijering, E., Jacob, M., Sarria, J. C., Steiner, P., Hirling, H., Unser, M. (2004). Design and validation of a tool for neurite tracing and analysis in fluorescence microscopy images. Cytometry Part A, 58(2), 167-176. DOI:10.1002/cyto.a.20022
</p>

# diatom-valve-ribsdetection
<p align="justify">
This code analyzes TEM images of diatom valves in an automated fashion using a custom-made algorithm written in Python to detect radial ribs and transverse connection between radial ribs.<br>
  This python code uses Python 3.9.2 and several packages (numpy, pandas, matplotlib, scikit-image, mahotas, opencv-python (cv2), networkx, scipy, plantcv, skan), version requirements are specified in a text file accompanying the code.<br>
  The rib detection algorithm proceeds in three steps:<br>
  In a first step, the valve was segmented into a binary mask subtracting a background image, obtained through morphological reconstruction, followed by Otsu thresholding. The valve center was then determined as the center-of-mass of the binary valve mask, while the effective valve radius was computed as $r_{\text{eff}} = \sqrt{A/\pi}$, assuming an approximately circular valve geometry, where A is the mask area.  A central region-of-interest was defined by automatically excluding the valve margin and central annulus. Specifically, this region-of-interest was bounded by two concentric rings centered on the valve center: the outer ring was obtained by morphological erosion of the valve mask and the inner ring was defined as a circle with a radius equal to 30% of the outer ring’s radius. Only ribs and transverse connection within the region-of-interest were included in the analysis.<br>
  In a second step, histogram equalization was applied to the region-of-interest, followed by a Meijering filter [2], which is commonly used to detect continuous ridges. The resulting silica network was segmented using a manually determined threshold, which defines a binary mask. Importantly, the threshold was kept constant across all valves across all conditions.<br>
  In a third step, the binary skeleton mask was converted into a graph representation using the skan Python package, which identifies skeleton pixels as nodes or edges based on 8-connectivity. Pixels with three neighbors were classified as branch points, pixels with one neighbor as endpoints, and chains of pixels with exactly two neighbors were collapsed into edges connecting the nearest branch points and/or endpoints.<br>
  The resulting graph was then constructed using the networkx Python package, based on the branch-point/endpoint connectivity table produced by the skan Python package.
To classify edges of this graph as either radial ribs or transverse connections, a modified minimum spanning tree algorithm was applied. Specifically, edge weights were defined based on length of each segment length and its angle relative to the radial direction.  

  
[1] Yen J.C., Chang F.J., and Chang S. (1995) “A New Criterion for Automatic Multilevel Thresholding” IEEE Trans. on Image Processing, 4(3): 370-378. DOI:10.1109/83.366472 <br>
[2]  Meijering, E., Jacob, M., Sarria, J. C., Steiner, P., Hirling, H., Unser, M. (2004). Design and validation of a tool for neurite tracing and analysis in fluorescence microscopy images. Cytometry Part A, 58(2), 167-176. DOI:10.1002/cyto.a.20022


</p>

## Repository structure
```
diatom-valve-ribsdetection/
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
├── requirements-lock.txt
├── docs/
│   └── SETUP_Environment.txt
└── notebooks/
    ├── RibRecognitionDiatoms.ipynb
    └── trial.mplstyle
```

