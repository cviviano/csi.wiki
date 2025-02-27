## Displays
The initial window will pop up where the left main display will show the TAN browse product for your image.  The right main display will show the default Browse Product for your image, MAF.  

![Browse](https://github.com/user-attachments/assets/b6a40b0a-2e4e-4021-802c-1e2fe5f3e21d)
## Choosing Browse Products:
Choose which Browse product you'd like to view from the browse list.  Click the "Browse Info" button in the left panel under the IMAGE COMPOSITE SETTINGS to find out what parameters make up the MAF product.  This shows additional information about the browse product for interpretation.

![Browse_options](https://github.com/user-attachments/assets/5c0c9a0d-b476-4f16-8f3d-02707ef15fed)
![Browse_components](https://github.com/user-attachments/assets/eff81a02-7beb-4bf7-bc64-691dceb8d1d8)
## Interpreting Browse Products:
Summary parameter are placed into the Red, Green, and Blue channels of an RGB image.  Colors displayed reflect the intensity of the individual channel.  For instance, if the MAF product is very red in color, that means it is strong in the R channel (OLINDEX3) and weak in the green (LCPINDEX2) and blue (HCPINDEX2) channels.  We can see that red colors map on the cube below along high R values, and low G and B values. Based on the description of the MAF browse product, we expect olivine to be strong in the OLINDEX3 parameter, and thus red pixels may indicate the presence of olivine. Likewise, if the image shows cyan colors, we know it is high in the LCPINDEX2 and HCPINDE2 channels and low in the OLINDEX3 (red) channel.  This is consistent with pyroxene.  Use the color cube below to help you interpret which channels, red, green, or blue, have high values until you get the hang of color theory.

![RGB_graph](https://github.com/user-attachments/assets/412cb77d-dc84-4d95-9fe3-74acdce7abfb)
## Example: PFM Browse Product:
The PFM browse product might be a useful one to highlight.  It is sensitive to a number of Fe/Mg-bearing alteration minerals present in many CRISM scenes.  The combination for this product is:
R: BD2355
G: D2300
B: BD2295
We can see in the spectra below that minerals like prehnite and chlorite have absorptions centered at 2355 nm (2.35 µm) – where the red drop line is centered, whereas minerals like Fe-smectite have bands positioned at 2295 nm (2.29 µm) – where the blue drop line is centered. 

![Shifting_spectra](https://github.com/user-attachments/assets/c8667cef-315a-4fc1-ad3f-a6cc3eb719b4)

And thus, the PFM product is good at identifying subtle shifts in the ~2.3 µm band position.  The redder the color, the longer the 2.3-µm band center, the bluer the color, the shorter the band center:

![2pt3_band_shift](https://github.com/user-attachments/assets/7d38412d-7bee-4c10-b744-827c47801412)
![PFM](https://github.com/user-attachments/assets/76a4b5eb-6c39-4b8f-bb37-99058281aa8e)
