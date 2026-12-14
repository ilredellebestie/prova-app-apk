# Modello: da web app ad APK Android

App in un unico `index.html` (senza librerie, dati in `localStorage`), APK creato con GitHub Actions senza Android Studio. Capacitor 8, Node 22, JDK 21.

## Nuova app

1. **Crea il repository:** "Use this template" > "Create a new repository".
2. **Aggiungi il secret:** Settings > Secrets and variables > Actions > New repository secret. Nome `KEYSTORE_BASE64`, valore il testo base64 della chiave. I secret non vengono copiati dal modello.
3. **Cambia i valori:**

| File | Cosa |
|---|---|
| `capacitor.config.json` | `appId` (diverso per ogni app) e `appName` |
| `package.json` | `name` |
| `index.html` | `<title>`, `APP_NAME`, `STORAGE_KEY` (unica per ogni app) |

4. **Scrivi l'app** in `index.html`, adattando i punti `DA ADATTARE`.
5. **Crea l'APK:** Actions > "Crea APK" > "Run workflow".
6. **Scarica:** apri l'esecuzione completata e scarica il file in "Artifacts" (è uno zip con dentro `app-debug.apk`). Installalo sul telefono.

## Parti facoltative

Backup e notifiche stanno in `index.html` tra i commenti `INIZIO` e `FINE`: per toglierle cancella il blocco. Le notifiche funzionano solo nell'APK, alle 11:00, programmate per 60 giorni.

## Errori da evitare

- `capacitor.config.json` va scritto esattamente in quel formato.
- Dopo aver corretto i file usa "Run workflow", non "Re-run jobs".
- La chiave di firma non va mai caricata nel repository.
- Se cambi chiave, aggiorna anche l'impronta SHA-256 in `.github/workflows/apk.yml`.
