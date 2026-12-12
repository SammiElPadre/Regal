# Sammilabs Bibliothek – Installationspakete

Hier liegen nur die fertigen Installationspakete von Sammilabs Bibliothek für Android, Windows und Linux
sowie die Datei `aktualisierung.json`, aus der die App neue Versionen erfährt.

Die App lädt diese Datei nur, wenn in den Einstellungen die Update-Suche benutzt wird.
Dabei wird nichts gesendet: keine Sammlung, keine Geräteangaben, keine Anmeldung.
Jedes Paket wird vor der Installation per SHA-256 geprüft.

Apple-Geräte erhalten die App über den App Store.

## Linux (x64)

- **AppImage:** herunterladen, ausführbar machen (`chmod +x Sammilabs-Bibliothek_*_amd64.AppImage`) und starten.
  Updates ersetzen die Datei an Ort und Stelle.
- **deb (Debian, Ubuntu, Mint):** `sudo apt install ./Sammilabs-Bibliothek_*_amd64.deb`. Updates installiert die App
  nach Rückfrage des Systems (pkexec).
- Für den Abgleich mit anderen Geräten muss eine aktive Firewall (zum Beispiel ufw) das lokale Netz erlauben.
