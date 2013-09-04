De analysemodule WAD_MR voor WAD software is bedoeld voor analyse van opnames van het ACR fantoom, maar diverse onderdelen ('acties') zijn ook bruikbaar voor andere fantomen. De analysemodule kent onderstaande acties:

1. [WAD_MR_TxAmplFreq](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_txamplfreq): Transmitter amplitude en frequentie uit de DICOM header.
1. [WAD_MR_geomXY](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_geomxy): Geometrie in het beeldvlak van een ronde of elliptische doorsnede van fantoom. Deze module meet de diameter van het fantoom in horizontale en verticale richting. Bij gebruik van het ACR fantoom is dit de transversale doorsnede.
1. [WAD_MR_geomZ](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_geomz): Geometrie in de lengterichting van een cylindisch fantoom. Bij het ACR fantoom is dit de sagitale doorsnede.
1. [WAD_MR_SNR](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_snr): SNR van het (phased array: gecombineerde spoelen) beeld, ghosting en signaal (B1) uniformiteit.
1. [WAD_MR_SNR_MultiChannel](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_multichannel): SNR analyse per spoelelement voor phased array spoelen.
1. [WAD_MR_B0_uniformity](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_b0_uniformity): Uniformiteit van het statisch magneetveld.

## Functionele beschrijving
### WAD_MR_TxAmplFreq
Deze actie haalt een aantal parameters uit de DICOM header, te weten de transmitter amplitude en frequentie. De beschikbaarheid van deze parameters hangt af van het merk MR scanner. In de configuratie file moet gedefinieerd staan welke DICOM velden voor Amplitude en Frequentie gebruikt moeten worden. Zie verder [hier](#configuratie-file).

_Beschrijving van de analyse_
* Transmitter - Amplitude: bij GE en Siemens beschikbaar in een privé veld
* Transmitter - Frequentie: beschikbaar in DICOM veld ImagingFrequency



## Configuratie file
### Acties
* **WAD_MR_TxAmplFreq**

 * Parameters `<params>`

  `<EI_field>` naam van het DICOM veld waar de Exposure Index uit gehaald moet worden. De naamgeving is die van de Matlab DICOM info structuur.

 * Actielimieten
  `<xxx>`
  `<ExposureIndex>`
  `<ExposureTime>`
  `<OrganDose>`
  `<EntranceDose>`
  `<kVp>`
