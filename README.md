# akai-kfit96

Controllo del braccialetto **Akai K-FIT96** da Linux via Bluetooth LE, senza l'app ufficiale.
Dentro è un braccialetto TJD (Shenzhen Teng Jin Da) col protocollo **Lefun**, lo stesso del
`Fit-Here` documentato in `../id115plus/devices/Fit-Here/`.

## Dispositivo

| Campo | Valore |
|---|---|
| Nome BLE | `K-FIT96` |
| MAC | `EC:79:A5:31:53:0D` (public; abbinato e fidato su `hci0` il 2026-12-22) |
| Manufacturer data | chiave `0x79EC`, `a5 31 53 0d 54 4a 44 52` = resto del MAC + `TJDR` |
| Firmware (cmd `0x00`) | tipo `O19 `, vendor `TJDP`, hardware 1.1, software 8.2, support code `27ff`, dev type `1bf0` |
| Device Information | modello/seriale `000-100`, firmware `001.0A`, hardware `001.01`, software `001.0B`, produttore `TJD-Lab` |
| PnP ID (`2A50`) | `02 093a 0a05 0002` (vendor USB `0x093A`) |
| Chip | **OnMicro OM6621DQ** (`devIcMseries ONM`, `devIcMcode 6621DQ`, dal server TJD) |
| OTA | servizio `FE59` con caratteristiche Nordic Secure DFU (`8ec90001`/`8ec90002`), implementato dall'SDK OnMicro |
| Schermo (cmd `0x39`) | `01 0050 00a0 0019`: tipo 1, 80×160, push max 25 → series code `type1-dpi80x160-size25` |
| Altri servizi | `180F` batteria, `1812` HID, `FEE7` (WeChat), `E7FE` |
| devId (cmd `0x57`) | `3e 80` = **16000**: id del modello per il server OTA |
| App ufficiale | **Lefun Health** 2.9.7 (`com.tjd.tjdmainS2`), APK in `files/apk/` (non versionato, 173 MB) |
| QR sul display | `http://dw.ss-tjd.com/download/en4.html` (foto in `files/original-qr-code-app.jpeg`) |

## Tabella GATT (letta il 2026-12-22)

Con `HCI=hci0 ../phyplus/tools/gattdump.py EC:79:A5:31:53:0D`, da abbinato. BlueZ non mostra
`1812` (HID, preso dal suo plugin input) né `E7FE`.

| Servizio | Caratteristica | Proprietà | Valore / descrizione |
|---|---|---|---|
| `180A` | `2A24` `2A25` `2A26` `2A27` `2A28` `2A29` `2A50` | read | `000-100`, `000-100`, `001.0A`, `001.01`, `001.0B`, `TJD-Lab`, PnP `02 3a09 050a 0200` |
| `180F` | `2A19` | read, notify | batteria (`5a` = 90 %) |
| `18D0` | `2D01` | read, write-no-rsp | comandi Lefun; descrittore utente `V123` |
| | `2D00` | read, notify | risposte Lefun; descrittore utente `Hello 124` |
| `FE59` | `8ec90001-f315-4f60-9fb8-838830daea50` | write, notify | controllo DFU |
| | `8ec90002-f315-4f60-9fb8-838830daea50` | write-no-rsp | dati DFU |
| | `00000003-0000-1000-8000-00805f9b34fb` | read, write, notify | `Version1.0` |
| `FEE7` | `FEA1` | read, notify, indicate | 10 byte a zero (WeChat, passi) |
| | `FEA2` | read, write, indicate | 4 byte a zero |
| | `FEC9` | read | MAC al contrario: `0d 53 31 a5 79 ec` |

Nel servizio `FE59` c'è una terza caratteristica, non standard Nordic, con UUID a 16 bit
`0003` che risponde `Version1.0`: probabilmente la versione del protocollo OTA di OnMicro.
Nessuna scrittura è stata fatta su `FE59`.

Il 2026-12-22 alle 21:17 l'ora del braccialetto era `2000-01-01 00:14`: si era riavviato da
circa un quarto d'ora (batteria all'82 %), perdendo l'ora impostata il 2026-12-10.

## Uso rapido

```shell
./kfit96 info                    # firmware, batteria, ora, profilo, impostazioni
./kfit96 battery                 # batteria in %
./kfit96 time                    # ora del braccialetto, accanto a quella del pc
./kfit96 settime                 # imposta l'orologio all'ora locale
./kfit96 alarms                  # mostra le 5 sveglie
./kfit96 alarms load             # programma le sveglie da alarms.txt (max 5 orari)
./kfit96 alarms clear            # spegne tutte le sveglie
./kfit96 alarm 0 07:30 MON-FRI   # una sveglia (slot 0-4); giorni: SAT,SUN, all, once
./kfit96 alarm 0 off             # spegne (o riaccende con on) una sveglia
./kfit96 profile gender=male age=40 height=178 weight=75
./kfit96 goal 8000               # obiettivo passi
./kfit96 format 24 km            # formato ora 12|24 e unità km|mi
./kfit96 lift on                 # alza il polso per accendere lo schermo
./kfit96 sedentary on 45         # promemoria sedentarietà ogni 45 minuti
./kfit96 hydration on 90         # promemoria per bere ogni 90 minuti
./kfit96 antilost off            # avviso di disconnessione
./kfit96 find                    # fa vibrare il braccialetto
./kfit96 notify ciao             # notifica SMS
./kfit96 notify -t whatsapp ciao # altri tipi: wechat qq facebook twitter linkedin line kakaotalk
./kfit96 call "Mamma"            # chiamata in arrivo
./kfit96 camera on               # scatto remoto (gli scatti si vedono con live)
./kfit96 steps all               # passi, distanza, calorie degli ultimi 7 giorni
./kfit96 activity 1              # dettaglio attività di ieri
./kfit96 sleep                   # sonno di oggi, con le fasi
./kfit96 measure hr              # misura il battito adesso (anche spo2, bp)
./kfit96 history hr              # storico delle misure
./kfit96 live 0                  # eventi dal braccialetto fino a Ctrl+C
./kfit96 raw 0400                # comando grezzo: primo byte = comando
./dfu-select                     # select in sola lettura sul DFU (FE59): max, offset, CRC
./om6621-isp sync                # ISP della ROM via UART, solo lettura (braccialetto aperto)
```

Variabili d'ambiente: `MAC` (default `EC:79:A5:31:53:0D`), `TIMEOUT` in secondi (default 3),
`DEBUG=1` per vedere i frame in esadecimale.

Lo script parla con BlueZ via D-Bus (dipendenze: `python3-dbus`, `python3-gi`), trova da solo
l'adattatore su cui è il braccialetto e si connette se serve. Il braccialetto deve essere già
abbinato.

## Protocollo Lefun

Servizio `18D0`: si scrive su `2D01` (write without response) e le risposte arrivano come
notifiche su `2D00`.

```
richiesta  AB  len  cmd  parametri…  crc
risposta   5A  len  cmd  parametri…  crc
```

`len` è la lunghezza dell'intero frame (crc compreso), massimo 20 byte. Il `crc` è un
CRC-8/MAXIM (polinomio riflesso `0x8C`, valore iniziale 0) su tutti i byte che lo precedono.
Molti comandi hanno come primo parametro l'operazione: `00` = leggi, `01` = scrivi; la risposta a
una scrittura è `01 01` se accettata. I numeri su più byte sono big endian, gli anni sono
`anno - 2000`.

| Cmd | Nome | Richiesta | Risposta |
|---|---|---|---|
| `00` | firmware | — | support code (LE), dev type, tipo (4 ASCII), hw, sw, vendor (4 ASCII) |
| `01` | bonding | — | stato |
| `02` | impostazioni | `op [option1 ampm unità]` | `00 option1 ampm unità`; ampm 0 = 24h, unità 0 = km |
| `03` | batteria | — | percentuale |
| `04` | ora | `op [aa mm gg hh mm ss]` | `00 aa mm gg hh mm ss` |
| `05` | sveglia | `00` / `01 slot on ripetizioni durata giorni hh mm` | in lettura 5 risposte, una per slot |
| `06` | profilo | `op [sesso cm kg età]` | sesso 1 = maschio |
| `07` | pagine UI | `op [maschera16]` | |
| `08` | funzioni | `op [maschera16]` | bit 0 alza polso, 1 sedentarietà, 2 idratazione, 3 camera, 5 anti-smarrimento |
| `09` | trova braccialetto | — | `01` |
| `0A` | trova telefono | (dal braccialetto) | |
| `0B` | intervallo sedentarietà | `op [minuti]` | |
| `0C` | intervallo idratazione | `op [minuti]` | |
| `0D` | camera remota | `on` | `01` |
| `0E` | scatto | (dal braccialetto) | |
| `0F` | avvia misura PPG | tipo (`01` battito, `02` pressione, `04` SpO2) | tipo, esito |
| `10` | risultato PPG | (dal braccialetto) | tipo, valore (pressione: 2 byte) |
| `11` | storico PPG | tipo | un record per risposta: tipo tot cur data ora valore |
| `12` | passi del giorno | giorni fa (0-6) | giorni aa mm gg passi(4) metri(4) calorie(4) |
| `13` | attività del giorno | giorni fa | un record per risposta: tot cur data hh mm passi(2) metri(2) cal(2) |
| `14` | durata sonno | giorni fa | giorni aa mm gg minuti(2) |
| `15` | fasi del sonno | giorni fa | tot(2) cur(2) data hh mm tipo (1 sveglio, 2 leggero, 3 profondo) |
| `17` | notifica | tipo pezzi pezzo [tipo esteso] testo UTF-8 | a pezzi di 13 byte (12 col tipo esteso) |
| `21` | lingua | codice | `01` |
| `22` | sconosciuto | `op [16 bit]` | letto `1fff` |
| `25` | obiettivo passi | `op [32 bit]` | letto `10000` |
| `27` | musica | (dal braccialetto) | 1 play/pausa, 2 avanti, 3 indietro |
| `2A` | meteo | | non ancora usato |
| `57` | id univoco | `00` | 2 byte big endian: il `devId` del modello (16000) |

Riferimento per la decodifica: il driver Lefun di Gadgetbridge
(`app/src/main/java/nodomain/freeyourgadget/gadgetbridge/devices/lefun/`). Tutti i comandi di
lettura dell'elenco sono stati verificati su questo braccialetto il 2026-12-10, come la scrittura
di ora e sveglie.

### Stato al 2026-12-10

- Al primo collegamento l'orologio segnava `2000-01-01 16:17`: impostato con `settime`.
- Profilo di fabbrica: maschio, 170 cm, 60 kg, 18 anni; obiettivo 10000 passi; 5 sveglie vuote.
- Funzioni `0x0028` (camera e anti-smarrimento accesi), pagine UI `0x00ff`.

## App ufficiale e firmware

APK scaricato dal CDN TJD:
`https://cdn-overseas.sz-tjd.com/pro/apk/Lefun_Google_AD_v2.9.7_2026062519_2026-06-25_1958.apk`
(sha256 `996fc2c335b267ef49e96546146da7856d25e17b9abbf82e98d8c36d5a069dc8`), trovato nel bundle
JS della pagina `https://h5-overseas.sz-tjd.com/download/en`, dove porta il QR del braccialetto.
Decompilato con jadx 1.5.7 in `tmp/jadx/` (non versionato). L'SDK del protocollo è in
`com/tjd/lefun/sdk/` (comandi in `ble/BleWatchServiceImpl.java`, parser in
`device/work/analyzer/`): copre molti più comandi di Gadgetbridge.

L'APK **non contiene firmware**. L'app li chiede al server:

```
POST https://app-overseas.sz-tjd.com/overseas/api/app/device/manage/getOtaInfo
     (Cina: https://app.ss-tjd.com/...)
Content-Type: application/json
Authorization: <token di login>
App-Type: lefun_health   Platform-Source: android   Server-Version: 2.8.0   App-Version: 2.9.7

{"devId": 16000, "softwareVersion": "8.2"}
```

La risposta (`OtaInfoData`) ha `upPath`/`upFileName`/`upFileSize` (il firmware), `uiPath`/
`uiFileName` (risorse grafiche), `softwareVersion`, `otaSoftwareVersionMin`/`Max`, `vendorCode`.
Senza token il server risponde `{"code":11015,"msg":"未登录"}` (non autenticato), e non c'è un
login ospite: serve un account Lefun (`api/app/cuser/authcenter/user/login/password` o
`.../login/verification`).

### Tentativo del 2026-12-10

Con un account Lefun (login con codice email: `verification/code/get` con
`verificationType "2"`, poi `user/login/verification` con `loginTripartiteType "02"`,
`loginType "2"`) il token si ottiene in `data.tokenVo.token` e va passato così com'è in
`Authorization`. Lo script `./lefun-ota --code` fa tutto questo.

`getOtaInfo` sul server overseas risponde `200 获取ota升级信息` ma con tutti i campi `null` per
`devId 16000`, qualunque `softwareVersion` (assente, vuota, `0.0`, `1.0`, `8.0`–`8.2`): per
questo modello il server non pubblica firmware, almeno finché il braccialetto non è associato
all'account. Il server cinese (`app.ss-tjd.com`) non accetta il token overseas (`401`).
L'OTA passa da `com/tjd/lefun/sdk/device/work/nordicsemi/DfuOTAImpl.java`, con lo stesso
`getOtaInfo` (vedi "Protocollo OTA" più sotto).

Il 2026-12-10 il braccialetto è stato associato all'account con
`POST api/app/device/manage/bindingDevice`:

```json
{"devId": "16000", "devName": "K-FIT96", "firmwareVersion": "8.2", "hardwareVersion": "1.1",
 "macAddr": "EC:79:A5:31:53:0D", "btName": null,
 "internalNumberAscii": "4F313920", "internalNumberString": "O19 ",
 "vendorNumberAscii": "544A4450", "vendorNumberString": "TJDP",
 "vendorType": "1", "seriesCode": "type1-dpi80x160-size25"}
```

Risposta `绑定设备成功` con la scheda del modello: `companyId 105`, `devIcMseries ONM`,
`devIcMcode 6621DQ`, schermo `LCD-TFT` 80x160, `seriesCode type1-dpi80x160-size36`, elenco
`supports` e `messagesCode`. Anche da associato, `getOtaInfo` resta vuoto per qualsiasi versione:
**TJD non pubblica firmware per il K-FIT96** (devId 16000) sul server overseas. Per avere il
firmware originale resta il dump dal chip (SWD sull'OM6621) o la cattura di un'OTA, se mai
comparirà.

## Protocollo OTA (studiato il 2026-12-22, solo lettura del codice)

Fonte: Lefun Health 2.9.7 decompilato di nuovo con jadx 1.5.7 in `tmp/jadx/` (APK riscaricato
dal CDN, stesso sha256). Confronto con l'"OM Toolbox" di OnMicro incluso in FitPro 2.10.10
(`../lt716/files/apk/fitpro-2.10.10.apk.jadx/sources/com/onmicro/omtoolbox/`).

**Scelta della piattaforma.** `OTAHelper.start` (non decompilato da jadx normale: serve
`--show-bad-code`) guarda `devIcPlatform`: per `ONM` scrive nel log "昂瑞威 戒指项目 OTA" (OnMicro,
progetto anello) e chiama `otaJz` → `DfuOTAImpl.start`. Prima non manda nessun comando Lefun:
il DFU parte subito sul servizio `FE59`.

**È il Nordic Secure DFU standard.** `DfuOTAImpl` usa la libreria ufficiale
`no.nordicsemi.android.dfu` 2.7.0, senza modifiche, con:
`setZip(file)`, `setKeepBond(true)`, `setForceDfu(false)`, notifiche di ricezione ogni 12 pacchetti,
`setPrepareDataObjectDelay(400)`, `setCurrentMtu(512)`,
`setUnsafeExperimentalButtonlessServiceInSecureDfuEnabled(true)`.
Il pacchetto è quindi uno `.zip` nel formato `nrfutil` (`manifest.json`, init packet `.dat`,
immagine `.bin`). La sequenza sulla control point `8ec90001` (risposte `60 <op> <esito>` in notifica),
dati su `8ec90002`:

| Passo | Control point | Note |
|---|---|---|
| attiva notifiche ricezione | `02 0c 00` | ogni 12 pacchetti |
| init packet | `06 01` select, `01 01 <size u32>` create, `.dat` sul packet, `03` CRC, `04` execute | |
| firmware, per oggetto | `06 02` select, `01 02 <size u32>` create, dati, `03` CRC, `04` execute | oggetti grandi quanto il max della select |

Il braccialetto espone **già nell'app** control point e packet (`8ec90001`/`8ec90002`), non la
caratteristica buttonless `8ec90003`: la libreria vede un target DFU pronto e non chiede un riavvio
in bootloader. Ne segue (dedotto, non verificato) che il DFU è gestito dal firmware applicativo
stesso, oppure che l'app lo inoltra a un bootloader residente: **non sappiamo se un'immagine che non
si avvia lascia ancora un DFU funzionante**.

**Cosa non si sa dal client.** La libreria inoltra `.dat` e `.bin` così come sono: se il
braccialetto verifichi una firma nell'init packet (come il bootloader Nordic con chiave) o solo il
CRC si vede soltanto dal firmware o da un pacchetto vero. Nessun pacchetto disponibile: TJD risponde
vuoto per `devId 16000`, e il server di OnMicro (`www.onmicroapp.com.cn`, `get_firmware_infos?chipModel=6621D`)
non esiste più (il nome non si risolve). La terza caratteristica di `FE59`, `0003` (`Version1.0`),
non è usata né da Lefun né dall'OM Toolbox.

**L'altro protocollo OnMicro.** L'OM Toolbox ha anche un DFU proprietario per l'OM6620
(`dfu6620/Dfu6620Manager.java`): servizio `1234` con `ff01`–`ff04`, più un servizio ISP
`6e40ff01-b5a3-f393-e0a9-e50e24dcca9e`, e pacchetti con file `app_`, `cfg_`/`config_`,
`patch_`, `user_` `.bin`. Questo braccialetto non espone nessuno dei due servizi.

### Select in sola lettura (2026-12-22)

`./dfu-select` attiva le notifiche sulla control point e manda solo `06 01` e `06 02` (nel Secure
DFU la select non cambia stato); non può mandare altro. Risposta, identica per i due oggetti:

```
60 06 01  00 00 00 10  00 00 00 00  00 00 00 00
```

- esito `01` = success: il DFU nell'app risponde come un target Secure DFU;
- dimensione massima `00 00 00 10`: letta little-endian, come fa la libreria Nordic, sono
  268.435.456 byte. Molto probabilmente è **4096 scritto big-endian** (il valore tipico degli
  oggetti dati Nordic). Con la lettura della libreria l'app manderebbe tutta l'immagine in un solo
  oggetto;
- offset 0 e CRC 0: nessun trasferimento interrotto;
- stesso massimo per init packet e firmware, mentre il bootloader Nordic li distingue (di solito
  256–512 e 4096): l'implementazione di OnMicro è semplificata.

Dopo le due select il braccialetto risponde normalmente ai comandi Lefun e l'ora è rimasta
quella impostata.

## Firmware e documenti OM6621 pubblici (ricerca del 2026-12-22)

Nessun firmware open source per OM6621 e nessun SDK OM6621 completo è pubblico: l'SDK OnMicro
è sotto NDA. Esistono però lavori su chip e prodotti simili, e una parte della documentazione.

### L'anello R13: stesso DFU, ma è un OM6626A

> **Correzione del 2026-12-22.** Le note di ringularity dicono OM6621P, ma l'intestazione del
> loro firmware 1.4.0 (scaricato dal server pubblico Manridy, `fw_id 9042`, zip sha256
> `d8b18d175d7635d27beb926293b29654c680f093792d93ae868db2ab4deff9d2`) ha a `+0x34` l'id
> **`0x6626A100`**: è un **OM6626A**, la generazione nuova, con l'app a `0x404000` come l'OM6626.
> Il caricatore Cuktech (OM6621P) ha invece `0x6621F100`. Il DFU su `FE59` è lo stesso, il chip no.

[kerv/ringularity](https://github.com/kerv/ringularity), solo nella storia git (file
`docs/R13_RING.md`, `docs/vendor/OM6621E_SDK_User_Guide.txt`, `lib/r13/r13_firmware.dart`,
rimossi nel commit `0f56553`). L'anello R13 (Manridy/ECTRI), descritto lì come OM6621P (vedi la correzione sopra), ha lo
**stesso DFU Nordic clonato su `FE59`/`8ec90001`**, e lo aggiornano con la libreria Nordic
come fa Lefun. Cosa riportano, verificato su un R13:

- immagini **non firmate e non cifrate**. L'init packet `.dat` è di 24 byte; decodificato
  sull'esempio della guida (`55 DF BF 01 03 00 00 00 00 00 01 00 00 00 F9 A7 00 E1 21 66 A0 5B 00 00`):

  | Byte | R13 | Significato |
  |---|---|---|
  | 0–3 | `55 DF BF 01` | magic |
  | 4–7 | `05 00 00 00` | versione DFU |
  | 8–9 | `00 00` | campo di controllo |
  | 10–11 | `01 00` | numero di immagini |
  | 12–13 | `00 00` | tipo: APP |
  | 14–15 | `4D 54` | CRC16 dell'immagine (probabilmente) |
  | 16–19 | `00 A1 26 66` | "versione" = id del chip `0x6626A100` |
  | 20–23 | `EC C1 03 00` | dimensione, `0x3C1EC` = 246.252 byte del `.bin` |

  Un secondo formato si vede nel pacchetto LH316 di FitPro (OM6626A, vedi sotto):
  `55 DF BF 01 05 00 00 00 00 00 01 00 5F 01 00 00 00 40 00 00 A4 3D 04 00`. Qui i byte 12–13
  valgono `5F 01` e i byte 16–19 sono l'**indirizzo di destinazione in flash** (`0x4000`, che
  corrisponde all'app a `0x404000`; una seconda immagine "BRIDGE" ha `0x4C000`). Il `.dat`
  può quindi dire dove scrivere, il che conta per un dumper che non deve toccare lo stock.

  Il DFU confronta la "versione" con la parola `+0x34` dell'app installata (vibe-pencil,
  `app_onmicro_dfu_user_check_handler`, `DFU_VERSION_NOT_MATCH`): per il K-FIT96 serve il suo id,
  forse `0x6621D?00`, da scoprire. Il CRC16 è da verificare (forse CRC16-XMODEM come l'MBR);
- il pacchetto è uno `.zip` con `manifest.json`, `firmware.dat` e `firmware.bin`, prodotto da
  `CreateFwTool.exe pack firmware.bin APP <versione> -o OmFw.zip` (strumento OnMicro);
- app collegata a `0x404000`, eseguita direttamente dalla flash: la parola 10 del vettore
  degli interrupt vale `0x46533252` (`R2SF`);
- un'OTA completa della 1.4.0 originale è andata a buon fine e l'anello si è riavviato.

Non hanno mai installato un firmware modificato: firma assente e recupero dopo un'OTA interrotta
sono dichiarati, non provati con un'immagine nostra.

### La guida SDK OM6621E V1.2

Copia pubblica del manuale ufficiale, in `files/vendor/OM6621E_SDK_User_Guide_V1.2.pdf`
(fuori da git; sha256 `eff56bd8656a7b9f3009dbf23079f77adc6a64b527e0ed08abb3e204e374b901`, da
`docs.gtai-tech.com`, citata da [stecik/senso-grid](https://github.com/stecik/senso-grid)).
Cosa dice:

- **ROM** a `0x00100000`–`0x00114000`: bootloader, stack BLE e driver della flash, non
  cancellabili;
- **flash interna** a `0x00400000` (non cachata a `0x50000000`): MBR nei primi 12 KB, poi
  l'app, l'area di configurazione (indirizzo BT, nome) e 4 KB di informazioni di sistema;
- **OTA**: il firmware nuovo va in un'**area di backup**, viene verificato, e solo al riavvio
  il bootloader in ROM lo copia nell'area dell'app. Finché il trasferimento non è completo e
  verificato l'app vecchia resta intatta. Una volta copiata, però, l'app vecchia non c'è più, e
  il DFU è nell'app (profilo `onmicro_dfu`): **se la nuova non si avvia, l'OTA non c'è più**;
- `CreateFwTool` firma solo con `-s <chiave privata>`; se il firmware originale abbia una
  chiave pubblica e la pretenda non si vede dall'esterno;
- **modalità ISP** nel bootloader in ROM: con il pin BOOT (GPIO4) basso al reset il chip
  accetta un'immagine via UART (o BLE) e la scrive in flash o in SRAM. È il recupero che non
  si può cancellare, ma richiede di aprire il braccialetto;
- **SWD**: si può bloccare via ISP; se non è stata protetta anche la flash in scrittura, si
  sblocca cancellando tutta la flash tranne la calibrazione;
- pagina 50, **D contro E**: l'OM6621D ha 24 KB di SRAM (contro 40), OTP al posto dell'EFUSE,
  una ROM più piccola e **la maggior parte dello stack BLE in flash**. Un firmware nostro per
  il D dovrebbe quindi includere lo stack dall'SDK.

Il datasheet OM6621Dx V1.3 (registri e GPIO della famiglia D) citato da senso-grid non si
scarica più dal mirror `rafavi.com` (risponde "Origin unavailable").

### Altri lavori sulla famiglia

- [akhilnarang/cuktech-app](https://github.com/akhilnarang/cuktech-app),
  `docs/firmware/findings-ota.md` e `findings-hw.md`: caricatore Xiaomi/Cuktech con
  **OM6621P**, analisi statica. Intestazione dell'immagine a `0x403000` con magic `R2SF` e chip
  id `0x6621F100`. Lì la firma ECDSA è nel codice DFU dell'app (Xiaomi), non nel boot, e il
  bootloader controlla probabilmente solo un CRC16. Lo SWD funziona con J-Link (SEGGER supporta
  OM662x da aprile 2026) e non si conosce un blocco della lettura per l'OM6621.
- [zxcirr/freeink](https://github.com/zxcirr/freeink) e altri, firmware custom per cartellini
  elettronici con **OM6626** (chip più recente): contengono un estratto dell'SDK OM6626 con
  GCC. È un'altra famiglia e i registri non sono garantiti uguali; utile come esempio di
  struttura SDK, linker script e flash a `0x400000`.
- [zhihong1469/vibe-pencil](https://github.com/zhihong1469/vibe-pencil): esempi per
  **HS6621** (vecchio nome) con Makefile GCC e il profilo DFU proprietario `onmicro_dfu`; l'SDK
  vero (`lib/`, `stack/`) non è incluso.
- [kagaimiq/huntersun](https://github.com/kagaimiq/huntersun): HS6620D, chip precedente
  (Cortex-M3), con un clone di Mi Band 80×160 di cui ha mappato i pin, e la modalità download
  della ROM via UART (`dlmode`).
- [SoCXin/OM6621](https://github.com/SoCXin/OM6621): solo una scheda con le caratteristiche.
- Il fork `onmicro/zephyr` dell'organizzazione OnMicro su GitHub è una copia normale di Zephyr;
  `OnMicro/OM6626_SDK`, citato da freeink, non esiste più.

### Ricerca dell'SDK OM6621D completo (2026-12-22)

Cercato su GitHub per nome del chip e per file e funzioni tipici dell'SDK (`onmicro_dfu.c`,
`onmicro_dfu_config.h`, `pmu_xtal32m_x2_startup`, `0x46533252`, `CreateFwTool`, `plf/hs6621`,
`OM6621_DFP`, `OMBleIspStudio`). **Non c'è.** Cosa si trova:

- solo SDK della generazione nuova: OM6626 in [zxcirr/freeink](https://github.com/zxcirr/freeink)
  (estratto) e [kelly558/demo9](https://github.com/kelly558/demo9), OM6627 completo con
  documentazione in [Liqiao12345/om6627-sdk](https://github.com/Liqiao12345/om6627-sdk). Hanno
  driver, registri e linker script propri (`hal/device/common/*_reg.h`, `OM_SDK`) e non nominano
  mai l'OM6621: non sono compatibili garantiti;
- dell'SDK HS6621/OM6621 solo gli esempi di
  [zhihong1469/vibe-pencil](https://github.com/zhihong1469/vibe-pencil), che rimandano a
  `lib/`, `stack/plf/hs6621/`, `hardware/` non inclusi;
- CANDY-HOUSE (serratura Sesame 5) aveva il firmware su OM6621 in
  `CANDY-HOUSE/SesameOS3_OM6621_2933`, citato in `biz.candyhouse.co` (`src/constants/cmdCode.js`):
  oggi il repository risponde 404, non compare tra le copie di GitHub né nella Wayback Machine
  (Software Heritage rifiuta l'accesso automatico);
- [OpenDisplay/Firmware_Unified](https://github.com/OpenDisplay/Firmware_Unified) ha
  `targets/onmicro-om6626/tools/om_isp.py`, un client libero per l'ISP OnMicro (quello di
  `OmBleIspStudio`), scritto per l'OM6626: da verificare se il protocollo ISP della ROM
  dell'OM6621 è lo stesso, perché sarebbe il recupero via UART col pin BOOT.

### `om_isp.py` e l'OM6621 (confronto del 2026-12-22, senza hardware)

`om_isp.py` di OpenDisplay (commit corrente di `targets/onmicro-om6626/tools/`) è stato confrontato
con il client della ROM dell'**HS6620D**, il predecessore dell'OM6621, ricostruito da
[kagaimiq/huntersun](https://github.com/kagaimiq/huntersun) (`hs6620d/dlmode/hsproto.py`,
`teshing.py`). L'OM6621 sta in mezzo ai due: se i due estremi coincidono, è molto probabile che
coincida anche lui. Non è stato provato su un OM6621: serve aprire il braccialetto.

**Uguale sui due chip (quindi probabile anche sull'OM6621):**

| | HS6620D (2017–2019) | OM6626 (`om_isp.py`) |
|---|---|---|
| risveglio | `DB DE`, pausa | `DB DE`, pausa |
| trama | `10 02` dati `10 03` XOR, `0x10` raddoppiato | identica |
| intestazione | 16 bit BE: lunghezza 11 bit, tipo 3 bit, contatore 2 bit | identica (`seq<<6 \| 0x10 \| len>>8` = tipo 2) |
| eco / sincronizzazione | `0x001` (tipo 0, cmd 01) → `00 01 01` | `00 01 01` |
| velocità | `0x003` + baud BE32 | `00 05 03` + baud BE32 |
| leggi registro | `0x20D` + `20` + indirizzo BE32 | `0x0D` + `20` + indirizzo BE32 |
| scrivi registro | `0x20E` + `20` + indirizzo + valore | `0x0E` + `20` + indirizzo + valore |
| pin BOOT / UART | GPIO4 (DL), TX GPIO5, RX GPIO6 (clone di Mi Band) | GPIO4, GPIO5, GPIO6 |

La guida OM6621E conferma GPIO4 come pin BOOT e l'ISP via UART, e il forum OnMicro offre
`OmBleIspStudio` anche per l'OM6621E: è lo strumento da cui OpenDisplay ha ricavato il protocollo.

**Diverso o non verificabile per l'OM6621D:**

- **watchdog**: `om_isp.py` scrive `0x6666` nel registro `0x400E00E8` (chiave del watchdog
  dell'OM6626) per non far chiudere la sessione dopo ~10 s. Sull'OM6621 a quell'indirizzo c'è
  la PMU (come sull'HS6620D) ma con registri ignoti: **questa scrittura non va fatta su un OM6621
  senza conoscerne la mappa**;
- **area app**: lo script vuole che la ROM metta la partizione a `0x4000` e sia lunga al massimo
  `0x51000`, flash da 1 MiB. Sull'OM6621 l'intestazione dell'app è a `0x403000` (MBR di 12 KB)
  in cuktech e vibe-pencil, a `0x404000` nell'R13; l'OM6621E del manuale ha 512 KB. Lo script
  si fermerebbe con un errore dopo aver dichiarato la partizione;
- **voce MBR**: legge la voce dell'app a `0x1000 + 0x17E` con CRC16-XMODEM. Il tipo `0x60` per
  l'app coincide con quanto visto sul caricatore OM6621P (cuktech), la posizione no è verificata;
- **`info`** manda `01 00` + 6.000.000 BE32 + 4 zeri: significato del parametro ignoto sull'OM6621.

**In pratica**: per un OM6621 aperto con UART su GPIO5/6 e GPIO4 a massa, la parte sicura da
provare per prima è solo sincronizzazione ed eco (`00 01 01`) e la lettura di un registro noto
(`0x0D`), con un client derivato da questo che **non** tocca il watchdog e non scrive. Poi la
lettura della flash (`0x02`) per il dump completo, prima di ogni scrittura. `om_isp.py selftest`
passa (8 prove, senza porta seriale).

### `om6621-isp`: client ISP in sola lettura

Scritto da zero (questo repository è MIT, `om_isp.py` è GPL-3.0) sul protocollo comune
descritto sopra. Mai provato su un OM6621.

Collegamenti, con il braccialetto aperto: GPIO4 (BOOT) a massa all'accensione, UART del chip
su GPIO5 (TX) e GPIO6 (RX) incrociati con l'adattatore, livelli a 3,3 V, massa in comune.
I pad di questi pin sul circuito del K-FIT96 sono ancora da trovare.

```shell
./om6621-isp --port /dev/ttyUSB0 sync                 # risveglio, eco, 921600 baud
./om6621-isp --slow sync                              # resta a 115200
./om6621-isp reg 0x40000000 0x400E0000                # registri a 32 bit (indirizzi del bus)
./om6621-isp read 0x0 0x1000 mbr.bin                  # un pezzo della flash
./om6621-isp dump files/firmware/kfit96-flash.bin     # 512 KB, due passate (--base, --size)
./om6621-isp selftest                                 # 8 prove con una ROM simulata
```

- **Sola lettura per costruzione**: ogni trama passa da `allowed()` prima della porta, e solo
  quattro sono ammesse: eco `00 01 01`, cambio velocità `00 05 03` (solo 115200 o 921600),
  lettura registro `0D 20 <ind>` e lettura flash `02 <ind> <len ≤ 0x400>`. Scrittura (`03`),
  partizione (`0C`), scrittura registri (`0E`), info (`01`, parametro non capito su questo chip)
  e i comandi di cancellazione, blocco SWD, protezione e cifratura vengono rifiutati; il selftest
  lo verifica, e verifica che dopo un dump sulla linea siano passate solo trame ammesse.
- **Watchdog non fermato** (sarebbe una scrittura): se la ROM chiude la sessione, la lettura in
  corso va in timeout, lo script risincronizza e riprende dallo stesso blocco (fino a 8 volte
  per blocco).
- **Dump**: due passate complete; i blocchi diversi si rileggono finché due letture
  coincidono. Non sovrascrive un file esistente e scrive accanto lo `.sha256`.
- **Da verificare al primo collegamento**: se gli indirizzi di `read` sono offset nella flash
  (come sull'OM6626, dove `0x1000` è l'MBR) o indirizzi del bus (`0x400000`), e la dimensione
  della flash dell'OM6621DQ (512 KB se è come l'OM6621E). Partire con `read 0x0 0x1000`.
- DTR e RTS restano bassi all'apertura della porta: su alcuni adattatori sono collegati a reset
  o BOOT.

## Dump senza aprire il braccialetto: le strategie del Fit-Here e dell'LT716 sull'OM6621

Sul Fit-Here (`../phyplus`) e sull'LT716 (`../lt716`) il dump è stato fatto tutto via OTA, con
tre ingredienti. Ecco come stanno sull'OM6621D (2026-12-22, da documenti, non provato):

| Ingrediente | Fit-Here / LT716 | OM6621D |
|---|---|---|
| **Aggiornatore che sopravvive** | `PPlusOTA` / aggiornatore a `0x20000`, separati dall'app | Il DFU è **nell'app** (profilo `onmicro_dfu`): un'app nostra deve riesporlo, o non si torna indietro. C'è però la **ROM**: la guida dice che il bootloader in ROM riceve applicazioni "via UART/BLE" ed entra in modalità di scrittura quando non trova un'app valida. Se l'ISP via BLE esiste davvero sull'OM6621D, è un aggiornatore non cancellabile; non è documentato come raggiungerlo senza il pin BOOT |
| **Dumper che non sovrascrive lo stock** | dumper in SRAM a `0x1c000`, lontano dal codice XIP dello stock | L'OTA scrive nell'area di backup, poi la ROM copia l'immagine all'**indirizzo di caricamento della sua intestazione** (`+0x24`, `0x404000` nell'R13, `0x403000` nel Cuktech). Un dumper con indirizzo di caricamento in una zona libera, sopra l'app stock, lascerebbe lo stock intatto, come sul Fit-Here. Da verificare che la ROM accetti un indirizzo diverso |
| **Trasporto dei dati** | beacon col link layer della ROM, senza host BLE | Sull'OM6621D **lo stack BLE è quasi tutto in flash**, non in ROM: un beacon richiede il codice del link layer, che senza l'SDK non abbiamo. Alternative: lo schermo (servono i pin), oppure l'ISP della ROM via BLE se c'è |

Cosa manca, in ordine:

1. **L'id del chip** da mettere nel `.dat`, se il DFU lo confronta come in vibe-pencil: il K-FIT96
   rifiuterebbe un'immagine con l'id sbagliato (`DFU_VERSION_NOT_MATCH`), senza danni.
2. **Il codice BLE per l'OM6621D**: l'SDK, oppure un firmware OM6621D pubblico da cui capire lo
   stack. Senza, un dumper non può trasmettere.
3. **L'indirizzo dell'app stock e le zone libere**, per scegliere l'indirizzo del dumper.
4. Come **tornare allo stock** dopo il dump: il dumper dovrebbe ripristinare la voce dell'MBR
   dell'app originale (una scrittura in flash), o riesporre il DFU per un'altra OTA.

Finché mancano 1 e 2, la via sicura resta aprirlo per l'ISP via UART (`om6621-isp`).

### Dump senza radio: idee scartate (2026-12-22)

- **Nome o advertising che cambia con i byte della flash**: serve lo stack BLE, che
  sull'OM6621D sta nella flash dello stock. Stesso blocco di qualsiasi canale radio.
- **Schermo filmato dal telefono**: scartato. Servono i pin e il controller del display, che
  non conosciamo, e un tentativo sbagliato lascia il braccialetto senza Bluetooth.
- **Retroilluminazione o vibro**: decine di bit al secondo, troppo lento per 512 KB.

### Prossimo passo: un secondo K-FIT96 da aprire

Questo braccialetto resta chiuso. Se ne compra un secondo, si apre e si legge via UART con
`om6621-isp` (solo lettura). Il firmware è lo stesso, quindi dal dump si ricavano:

- lo stack BLE e i suoi indirizzi, per un firmware nostro che mantenga Bluetooth e DFU;
- il DFU dello stock: identificativo del chip nel `.dat`, formato accettato, area di backup;
- l'MBR e le zone libere della flash;
- i pin di display, touch, vibro, batteria e sensore di battito (dal codice dello stock e
  guardando la scheda aperta).

Con queste informazioni l'immagine per il braccialetto chiuso si carica via OTA. Il dump dello
stock serve anche a ripristinarlo, se qualcosa va storto. Prima di comprarlo, controllare che
sia proprio un K-FIT96 con OM6621DQ (nome BLE, `devIcMcode 6621DQ`, firmware `8.2`).

Alternative: l'SDK OM6621D da chiedere a OnMicro, oppure un firmware TJD che compaia sul server
(`./lefun-ota`).

### Ricerca di un firmware OM6621D pubblico (2026-12-22): nessuno trovato

| Fonte | Cosa c'è | OM6621? |
|---|---|---|
| GitHub (`OmFw`, `0x6621D`, `6621E100`, `55DFBF01`) | solo rumore e l'SDK OM6627 | no |
| Web (`"OM6621D" firmware`) | pagine prodotto, forum OnMicro, blog CSDN sul bootloader | no |
| Manridy, `open.manridy.top/index.php/api//Goods/firmwareQuery` (senza login; `fw_id` `"0"` restituisce un elenco di ~200 modelli) | 84 pacchetti scaricati: 15 OnMicro, tutti **OM6626A** (`0x6626A100`, app a `0x404000`); gli altri Nordic, SYD8811/8821, JieLi, HB220/HB260 | no |
| FitPro, `tomato.gulaike.com/api/v1/config/app/upgrade?name=` (token fisso dell'APK) | si interroga solo per nome: su 33 nomi provati rispondono `T500` (non OnMicro), `716`, `LT716` (Telink), `LH716` e `LH316` (**OM6626A**, `ver.json` `"platform": "OM3526"`) | no |
| TJD/Lefun (`getOtaInfo`, login del 2026-12-22) | `getAll` restituisce solo 23 codici produttore (`544A4450` = `TJDP`…); `getDeviceConfiguration` non dice il chip. `getOtaInfo` con versione `0.0`: vuoto per tutti i `devId` da 15900 a 16099 e per uno ogni 100 da 0 a 39900 | no |

I chip OnMicro nei prodotti con aggiornamenti pubblici sono ormai OM6626. Un firmware OM6621D
dovrebbe venire da un prodotto più vecchio, 2020–2023.

L'SDK OM6621 resta da chiedere a OnMicro o a un distributore (forum `bbs.onmicro.com.cn`, area
OM6621D, con registrazione).

### Cosa cambia per noi

- L'OTA con un'immagine nostra è **plausibile senza firma** (come sull'R13, che però è un
  OM6626A), ma va provato.
- Il rischio è lo stesso dell'LT716: **il firmware originale si perde** alla prima OTA nostra
  (nessun dump, TJD non lo pubblica). Una volta installata, se la nostra immagine non si avvia
  o non riespone il DFU su `FE59`, si recupera solo aprendo il braccialetto (ISP con GPIO4 o SWD).
- Per un firmware MorseOS servono l'SDK OM6621D (sotto NDA) o un firmware scritto da zero sui
  registri, senza stack BLE: un "microfirmware" senza Bluetooth che mostri e riporti all'OTA non
  è possibile, perché sul D l'OTA è nell'app.
