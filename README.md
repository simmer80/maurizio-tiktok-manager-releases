# Maurizio TikTok Manager - file di installazione

Qui ci sono soltanto i file da installare e i file che servono
all'aggiornamento automatico dell'app. **Non c'e' nessun codice**: il codice
sta in un altro deposito, privato.

## Da installare a mano la prima volta

- **Mac:** `Maurizio-TikTok-Manager-<versione>-mac-universal.dmg`
  (leggi anche "Come aprire l'app sul Mac.txt")
- **Windows:** `Maurizio-TikTok-Manager-Setup-<versione>.exe`

Dopo la prima installazione l'app si aggiorna da sola: quando esce una
versione nuova compare il messaggio "Nuova versione disponibile" con il
bottone "Installa".

## Gli altri file

| File | A cosa serve |
| --- | --- |
| `aggiornamento.json` | elenco delle novita' e impronte SHA-256, letto dall'app |
| `latest.yml` | aggiornamento automatico su Windows (electron-updater) |
| `*-mac-universal.zip` | aggiornamento automatico sul Mac |
| `*.exe` / `*.dmg` | installazione a mano |
