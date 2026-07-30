# Fase B — Mappa dei punti d'aggancio (TimeLock in nds-bootstrap)

Studio del codice per l'integrazione TimeLock. Target primario: **DSiWare** (cardenginei/…_dsiware);
gli stessi pattern valgono per DS/NTR (cardengine/arm7) e DSi-enhanced (cardenginei/arm7) — vedi
"Superficie completa".

## Varianti cardengine
- `retail/cardengine/` — giochi DS (modalità NTR).
- `retail/cardenginei/arm7`,`arm9` — giochi DSi-enhanced.
- `retail/cardenginei/arm7_dsiware`,`arm9_dsiware` — **DSiWare** (target primario).
- `retail/cardenginei/arm9_igm/` — codice ARM9 dell'in-game menu (rendering), condiviso.

## Trigger (dove innescare il lock) — ARM7
- `myIrqHandlerVBlank()` in `cardenginei/arm7_dsiware/source/cardengine.c:663`. Gira a ogni VBlank,
  in un `while(1)`; mentre gira, il gioco è fermo (freeze). Contiene già un contatore a frame
  (`languageTimer++`, 60 frame ≈ 1s, riga 689).
- Check apertura IGM a riga 724: hotkey **oppure** flag `sharedAddr[5] == 0x4C4D4749 /* IGML */`.
  Chiama `bakData(); inGameMenu(); restoreBakData();` (725-727).
- **Piano:** aggiungere qui un check "se consumo ≥ limite → entra in IGM in modalità LOCKED".

## Time source — ARM7
- `rtcGetTimeAndDate((uint8*)&dstime)` con struct `RTCtime` (già usato in
  `cardenginei/arm7_dsiware/source/inGameMenu.c:115-116`, e driver in
  `.../source/libnds/clock.c`). Dà ore/min/sec reali → calcolo robusto dei minuti di sessione.
- Fallback/secondario: conteggio frame (pattern `languageTimer`).

## Iniezione della config — ARM9 bootloader
- I parametri del cardengine (es. `igmHotkey`) sono campi dell'header:
  `retail/common/include/cardengine_header_arm7.h` (struct) + `.../card_engine_header.s` (dati).
- Popolati dal bootloader ARM9 in `retail/arm9/source/conf_sd.cpp` (es. `ce7->igmHotkey = conf->hotkey;`
  riga 642). Questo contesto **ha accesso SD** (legge gioco e settaggi).
- **Piano:** aggiungere campi TimeLock all'header (enabled, minutes, pin[4], elapsedMinutes),
  leggere `/luma/timelock_config.bin` (12 byte, offset noti) in conf_sd.cpp e popolarli.

## Rendering lock/PIN — ARM9
- `cardenginei/arm9_igm/source/inGameMenu.c` (`u32 inGameMenu(...)`, ~riga 852): è il menu
  renderizzato. Guardia/entry via `card_engine_header.s:56 bl inGameMenu`.
- **Piano:** aggiungere una modalità "LOCKED": schermata PIN (4 cifre, tasti DS), loop finché PIN
  errato; PIN corretto → segnala all'ARM7 di resettare elapsed e uscire (resume).

## Guardie note
- `valueBits & igmAccessible` (BIT(9)) e `!wifiIrq` gattano l'apertura IGM (impostati in
  `bootloaderi/source/arm7/hook_arm7.c`). Il trigger LOCKED deve funzionare a prescindere: valutare
  un percorso dedicato (es. flag tipo `sharedAddr[5]`) o forzare `igmAccessible`.

## Persistenza (da approfondire in implementazione)
- Scrittura elapsed su SD durante/dopo il gioco: nds-bootstrap scrive i salvataggi (.sav/.pub/.prv);
  esiste un percorso SD-write, ma va individuato quello sicuro (probabile: async save engine o
  ritorno al bootloader all'uscita). Rischio principale segnalato nello spec.

## Superficie completa (per coprire DS + DSiWare)
Stesso pattern (trigger in myIrqHandlerVBlank + config header + IGM locked) va replicato in:
- `cardengine/arm7` (DS/NTR) — check IGM a `cardengine.c:356`, chiamata a `364`.
- `cardenginei/arm7` (DSi-enhanced) — check IGM a `cardengine.c:1917`, chiamata a `1923`.
- `cardenginei/arm7_dsiware` (DSiWare) — check IGM a `cardengine.c:724`, chiamata a `726`.
Iniziare da DSiWare, poi estendere.

---

## Fase C — esito parziale (checkpoint 30 lug 2026)

**PROVATO su hardware (2DS):**
- C.1: contatore a frame in `myIrqHandlerVBlank` (arm7_dsiware/cardengine.c) apre l'IGM da solo → timer+trigger+freeze funzionano.
- C.2a: stesso ma con **RTC reale** (`rtcGetTimeAndDate`, `<nds/arm7/clock.h>`, letto ~1/sec) → dopo ~1 min reale l'IGM si apre. Timing a orologio ok.
- Modifiche attuali (TEMP, hardcoded ~1 min, solo arm7_dsiware): include clock.h + globali tlFrameCtr/tlStarted/tlStartSecs/tlTriggered + blocco RTC prima del check hotkey.

## Fase C.2b — come iniettare la config (da fare, con attenzione agli offset)

Flusso confermato: `conf_sd.cpp` (ARM9) riempie il **buffered location** (CARDENGINEI_ARM7_BUFFERED_LOCATION 0x027B2000) con l'header del cardengine via la struct `cardengineArm7` (es. `ce7->igmHotkey = conf->hotkey;` conf_sd.cpp:645-647). Il bootloader (`bootloaderi/main.arm7.c:1964-1968`) legge `ce7Location = *(u32*)BUFFERED` e fa `tonccpy(ce7Location, BUFFERED, 0x8400)` → copia header+codice alla runtime location (per DSiWare = CARDENGINEI_ARM7_DSIWARE_LOCATION 0x03037C00 / ...3 0x03807400).

Header layout in assembly: `retail/cardenginei/arm7_dsiware/source/card_engine_header.s` — campi etichettati (ce7…romMapLines, righe 50-133) POI `card_engine_start:` (codice). `igmHotkey` è un `.hword` a riga 117. La struct C corrispondente è `cardengineArm7` in `retail/common/include/cardengine_header_arm7.h` (attenzione: definizione condizionata da #ifdef, ci sono due `cardengineArm7`).

**RISCHIO CHIAVE:** `conf_sd.cpp` scrive alla struct-offset a prescindere da quale variante cardengine sia nel buffer (DS, DSi, DSiWare, dsiware3). Quindi il nuovo campo va aggiunto **allo stesso offset** nella struct C E in **tutte** le `card_engine_header.s` che condividono quella struct, altrimenti si corrompe un'altra variante. Prima di implementare: confrontare i layout header delle varianti e verificare che condividano il prefisso fino al punto d'append.

**Piano C.2b:**
1. Verificare consistenza layout header tra le varianti cardengine (diff dei .s).
2. Appendere campi TimeLock (u8 tlEnabled, u16 tlMinutes, u16 tlElapsed, char tlPin[4]) a fine header in TUTTE le .s coinvolte E nella struct `cardengineArm7`, stesso ordine/offset.
3. In `conf_sd.cpp`: `fopen("...","rb")` di `/luma/timelock_config.bin` (path SD: verificare il prefisso usato per SD, non "nitro:"), leggere 12 byte agli offset noti, popolare `ce7->tl*`.
4. In arm7_dsiware/cardengine.c: sostituire la soglia hardcoded con `tlMinutes` (e gate su `tlEnabled`), consumo = tlElapsed(file) + sessione RTC.
5. Persistenza (Fase E): `fileWrite` esiste nel cardengine (usato per pageFile) → valutare scrittura elapsed.
