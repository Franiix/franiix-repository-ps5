# File da copiare sulla PS5

Questi file non sono payload: Payload Manager non li installa. Si copiano a mano via FTP.
I file non sono in questo repo (i loro autori non hanno messo una licenza): si scaricano dalle fonti.

## 1. Avviare il server FTP
1. In Payload Manager scegliere **ftpsrv** dalla sorgente "Franiix PS5" e avviarlo.
2. Collegarsi dal PC con un client FTP (FileZilla, WinSCP):
   - host: IP della PS5
   - porta: **2121**
   - utente e password: qualsiasi (non serve autenticazione)

## 2. Dove copiare i file

| File | Fonte | Destinazione sulla PS5 |
|---|---|---|
| `PPSA38500.xml` (patch GTA VI) | [Eizovoid/gta-vi-ps5-patches](https://github.com/Eizovoid/gta-vi-ps5-patches/releases) oppure `PPSA38500-XML.zip` di [ZiZc3/VI-Patch](https://github.com/ZiZc3/VI-Patch/releases) | `/data/user/patches/xml_prospero/PPSA38500.xml` |

Scegliere **un solo** zip, quello della versione del gioco installata (01.002.001 o 01.002.002), ed estrarre `PPSA38500.xml`.
Se esiste già un file con quel nome, farne prima una copia.

Le patch XML si attivano da **PS Patch System** (scheda PS5 > Grand Theft Auto VI). Poi chiudere e riavviare il gioco.

## 3. Payload che vanno caricati prima del gioco
`vi-patch` e `lpz-framegen` sono payload: si avviano da Payload Manager prima di aprire GTA VI.
