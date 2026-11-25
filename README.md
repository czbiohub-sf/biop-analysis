# BiOP Analysis

Includes all scripts for spheroid and cylinder print analysis for the upcoming Biohub Organoid Printer (BiOP) prepint, which is run using the control software in https://github.com/czbiohub-sf/biop. Raw .czi images are not included in this repo due to file size limitations, but are available upon request.

Spheroids are segmented and analyzed using intensity thresholding in an ImageJ macro (`imagej/macros/`) which outputs spheroid size and circularity metrics in a .csv (`imagej/exports/`). All ImageJ macros should be run in ImageJ/Fiji. Cylinders are segmented and analyzed using OpenCV intensity thresholding in a Jupyter notebook (`cylinder-segmentation.ipynb`).

Results are plotted in Jupyter notebooks (`spheroid-plots.ipynb` and `cylinder-plots.ipynb`).

## Repository

### License
This software is licensed under the MIT License. All data provided is licensed under Creative Commons Attribution 4.0.

### Reporting security issues
If you believe you have found a security issue, please responsibly disclose by contacting us at security@biohub.org.

### Code of conduct
This project adheres to the Contributor Covenant code of conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to opensource@biohub.org.

## Acknowledgements
This analysis suite was developed by Michelle W.L. Khoo (@mwlkhoo), as a member of Rafael-Gomez Sjoberg's (@rafa-gomez-s) Bioengineering team at Biohub.