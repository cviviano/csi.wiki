# Importing CSI Results into ArcGIS or QGIS

Saved CSI .csv files can be imported into ArcGIS Pro or QGIS to display analyzed locations alongside other spatial datasets. The CSI table contains the latitude and longitude of each extracted location, allowing the records to be converted directly to a spatial point layer.

# Importing CSI Results into ArcGIS Pro

Saved CSI .csv files can be imported into ArcGIS Pro to display analyzed locations alongside other spatial datasets. Add the .csv file to the project and use XY Table To Point, assigning the CSI longitude field as X and latitude as Y. Select the appropriate geographic coordinate system for the Mars coordinates. CSI's fill and line color values are retained as attributes but are not automatically applied as ArcGIS symbology; these fields can be used to recreate the CSI convention, where fill color represents the spectrally dominant phase and outline color represents the secondary phase.

# Importing CSI Results into QGIS

Saved CSI .csv files can also be imported into QGIS using Add Delimited Text Layer. Assign the CSI longitude field as X and latitude as Y, and select the appropriate Mars coordinate reference system. The CSI fill and line color values are preserved as attributes and can be used to reproduce the CSI mineral-color convention in the layer symbology, with fill representing the spectrally dominant phase and the outline representing the secondary phase.