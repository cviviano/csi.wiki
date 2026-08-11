# Importing CSI Results into JMARS

Saved CSI `.csv` files can be imported into JMARS as a custom shape layer for viewing analyzed locations in their geographic context. In JMARS, add a Custom Shape Layer, import the CSI .csv file, and identify the CSI latitude and longitude fields as the spatial coordinates.

CSI saves the fill and line color information in the format expected by JMARS, so these colors are automatically applied when the `.csv` file is imported. The fill color represents the spectrally dominant phase, while the outline color represents the secondary phase, allowing the spectral interpretations assigned in CSI to be preserved directly in the JMARS display.


_Example figure created from pulling .csv file into JMARS and doing a 3d drape._:

<img width="397" height="828" alt="Screenshot 2026-08-11 at 11 22 34 AM" src="https://github.com/user-attachments/assets/c725bd16-5cc3-4995-8598-0eca1a14dd2d" />
