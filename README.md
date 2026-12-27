# Analisi I PoliMi — Piano Seconda Prova (13 Gennaio 2027)

Dashboard web statica (single-file `index.html`) per gestire giorno per giorno la preparazione alla **Seconda Prova di Analisi Matematica 1** al Politecnico di Milano (Prof. Cipriani).

## Cosa è incluso
- **Programma giorno per giorno** (24 dic 2026 – 13 gen 2027, escludendo 25/12, 30/12, 31/12 e 01/01, max 3h 30m/giorno)
- **Calendario panoramico** cliccabile
- **Dimostrazioni 15–28 + Extra (Leibniz & Primitiva)** con stato cliccabile (`Da riscrivere` → `Da verificare` → `Riscritta` → `A memoria`)
- **Timer Seduta Tipo** con preset (3h 30m, 1h 45m, 2h 00m, Pomodoro 25/5) e registro minuti studiati
- **Archivio temi d'esame 2023–2026**, **Formulario McLaurin** (KaTeX) e **Lista Anti-Errori** personalizzabile
- **Salvataggio stabile + Sync opzionale PC ↔ Telefono via GitHub Gist** (privato sul tuo account)

## Come pubblicarlo su GitHub Pages (2 minuti)
1. Crea un nuovo repository **Public** su GitHub (es. `analisi1-polimi`).
2. Clicca **Add file → Upload files** e carica `index.html`, `.nojekyll` e `README.md`.
3. Premi **Commit changes**.
4. Vai in **Settings → Pages**:
   - *Source*: **Deploy from a branch**
   - *Branch*: `main` / `/ (root)`
   - Premi **Save**
5. Dopo ~1 minuto il tuo sito sarà attivo su:
   `https://<tuo-username>.github.io/<nome-repo>/`
6. Su telefono puoi aprirlo in Safari/Chrome e fare **Aggiungi a schermata Home**.

## Sincronizzazione tra PC e Telefono (opzionale, 100% gratis)
1. Su GitHub crea un **Personal Access Token (classic)** in *Settings → Developer settings → Personal access tokens → Tokens (classic)* spuntando **solo** il permesso `gist`.
2. Apri il sito pubblicato → clicca sul pill **Salvato** in alto a destra → scheda **Sync GitHub Gist**.
3. Incolla il token (lascia vuoto Gist ID la prima volta) e premi **Salva & Invia ora (Push)**.
4. Sul telefono inserisci lo stesso token + il Gist ID mostrato e premi **Carica da GitHub (Pull)**.

> ⚠️ **Sicurezza:** non incollare mai il tuo token GitHub dentro `index.html` o nel repository pubblico! Inseriscilo solo nell'interfaccia del browser (dove resta salvato localmente).
