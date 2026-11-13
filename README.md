# BiOP Analysis

Includes all scripts for spheroid and cylinder print analysis. Raw .czi images are not included in the repo due to file size limitations, but are available upon request.

Spheroids are segmented and analyzed using intensity thresholding in an ImageJ macro (`imagej/macros/`) which outputs spheroid size and circularity metrics in a .csv (`imagej/exports/`). Cylinders are segmented and analyzed using OpenCV intensity thresholding in a Jupyter notebook (`cylinder-segmentation.ipynb`).

Results are plotted in Jupyter notebooks (`spheroid-plots.ipynb` and `cylinder-plots.ipynb`).

## Repository

### License
This software is licensed under the BSD 3-Clause License.

### Reporting security issues
If you believe you have found a security issue, please responsibly disclose by contacting us at security@chanzuckerberg.com.

### Code of conduct
This project adheres to the Contributor Covenant code of conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to opensource@chanzuckerberg.com.
