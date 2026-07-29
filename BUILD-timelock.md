# Build (fork TimeLock)

Fork di nds-bootstrap con lock di sessione TimeLock. Legge la config di Luma3DS-TimeLock
(`/luma/timelock_config.bin`) e, allo scadere del tempo, congela il gioco DS/DSiWare e chiede il PIN.

## Ricetta di build (Docker) — con il gotcha della toolchain

**IMPORTANTE:** usare l'immagine devkitPro **pinnata** `devkitpro/devkitarm:20241104` (la stessa
della CI upstream, `.github/workflows/build.yml`). NON usare `devkitpro/devkitarm:latest`: la
libnds recente (2.0.2) ha **rimosso le API FIFO** (`nds/fifocommon.h` non esiste più) e la build
fallisce con `fatal error: nds/fifocommon.h: No such file or directory`.

Il gcc host non è incluso nell'immagine: va installato per compilare `lzss`.

```powershell
$proj = "<path>\nds-bootstrap-timelock"
docker run --rm -v "${proj}:/project" -w /project devkitpro/devkitarm:20241104 bash -lc `
  "apt-get update -qq && apt-get install -y -qq gcc >/dev/null 2>&1; `
   git config --global safe.directory '*'; `
   gcc lzss.c -o /usr/local/bin/lzss && make package-nightly"
```

Output in `bin/`:
- `nds-bootstrap-nightly.nds` — loader **retail** (giochi commerciali DS/DSiWare). ← quello usato dal TimeLock.
- `nds-bootstrap-hb-nightly.nds` — loader homebrew.

Per una release: `make package-release` (produce i file `*-release.nds`).

## Test su 3DS/2DS via TWiLight Menu++

nds-bootstrap è il motore che TWiLight Menu++ usa per lanciare i giochi; non si avvia da solo.
Per testare questa build:
1. Sulla SD, individuare il file nds-bootstrap che TWiLight Menu++ usa (sotto `sd:/_nds/`; il
   nome dipende dall'impostazione release/nightly in TWiLight Menu++). **Fare un backup**.
2. Sostituirlo con `bin/nds-bootstrap-nightly.nds` (rinominandolo col nome atteso da TWiLight Menu++).
3. Avviare un gioco DS/DSiWare da TWiLight Menu++.
