De analysemodule WAD_MG voor WAD software is bedoeld voor analyse van flatfield opnames van een mammograaf. De analysemodule kent twee acties:

1. WAD_MG_AEC: analyse van parameters uit de DICOM header gerelateerd aan de belichtingsautomaat (Automatic Exposure Control, AEC)
1. WAD_MG_flatField: analyse van een flatfield opname

De opnames worden met een flatfield fantoom (EUREF: 'standaard test block') gemaakt worden, doorgaans een PMMA blok van 4 tot 5 cm dat de gehele detector bedekt. Voor de AEC test opnamen moet de automaat gebruikt worden. Voor de flatfield opname kan een vaste mAs waarde (vergelijkbaar met de waarde die de belichtingsautomaat geeft) gebruikt worden, dit heeft als voordeel dat de detector onafhankelijk van de belichtingsautomaat getest wordt, en als nadeel dat de buisopbrengst van invloed is op de resultaat. De flatfield analyse kan ook op een opname met de belichtingsautomaat worden uitgevoerd.

## Functionele beschrijving
### WAD_MG_AEC
Deze actie haalt een aantal parameters uit de DICOM header, gerelateerd aan de werking van de belichtingsautomaat:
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


## Configuratie file
