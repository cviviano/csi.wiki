# Color Theory
The way that color mixes in the red, green, and blue channels of an image is essential for understanding and interpreting custom parameter combinations.  Simply, color mixing can be understood in the 'Venn diagram'-type depiction below.  Red+Green = Yellow, Red+Blue = Magenta, and Green+Blue=Cyan.  All three colors combine to create white.  An image is made of three channels – the red, green, and blue channel, that are combined to make an 'RGB' image.

<img width="250" height="244" alt="image" src="https://github.com/user-attachments/assets/cd10c05a-e8fa-4f66-b2f4-1cc993514f79" />



For an image, each of the three channels can have values that range from 0 to 255.  This is because 255 is the largest number that can be stored in an 8-bit byte.  This color range can be represented by a 3-axes plot, where the value for each color component is plotted in this 3-d space (the origin represents R=0, G=0, B=0, or black).  When all three channels have the same value, they fall along a grayscale line from black (0, 0, 0) to white (255, 255, 255).  This concept is depicted in two different ways below to show that the inside of the cube is 'filled' with colors. 



image2020-11-12_19-24-17.pngColor Spaces

Choosing useful parameters
While the standard browse products are useful for quickly surveying a scene, as you become more familiar with the summary parameters and the spectral features of the minerals of interest, you will start to hone in on which parameters can be sensitive to different minerals.  Below is a chart of useful parameter combinations for minerals of interest (specifically for MSP spectral resolution, but applicable to the targeted data as well).  Parameters + (in green column) should have high values (bright colors) in your RGB composites.  Parameters - (in red column) should have relatively high values (somewhat bright colors) in your RGB composites as well, but maybe not as strong as the parameters in the green column.  This is by no means a final or definitive product – only a helpful starting place.  Find your own combinations to best help you identify your minerals of interest!


Viviano, Christina E. > CSI: Stretching custom parameters > Screen Shot 2020-11-16 at 10.13.31 AM.png

So, for example, we would use BD2355, D2300, and D2200 to help highlight locations of chlorite, prehnite, and epidote in a scene.  Chlorite is relatively common, prehnite occurs in some locations, and epidote has only been identified in a single setting thus far.  
I always recommend putting the most important parameter in the red channel, as your eye has better ability to detect more subtle variations in red light (vs blue light).
Selecting custom parameters in the CSI
You can choose a custom RGB color composite by choosing the 'Custom' tab in the "IMAGE COMPOSITE SETTINGS" panel.   Here, you can use the droplist to select any parameter for the red, green, and blue channels of your image.  Again, you can choose "Parameter Info" to get information on the specific sensitivities of each parameter chosen. 


Viviano, Christina E. > CSI: Stretching custom parameters > Screen Shot 2020-11-16 at 10.57.37 AM.pngViviano, Christina E. > CSI: Stretching custom parameters > Screen Shot 2020-11-16 at 11.00.09 AM.png

The 'Refined' button can be toggled on or off.  This displays a filtered version of the summary parameters, where a noise-reduction procedure has been applied to the data.  While the majority of the time the 'refined' version look much clearer, in some cases the noise-reduction can start to remove actual features (especially if they are small and patchy).  So, it's always good practice to toggle this on and off to make sure nothing spatially coherent (not noise) is missing (see below for a more blatant example of where refined version tries to remove actual, patchy features).
Viviano, Christina E. > CSI: Stretching custom parameters > refined_CSI.gif



Stretching custom parameters in the CSI
You can choose how harshly you stretch your composite.  The default is a 3-sigma stretch, where all of the values in the resulting parameter image are stretched.  Note: Even those pixels that technically have negative band depths are being stretched to encompass the full dynamic range of the image, and may appear relatively bright.  To make the stretch harsher, lower the value (1-sigma stretch), to soften it, make it higher (10-sigma stretch).
Viviano, Christina E. > CSI: Stretching custom parameters > Screen Shot 2020-11-16 at 11.45.07 AM.png

1-sigma stretch:

1-sigma stretch

10-sigma stretch:

Viviano, Christina E. > CSI: Stretching custom parameters > Screen Shot 2020-11-16 at 12.02.11 PM.png



