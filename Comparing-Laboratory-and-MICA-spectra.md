# Comparing with MICA and Laboratory Spectra

CSI allows extracted CRISM spectra to be compared directly with MICA type spectra and corresponding laboratory reference spectra ([Viviano et al. 2014](https://agupubs.onlinelibrary.wiley.com/doi/10.1002/2014JE004627)). The MICA library contains representative CRISM spectra for mineral phases identified on Mars, selected from published detections and paired with laboratory analog materials where available.

# Evaluating Spectral Matches

Use the reference spectra as a guide for evaluating the **positions, shapes, widths, and relative strengths** of diagnostic absorption features, rather than relying solely on the visual similarity of the overall spectrum. The MICA spectra incorporate characteristics of actual CRISM observations—including mixtures, noise, and observational effects—while laboratory spectra provide a cleaner representation of the expected mineral signature. Positive mineral identification requires detailed examination of absorption-band positions and relative strengths.

# Consider Mixtures and Natural Variability

A CRISM spectrum should not be expected to reproduce a laboratory spectrum exactly. Mineral composition, grain size, abundance, and mixing with other phases can modify the position and strength of spectral features. Comparing the unknown spectrum with both the MICA and laboratory spectra therefore provides complementary context for assessing whether the observed absorptions are consistent with a proposed mineral identification.

# Identifying Dominant and Secondary Spectral Contributors

When more than one mineral phase is identified as a plausible contributor to the extracted spectrum, CSI prompts the user to designate the spectrally dominant phase and a secondary phase. These assignments should reflect the interpretation of the diagnostic absorption features observed in the CRISM spectrum and their comparison with the MICA and laboratory reference spectra. The dominant/secondary designation also controls the color associated with the spectrally dominant phase.  The dominant color is assigned to the ROI fill, while the color associated with the secondary phase is assigned to the ROI outline. This provides a compact visual representation of both the primary and secondary spectral interpretations when reviewing mapped ROIs in JMARS and ArcGIS.