# Problemer
1. Forbindelse via ESP-Now vs. direkte via Router.
2. Forbindelsesproblemer opstod, når en ESP32-enhed var direkte tilsluttet server-pc’en, hvilket forhindrede korrekt kommunikation med serveren.

# Diskutioner og Løsninger  
1. I den oprindelige løsning med ESP-NOW kommunikerede enhederne direkte med hinanden, men de kunne ikke snakke med hinanden. I den nye løsning benyttes en router, hvor enhederne sender data via routeren til en lokal server, som præsenterer de indkomne data.
2. Problemet blev løst ved at give ESP32-enheden strøm fra en powerbank/batteri. Herefter fungerede forbindelsen til serveren som forventet.