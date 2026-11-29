# IPTV Personal — versioni installabili

Qui ci sono solo gli APK pubblicati dell'app (nessun codice sorgente).

## Installare con Downloader (Fire TV, Android TV, box)

1. Installa **Downloader** (di AFTVnews) dallo store del dispositivo.
2. Su Fire TV: *Impostazioni → La mia Fire TV → Opzioni sviluppatore → Installa app sconosciute* → attiva **Downloader**.
3. Apri Downloader e inserisci l'indirizzo corto **`is.gd/iptvpersonal`**
   (equivale a quello completo:
   `https://raw.githubusercontent.com/T3pes/IPTVPersonal-releases/main/IPTVPersonal.apk`)

4. Conferma l'installazione. L'indirizzo punta sempre all'**ultima versione**.

## Installare su telefono o tablet

Apri lo stesso indirizzo dal browser del telefono, scarica il file e consenti l'installazione da quella app.

## Aggiornamenti

Dalla versione 4.1.0 l'app si aggiorna da sola: all'avvio controlla se c'è una versione nuova,
la scarica e chiede un tocco su **Installa ora**. Si può disattivare o controllare a mano da
*Impostazioni → Aggiornamenti*.

La prima volta Android chiede di consentire a **IPTV Personal** di installare app sconosciute.

## Primo accesso

Dalla versione 4.2.0 bastano **username e password**: l'app riceve da sola il server corretto
dopo aver verificato le credenziali. Chi aggiorna da una versione precedente non deve fare
nulla: profili, preferiti e cronologia vengono convertiti automaticamente.

## Per chi pubblica

Struttura del ramo `main` (sostituita a ogni versione):

- `IPTVPersonal.apk` — sempre l'ultima versione: è il file da dare a Downloader
- `apk/IPTVPersonal-<versione>.apk` — la stessa, con la versione nel nome: la scarica l'app
- `update.json` — versione, link e SHA-256 dell'APK, letto dall'aggiornamento automatico

Li produce `tools/build-release.ps1` nel progetto, firmati sempre con la stessa chiave di release.
Pubblicando una versione si rimuovono da `apk/` quelle vecchie.
