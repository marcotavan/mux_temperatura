# ESP32 Relay X4: sonde e OTA

Configurazione attuale: rele 1/GPIO32 e 2/GPIO33 disponibili via MQTT;
rele 3/GPIO25 interrompe VCC sonde e rele 4/GPIO26 interrompe DATA, entrambi
su COM-NC e diseccitati normalmente. Il flussostato non viene letto.
La sonda `3a01192e4d8eca28` e sul tubo 4, uscita 3 del Cordivari: ritorno pavimenti.
Per sequenza e verifiche vedere il [README](../README.md#collegamenti).


## OTA

L'aggiornamento firmware e disponibile dalla pagina di setup AP, tramite upload
del file applicativo `mux_temperatura.bin`. Restano attivi rollback OTA,
diagnostica sonde, configurazione Wi-Fi/MQTT e recupero con rele NC.

La precedente funzione flussostato e stata rimossa. Il codice storico rimane
nella [cronologia GitHub](https://github.com/marcotavan/mux_temperatura/commit/c4568af).
Gli schemi nella cartella `schema` descrivono quella versione storica: per
il cablaggio attuale seguire la tabella e la sequenza nel README.
