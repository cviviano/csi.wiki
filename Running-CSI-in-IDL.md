# Getting Started

After cloning the CSI repository, start IDL and navigate to the top-level CSI repository directory, or ensure that this directory is included in your IDL search path.

Launch CSI from the IDL command line with:

`CSI`

The csi.pro launcher determines the location of the CSI installation, configures the IDL search path for the required CSI routines, locates the bundled ancillary files and spectral libraries, and starts the CSI graphical user interface.

Optionally, specify the directory containing your CRISM data products:

`CSI, DIRECTORY='/path/to/crism/data/'`

The DIRECTORY keyword specifies the initial location used when selecting CRISM input products. It is separate from the CSI installation directory; CSI determines the locations of its source code, spectral libraries, wavelength tables, and other ancillary resources from the repository location.

# Starting an Analysis

After launching CSI, select the CRISM observation and associated products to be analyzed. CSI reads the input products and opens the main analysis interface.

The interface can then be used to:

* Display CRISM parameter and browse products.
* Define numerator and denominator regions of interest (ROIs).
* Extract and ratio CRISM spectra.
* Compare extracted spectra with CRISM MICA type spectra and laboratory reference spectra.
* Record mineralogical and morphological interpretations.
* Save analysis results for later use.

# IDL Search Path

If IDL cannot locate csi.pro, add the top-level CSI repository directory to the IDL search path. For example:

`!PATH = EXPAND_PATH('+<path-to-csi>') + PATH_SEP(/SEARCH_PATH) + !PATH`

Alternatively, the CSI repository can be added permanently to the IDL search path using the IDL Workbench preferences or the IDL_PATH environment variable.

Once the repository is on the IDL search path, CSI can be started in subsequent IDL sessions simply with:

`CSI`

# Updating CSI

If CSI was installed by cloning the GitHub repository, updates can be obtained from the command line by navigating to the repository and running:

`git pull`

Restart IDL after updating CSI to ensure that modified procedures and functions are recompiled before use.