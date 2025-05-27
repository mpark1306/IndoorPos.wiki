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

###  Tirsdag den 27. maj 2025
Projektbeskrivelse
Formålet med projektet er at få flere ESP32-enheder til at kommunikere trådløst via ESP-NOW protokollen, uden behov for en router. Enhederne danner et mesh-netværk, hvor de regelmæssigt sender "heartbeat"-beskeder med statusoplysninger.

## Hvad er lavet
Vi har samlet og testet hele koden til et funktionelt trådløst mesh-system mellem ESP32-enheder.
Implementeret ESP-NOW med korrekt kanal-synkronisering via esp_wifi_get_channel().
Tilføjet flere ESP32 MAC-adresser manuelt og sikret, at enheden ikke forsøger at sende til sig selv.
Konfigureret heartbeat-beskeder der sendes hver 2. sekund til alle andre enheder i netværket.
Tilføjet send- og modtage-callbacks for debug/output i Serial Monitor.
Vi testede med mindst to enheder og kunne observere både sending og modtagelse af beskeder i realtid.

