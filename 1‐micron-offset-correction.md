# 1-µm Offset Correction

In joined CRISM MTRDR spectra, the VNIR (S) detector data are spatially aligned and joined with the IR (L) detector data near 1 µm. Because of a nonlinear decrease in the spectral response toward the longest wavelengths of the VNIR detector, a small variable offset can remain between the overlapping VNIR and IR portions of an extracted, unratioed spectrum.

## Applying the Correction

The 1-µm offset correction estimates the difference between the overlapping VNIR and IR wavelengths and applies a multiplicative adjustment to the VNIR portion of the spectrum. The correction uses a fourth-order polynomial beginning at approximately 720 nm to smoothly adjust the VNIR reflectance until it matches the IR detector in the overlap region. This approach was also applied to the CRISM MICA library spectra described in [Viviano et al. 2014](https://agupubs.onlinelibrary.wiley.com/doi/10.1002/2014JE004627)

## When to Use It

The correction is intended to remove a detector-join artifact, not a natural spectral feature. It is therefore most relevant when examining joined VNIR–IR spectra that show an obvious discontinuity near the detector boundary. The underlying CRISM spectral range spans the VNIR and IR detectors, and features of scientific interest—including the broad ~1 µm absorptions of Fe-bearing minerals—can extend across this boundary.

## Best Practice

Compare spectra with and without the offset correction, particularly when interpreting features near 1 µm. The correction should improve continuity across the detector join without introducing or substantially modifying the shape of genuine mineral absorption features.