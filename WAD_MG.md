De analysemodule WAD_MG voor WAD software is bedoeld voor analyse van flatfield opnames van een mammograaf. De analysemodule kent twee acties:

1. WAD_MG_AEC: analyse van parameters uit de DICOM header gerelateerd aan de belichtingsautomaat (Automatic Exposure Control, AEC)
1. WAD_MG_flatField: analyse van een flatfield opname

De opnames worden met een flatfield fantoom (EUREF: 'standaard test block') gemaakt worden, doorgaans een PMMA blok van 4 tot 5 cm dat de gehele detector bedekt. Voor de AEC test opnamen moet de automaat gebruikt worden. Voor de flatfield opname kan een vaste mAs waarde (vergelijkbaar met de waarde die de belichtingsautomaat geeft) gebruikt worden, dit heeft als voordeel dat de detector onafhankelijk van de belichtingsautomaat getest wordt, en als nadeel dat de buisopbrengst van invloed is op de resultaat. De flatfield analyse kan ook op een opname met de belichtingsautomaat worden uitgevoerd. Voor de flatfield analyse is het essentieel dat een DICOM type 'for processing' (klasse codering: 1.2.840.10008.5.1.4.1.1.1.2.1) gebruikt wordt.

## Functionele beschrijving
### WAD_MG_AEC
Deze actie haalt een aantal parameters uit de DICOM header, gerelateerd aan de werking van de belichtingsautomaat. De opname moet dus met de belichtingsautomaat zijn gemaakt.

_Beschrijving van de analyse_
* AEC - Exposure [mAs]: uit DICOM veld ExposureInuAs, of als dat niet gedefinieerd is: Exposure
* AEC - Exposure Index: DICOM veld te configureren (configuratie file, zie hieronder)
* AEC - Exposure Time: uit DICOM veld ExposureTime
* AEC - Organ Dose: uit DICOM veld OrganDose
* AEC - Entrance Dose [mGy]: uit DICOM veld EntranceDoseInmGy

Overige velden:
* kVp: uit DICOM veld KVP
* AEC Anode Target Material: uit DICOM veld AnodeTargetMaterial
* AEC Filter Material: uit DICOM veld FilterMaterial
* AEC Sensor: uit DICOM veld ExposureControlModeDescription

### WAD_MG_flatField
De functionaliteit van de actie WAD_MG_flatField is gelijk aan die van het programma FlatFieldTest.exe dat beschikbaar is gesteld via de [EUREF](http://www.euref.org). NB: Voor de flatfield analyse is het essentieel dat een DICOM type 'for processing' (klasse codering: 1.2.840.10008.5.1.4.1.1.1.2.1) gebruikt wordt.

_Beschrijving van de analyse_
Voor de Flatfield Global analyse worden alle pixels in het beeld gebruikt, behalve enkele rijen bovenaan en onderaan de detector (zie parameter `skipRows` in configuratie file)
* Flatfield Global - Mean: gemiddelde van alle pixel waardes
* Flatfield Global - SD: standaard deviatie van alle pixel waardes
* Flatfield Global - SNR: Mean / SD

Voor de ROI analyse wordt een vierkante ROI, grootte 10mm x 10mm, over het gehele beeld heen 'geschoven' in stapjes van 5mm. Van elke ROI worden een aantal grootheden berekend:
* Flatfield ROI - SNR: SNR (=mean/SD) per ROI, gemiddeld over alle ROI's
* Flatfield Deviating Pixels - aantal pixels dat onder of boven de drempelwaarde ligt. Drempelwaarde is gedefinieerd als fractie van het gemiddelde ROI signaal. De fractie moet gedefinieerd worden, zie parameter `threshold` in de configuratie file.
* Flatfield Deviating ROIs - aantal ROIs waarvan de SNR onder of boven de drempelwaarde ligt. Drempelwaarde is gedefinieerd als fractie van de gemiddelde SNR-per-ROI. De fractie moet gedefinieerd worden, zie parameter `SNRthreshold` in de configuratie file.

De ROI analyse genereert ook een afbeelding van de flatfield opname met daaroverheen de Deviating Pixels in rood gemarkeerd en de Deviating ROIs in blauw. Aangezien de mammogrammen doorgaans vrij veel pixels bevatten, wordt slechts 1 op de 25 pixels weergegeven, en de Deviating Pixels kunnen ook over elkaar heen vallen. De afbeelding is dus duidelijk indicatief.

Een complete lijst met de coordinaten van de deviating pixels is te vinden in 'niveau 2' van de resultaten.

## Configuratie file
