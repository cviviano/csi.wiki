# Input Files

CSI accepts processed CRISM I/F (.img) products. At startup, select the detector/product type to analyze and then select the corresponding I/F image. CSI automatically searches for associated parameter, browse, and DDR products.

Supported input configurations include:

* S detector: S-detector TRR3 corrected I/F image.
* L detector: L-detector TRR3 corrected I/F image.
* S + L: corresponding S- and L-detector TRR3 corrected I/F images.
* J (joined): map-projected TER3 I/F product.

Example input products might look like:

`frt0000XXXX_07_if165_s_trr3_CAT_corr.img    # S-detector I/F`
`frt0000XXXX_07_if165_l_trr3_CAT_corr.img    # L-detector I/F`

`frt0000XXXX_07_if165_j_ter3.img             # Joined/map-projected I/F`

For TRR3 products, CSI currently expects the associated summary-parameter products in the same directory:

`*s*_2014params.img`
`*s*_2014params_flat.img`

`*l*_2014params.img`
`*l*_2014params_flat.img`

and the corresponding DDR product in a neighboring ddr directory:

`../ddr/*s_ddr1.img`
`../ddr/*l_ddr1.img`

For TER3/J products, CSI searches the image directory for the associated summary parameter and browse products:

`*su*ter3.img        # summary parameters`
`*sr*ter3.img        # refined/flattened parameters`
`*_br*j_ter3.img     # browse products`

Associated ENVI/PDS header information must also be available so that CSI can determine image dimensions, wavelength values, wavelength units, and other metadata.

# Required filename convention
CSI's current automatic file discovery depends on these filename patterns and directory relationships. So renaming the CRISM products can prevent CSI from locating their companion products.