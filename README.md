# Revisionsunterlagen-Prüfung (LPH 8, Kaufland)

Einzeldatei-Web-App (`index.html`) auf GitHub Pages, Daten in Supabase (Projekt „Protokoll“).

- **Checkliste IP → FM**: alle 19 Gewerke der Vorlage `20261016_Vorlage_Objektuebergabe_IP_FM.xlsx` (349 Prüfpunkte). Standardmäßig geprüft: Blitzschutz, Elektro, Heizung, Lüftung, Entrauchung, Sanitär, Sprinkler/Feuerlöscher, Fördertechnik, Betriebshandbuch. Weitere Gewerke je Markt zuschaltbar.
- **Protokoll BPM → TFM**: Kopfdaten und Kommentar je Punkt.
- **Ordnerstruktur**: Prüfung des Firmen-Projektordners (00–16 mit 01_Abnahme / 02_Dokumente / 03_Pläne) per Ordnerauswahl im Browser (nur Namen, kein Upload); leere Struktur als ZIP.
- **Export**: Excel im Layout der Vorlage (Vorlage ist eingebettet), Druck/PDF.
- Anhänge je Prüfpunkt im öffentlichen Bucket `revision-anlagen` (bis 25 MB).

- **Verknüpfung mit dem Projektstatus-Board**: `index.html?projekt_id=<kaufland_status.id>` (ersatzweise `?projektnummer=<nr>`) öffnet die passende Prüfung. Gibt es noch keine, wird eine noch nicht verknüpfte Prüfung mit gleicher Marktnummer verknüpft, sonst öffnet sich „Neue Prüfung“ mit Name und Nummer aus `kaufland_status`. Die Verknüpfung steht in `revision_pruefungen.protokoll.projekt_id`, die Kurzfassung für das Board in `protokoll.kpi` (`geprueft`, `gesamt`, `liegen_vor`, `maengel`, `ueberfaellig`). Abfrage fürs Board: `revision_pruefungen?select=id,markt,archiviert,projekt_id:protokoll->>projekt_id,kpi:protokoll->kpi&protokoll->>projekt_id=not.is.null`.

Tabellen: `revision_pruefungen`, `revision_punkte` (bereits angelegt). Zugriff offen per Link wie bei Bemusterung/Wandfreigabe.

Bau: `python3 build.py` setzt `src/*` mit `template.json` und `vorlage.xlsx` zu `index.html` zusammen. Test: `tests/pw_test_rev.js` (Playwright, Supabase gemockt).
