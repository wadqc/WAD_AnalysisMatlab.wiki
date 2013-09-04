De analysemodule WAD_MR voor WAD software is bedoeld voor analyse van opnames van het ACR fantoom, maar diverse onderdelen ('acties') zijn ook bruikbaar voor andere fantomen. De analysemodule kent onderstaande acties:

1. [WAD_MR_TxAmplFreq](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_txamplfreq): Transmitter amplitude en frequentie uit de DICOM header.
1. [WAD_MR_geomXY](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_geomxy): Geometrie in het beeldvlak van een ronde of elliptische doorsnede van fantoom. Deze module meet de diameter van het fantoom in horizontale en verticale richting. Bij gebruik van het ACR fantoom is dit de transversale doorsnede.
1. [WAD_MR_geomZ](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_geomz): Geometrie in de lengterichting van een cylindisch fantoom. Bij het ACR fantoom is dit de sagitale doorsnede.
1. [WAD_MR_SNR](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_snr): SNR van het (phased array: gecombineerde spoelen) beeld, ghosting en signaal (B1) uniformiteit.
1. [WAD_MR_SNR_MultiChannel](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_multichannel): SNR analyse per spoelelement voor phased array spoelen.
1. [WAD_MR_B0_uniformity](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#wad_mr_b0_uniformity): Uniformiteit van het statisch magneetveld.

## Functionele beschrijving
### WAD_MR_TxAmplFreq
Deze actie haalt een aantal parameters uit de DICOM header, te weten de transmitter amplitude en frequentie. De beschikbaarheid van deze parameters hangt af van het merk MR scanner. In de configuratie file moet gedefinieerd staan welke DICOM velden voor Amplitude en Frequentie gebruikt moeten worden. Zie verder [hier](https://github.com/jpakuijer/WAD_AnalysisMatlab/wiki/WAD_MR#acties).

_Beschrijving van de analyse_
* Transmitter - Amplitude: bij GE en Siemens beschikbaar in een privé veld
* Transmitter - Frequentie: beschikbaar in DICOM veld ImagingFrequency

### WAD_MR_geomXY
Deze actie berekent diameter in horizontale en verticale richting van een rond (of elliptisch) fantoom. Alleen beelden zonder enige objecten in het fantoom zijn geschikt voor deze actie. De berekening bestaat uit de volgende stappen:

1. image interpolation (optional)
1. edge detection using Canny edge filter:
   - calculate norm of gradient
   - thresholding on norm of gradient
   - thinning of edge by one of following two options:
     a) selection of pixel with largest gradient
     b) find zero-crossing of 2nd derivative by sub-pixel interpolation
1. fit ellipse to detected/selected edge points
1. selection of points based on angle (to exclude edge pixels at location
   of the air bubble in the phantom) and distance from fitted edge ( to
   exclude falsely detected edge points (2nd and 3rd iteration). These 
   parameters are configurable.
1. repeat steps 3 and 4 twice (three iterations in total)

_Beschrijving van de analyse_
* Geometrie X - Diameter [mm]: horizontale diameter
* Geometrie Y - Diameter [mm]: verticale diameter

Op resultaten niveau 2 wordt een afbeelding gepresenteerd die de gefitte ellips toont.


### WAD_MR_geomZ
### WAD_MR_SNR
### WAD_MR_SNR_MultiChannel
### WAD_MR_B0_uniformity


## Configuratie file
### Acties
* **WAD_MR_TxAmplFreq**

 * Parameters `<params>`
 * Als de transmitter amplitude is opgeslagen als getal, in een privé veld field, moet de veld naam en het type data gegeven worden. Het type moet een Matlab data type zijn. Voorbeeld van de configuratie voor een GE scanner:
```
<params>
  <TxAmpl>
    <field>Private_0019_1094</field>
    <type>int16</type>
  </TxAmpl>
  <TxFreq>
    <field>ImagingFrequency</field>
    </TxFreq>
</params>
```

  * Als de transmitter amplitude als ascii tekst in een private field is opgeslagen, dan kan een tekenreeks (pattern) gegeven worden waarachter het getal van de transmitter amplitude te vinden is. Voorbeeld configuratie voor een Siemens scanner:
```
<params>
  <TxAmpl>
    <field>Private_0029_1020</field>
    <type>char</type>
    <pattern>flReferenceAmplitude = </pattern>
  </TxAmpl>
  <TxFreq>
    <field>ImagingFrequency</field>
  </TxFreq>
</params>
```

 * Het `<type>` mag achterwege gelaten worden voor standaard DICOM velden zoals ImagingFrequency.
 * De transmitter frequentie is doorgaans te vinden in het standaard DICOM veld ImagingFrequency.
 * Actielimieten `<limits>` zijn te definieren voor de parameters
  `<TxAmpl>`
  `<TxFreq>`


* **WAD_MR_geomXY**

 * Parameters `<params>`
```
<params>
    <!-- image nummer voor geometrie -->
    <!-- toegestaan: <nummmer>, firstInSeries, lastInSeries -->
    <image>7</image>
    <!-- optie: interpolatie in beeld domein met factor 2-tot-de-macht <interpolPower> -->
    <!-- default waarde is 1 -->
    <interpolPower>1</interpolPower>
    <!-- optie: exclusie van luchtbel in fit van ellips, gedefinieerd als hoek in graden
    <!-- default waarde is 17 -->	    
    <excludeAngle_deg>17</excludeAngle_deg>
    <!-- optie: exclusie van pixels op afstand van de gefitte ellips, bij 2e en 3e iteratie -->
    <!-- default waardes zijn resp 20 en 10 -->
    <excludedst2_pix>20</excludedst2_pix>
    <excludedst3_pix>10</excludedst3_pix>
</params>
```

 * Actielimieten `<limits>` zijn te definieren voor de parameters '<diameterX_mm>' en '<diameterY_mm>'



* **WAD_MR_geomZ**

* **WAD_MR_SNR**

* **WAD_MR_SNR_MultiChannel**

* **WAD_MR_B0_uniformity**
