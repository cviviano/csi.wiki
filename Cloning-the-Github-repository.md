# Installation

## Clone the CSI repository from GitHub:

`git clone https://github.com/cviviano/csi.git`

## Move into the newly created CSI directory:

`cd csi`

## Set up IDL to handle it cleanly:
CSI is written in IDL and does not require a separate compilation or installation step. The CSI source directory should be added to the IDL search path so that the required procedures and functions can be located.

For example, from within IDL:

`!PATH = EXPAND_PATH('+<path-to-csi>') + PATH_SEP(/SEARCH_PATH) + !PATH`

Alternatively, the CSI directory can be added permanently to the IDL path through the IDL preferences or the IDL_PATH environment variable.

## Keep your version up-to-date:
To update an existing clone to the latest version:

`cd csi`
`git pull`