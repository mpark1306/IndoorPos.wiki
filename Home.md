> 1. ### **ESP32 Mesh Kommunikation – Projektlogbog**
* ### Logbog – Mandag den 26. maj 2025
Gruppeoprettelse
Der er dannet en projektgruppe med 4 personer.
## GitHub og samarbejde

Et fælles GitHub-repository er blevet oprettet.
Vi har oprettet individuelle branches til hver deltager for at sikre parallelt arbejde og lettere versionering via pull requests og merges.
Dette giver bedre overblik og struktur i samarbejdet.

## Research og planlægning

Vi har undersøgt projektets krav og diskuteret mulige løsninger.
Der blev udvekslet idéer og muligheder for funktionalitet samt hardware/softwareopsætning.

## Udvikling – BLE scanning
En fungerende BLE-scannerkode blev lavet.
Scanner efter Bluetooth Low Energy-enheder i tæt afstand (< 0.5 meter).

Viser følgende oplysninger (hvis tilgængeligt):
MAC-adresse
Signalstyrke (RSSI)
Enhedsnavn
Service UUID
Producentdata

* ### Logbog – Tirsdag den 27. maj 2025
Projektbeskrivelse
Formålet med projektet er at få flere ESP32-enheder til at kommunikere trådløst via ESP-NOW protokollen, uden behov for en router. Enhederne danner et mesh-netværk, hvor de regelmæssigt sender "heartbeat"-beskeder med statusoplysninger.

Hvad er lavet
Arduino-strengforståelse
Gennemgang af forskellen på C++- og Arduino-strenge.
Fejl som "RSSI:" + rssi blev identificeret og løst ved brug af String(rssi).
ESP-NOW mesh implementeret
Initialisering af ESP-NOW og Wi-Fi station mode.

Synkronisering af kanal via esp_wifi_get_channel().

MAC-adresser gemmes i array for nem håndtering af mesh-enheder.

Callback-funktioner til både sending og modtagelse.

Automatisk tilføjelse af peers, ekskluderer sig selv.

Heartbeat-pakker med timestamp sendes hvert 2. sekund.

Data logges i Serial Monitor for debug og bekræftelse.

Nøglefunktioner i koden
Heartbeat-interval: 2000 ms (2 sekunder).

ESP-NOW peers: Peers gemmes i array, og tilføjes dynamisk.

ESP-NOW callback-funktioner: Viser sendestatus og modtager data.

Wi-Fi kanal-synkronisering: Brug af esp_wifi_get_channel() sikrer kompatibilitet med Wi-Fi AP.

Stabil flash-initialisering: Brug af nvs_flash_init() og fejlhåndtering
