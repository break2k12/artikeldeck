# Artikeldeck Free

**Artikel und Angebote zentral managen – direkt auf deinem Rechner.** Mit Artikeldeck pflegst du Preise, Bestände und Beschreibungen in einem lokalen Katalog. Du entscheidest, welche Änderungen an OTTO Market und Gambio gehen. Für eBay bereitest du neue Festpreisangebote vor.

**Testversion 0.6.0 ist verfügbar.** [Kostenloses Downloadkonto anlegen](https://artikeldeck.de/?p=register) oder [anmelden und Artikeldeck herunterladen](https://artikeldeck.de/?p=account). Die persönliche Seriennummer steht neben den Downloads.

[Website](https://artikeldeck.de/) · [Umzug-Service und Datensicherung](https://artikeldeck.de/afterbuy-umzug/) · [Anleitung zum Wechsel von Afterbuy](https://artikeldeck.de/afterbuy-alternative/) · [Downloadkonto und Seriennummer](https://artikeldeck.de/?p=account) · [Schnittstellen](https://artikeldeck.de/schnittstellen/)

## Desktop-Test für Windows und macOS

Richte zuerst Artikeldeck Free ein und schalte es mit deiner Seriennummer frei. Eine vorhandene lokale Freischaltung genügt. Danach kannst du Free schließen. Unter Windows starte Artikeldeck-Lokal.cmd im entpackten Ordner. Auf dem Mac öffne das Terminal im Programmordner und starte sh lokal.sh. Beim ersten Start lädt pip die zusätzlichen Pakete. Die Anleitung steht in pilot/README.md.

Probiere mit fiktiven Daten den automatischen CSV-Import, den Bestandsabgleich zwischen drei simulierten Shops und die lokalen Hinweise aus. Erstelle eine ZUGFeRD-Testrechnung mit eingebetteter XML, drucke einen Lieferschein oder buche eine Retoure. Der Test verwendet einen eigenen Datenordner. Er verarbeitet Dateien beim Start und bei geöffnetem Fenster. Er ruft keine echten Aufträge ab und ändert keine Angebote. Die Belege sind Muster.

## Ein Katalog für mehrere Verkaufskanäle

Artikeldeck Free ist ein lokales PIM-System. Du pflegst Produktinformationen einmal und bestimmst je Artikel, welche Felder ein Verkaufskanal erhalten soll. Der lokale Katalog ist unbegrenzt. Für eBay stehen 25 unterschiedliche Artikelnummern je Installation zur Verfügung. Bestehende Freischaltungen bleiben beim Update gültig.

| Verbindung | Was du zentral erledigen kannst |
| --- | --- |
| Afterbuy | Einzelartikel seitenweise einlesen, vorhandene SKU überspringen |
| eBay Deutschland | Neue Festpreisangebote als Entwurf vorbereiten und separat veröffentlichen |
| OTTO Market | Bei bestehenden Artikeln Standardpreis, Menge, Beschreibung und erstes Bild ändern |
| Gambio | Bei bestehenden Einzelartikeln deutschen Titel, Beschreibung, Preis und Menge ändern |

### OTTO und Gambio einrichten

Öffne „Verbindungen“. Hinterlege für OTTO einen gültigen Access Token mit den nötigen Lese- und Schreibrechten für Products v5 und Availability v1. Ersetze abgelaufene Tokens manuell. SKU und EAN müssen zum OTTO-Artikel passen. Titel erzeugt OTTO aus den Produktmerkmalen. Bei Preisaktionen bleibt die Preisübertragung gesperrt.

Für Gambio benötigst du die öffentliche HTTPS-Shopadresse ohne API-Pfad, einen Benutzer mit REST-v2-Produktrechten und sein Passwort. Die Produkt-ID wird je Artikel gemerkt. Die SKU muss der Artikelnummer im Shop entsprechen. Gib für Preisänderungen die Steuerklassen-ID und den dazugehörigen Prozentwert aus dem Shop ein. Artikeldeck berechnet daraus den Nettopreis. Sonderpreise und abweichende Steuerklassen werden bei Preisänderungen zurückgewiesen. Überprüfe auch Kundengruppenpreise und die Gastansicht separat.

### Vom Katalog zum Shop

1. Sichere deinen Shop und prüfe zunächst einen Testartikel ohne Varianten. Speichere den Artikel lokal. Für OTTO und Gambio brauchst du keine eBay-Kategorie.
2. Wähle im Katalog „Ausrollen“. Markiere pro Kanal die gewünschten Felder. Bei Gambio trägst du zusätzlich die Produkt-ID ein. Lade die Vorschau. Die Anzeige vergleicht den lokalen Stand mit dem aktuell abgerufenen Angebot.
3. Schreibzugriff ist anfangs aus. Die eBay-Sandbox gilt nur für eBay. Für echte Änderungen aktiviere unter „Verbindungen“ ausdrücklich Live-Änderungen für OTTO und Gambio. Prüfe die Vorschau erneut und bestätige die angezeigten Werte innerhalb von fünf Minuten.
4. Prüfe anschließend die Rückmeldung je Kanal. Gambio und OTTO-Mengen werden zurückgelesen. OTTO verarbeitet Produktdaten zeitversetzt. Eine Annahme bestätigt noch keine Sichtbarkeit. Prüfe das Ergebnis später erneut über die Vorschau und auf der Artikelseite. Bei einem Fehler bleiben bereits erledigte Änderungen bestehen.

OTTO- und Gambio-Produktänderungen können vollständige Datensätze erfordern. Bearbeite während des Ausrollens denselben Artikel nicht gleichzeitig im Zielsystem. Die Schnittstellen sind mit simulierten Antworten getestet. Die erste Version bietet keine automatische Verkaufs- oder Bestandssynchronisierung, keine Neuanlage auf OTTO oder Gambio und keine Auftragsverwaltung. Weitere Shops lassen sich durch eigene Schnittstellen ergänzen. Teile uns dafür Shopsystem, Version und benötigte Felder ohne Zugangsdaten mit.

Technische Referenzen sind die [OTTO Market API](https://api.otto.market/docs/api-docs) und die [Gambio REST API v2](https://developers.gambio.de/docs/API/v2/redoc-14a8da9e.html).


## Entwicklerblog

- [Wie teste ich ein eBay-Angebot in der Sandbox?](https://artikeldeck.de/entwicklerblog/ebay-sandbox/)
- [Wie ändere ich den Preis im Shop, ohne ihn bei OTTO zu ändern?](https://artikeldeck.de/entwicklerblog/gambio-otto-preise/)
- [Was passiert nach dem Wechsel mit meinen alten Bestellungen?](https://artikeldeck.de/entwicklerblog/afterbuy-daten-sichern/)

## Umzug-Service und Datensicherung

Wenn du von Afterbuy zu Artikeldeck wechselst, kannst du deine Artikel direkt in den Katalog übernehmen. Kunden und Bestellungen archivierst du aus deinen Exportdateien. So findest du später auch eine alte Bestellung über die Auftragsnummer wieder. Die Daten bleiben auf deinem Rechner oder deinem eigenen Server.

1. Sichere vor dem Wechsel die benötigten Daten in Afterbuy. Prüfe Zeiträume, Filter, Berechtigungen und Stückzahlen. Exportiere Kunden, Bestellungen, Positionen, Adressen, Artikel, Zahlungs-, Versand- und Rechnungsdaten sowie weitere benötigte Tabellen. Verwende eindeutige Spaltennamen und nimm die ursprünglichen IDs mit. Speichere Rechnungs-PDFs, Bilder und andere externe Dateien gesondert.
2. Öffne in Artikeldeck „Umzug-Service und Datensicherung“. Für bearbeitbare Einzelartikel hinterlege zuerst beide Afterbuy-Tokens. Der Abruf arbeitet die Seiten der Reihe nach ab, solange die Seite geöffnet ist. Bei einer Unterbrechung gibst du die letzte Seite erneut als Startseite an. Vorhandene Artikelnummern bleiben erhalten. Basisartikel, Variantenbeziehungen und fehlende Artikelnummern gehören zusätzlich ins Exportarchiv.
3. Wähle je Datei den Datenbereich. Möglich sind CSV, TSV oder TXT mit Kopfzeile und XML. Bei verschachteltem XML gib den Namen des wiederkehrenden Elements ein, etwa Order. Grenzen je Export sind 16 MB, 100.000 Zeilen und 128 MB aufbereitete Daten. Teile größere Dateien in Afterbuy auf. Jede Datei ist eine eigene Momentaufnahme. Identische Dateien im gleichen Bereich werden erkannt. Sich überschneidende Exporte werden nicht zusammengeführt.
4. Kontrolliere die Zeilenzahlen und suche stichprobenartig nach Kunden- und Auftragsnummern. Das Archiv erhält Originaldateien und verschlüsselt die durchsuchbaren Datensätze. Es erzeugt keine aktiven Kundenkonten, Aufträge oder Rechnungen. Nur die tatsächlich abgerufenen und exportierten Inhalte sind enthalten.
5. Lade eine verschlüsselte .adbk-Sicherung herunter. Sie umfasst den lokalen Datenbankstand einschließlich Katalog, Exportarchiv, gespeicherter Zugänge, Schlüssel und vorhandener Freischaltungen. Das Sicherungspasswort hat mindestens 14 Zeichen. Bewahre es getrennt von der Datei auf. Es lässt sich nicht zurücksetzen.

### Wiederherstellung testen

Beende Artikeldeck. Verwende einen neuen, noch nicht vorhandenen Zielordner. Die Prüfung umfasst die verschlüsselte Sicherung und die Datenbank. Die folgenden Beispiele startest du im entpackten Programmordner und passt Pfad und Dateinamen an.

- Windows in der Eingabeaufforderung mit `runtime\python.exe -I -B -X utf8 safe_backup.py "%USERPROFILE%\Downloads\Sicherung.adbk" "%LOCALAPPDATA%\Artikeldeck-Test"`
- macOS oder Linux mit `.venv/bin/python safe_backup.py ~/Downloads/Sicherung.adbk ~/Artikeldeck-Test`

Das Passwort wird verdeckt abgefragt. Für den Wechsel den bisherigen Datenordner bei gestopptem Dienst separat sichern und umbenennen. Den geprüften Ordner an seine Stelle setzen. Standardpfade sind %LOCALAPPDATA%\Artikeldeck unter Windows und ~/.artikeldeck unter macOS oder Linux. Bei einem eigenen Server die konfigurierte Adresse und ARTIKELDECK_HOME beachten. Starte die Anwendung mit dem lokalen Passwort aus der Sicherung und prüfe Stichproben. Vermeide parallele Zugriffe beider Installationen auf echte Angebote. Behalte den bisherigen Bestand, bis die Wiederherstellung geprüft ist.

Die Exporte können personenbezogene Daten enthalten. Beschränke Zugriff und Aufbewahrung auf das Erforderliche. Schütze auch die Originaldateien und die Datenträger. Eine Löschung im Archiv betrifft keine früheren Sicherungen. Die separat verfügbare ältere Terminalfunktion „backup“ erzeugt nur eine SQLite-Kopie und benötigt den separat gesicherten Schlüssel.

## Wo lade ich Artikeldeck herunter?

Das Downloadportal erreichst du unter [artikeldeck.de](https://artikeldeck.de/). Auch [artikel-deck.de](https://artikel-deck.de/) führt dich dorthin. Beide Adressen verwenden HTTPS. Für beide gilt dasselbe Downloadkonto. Das Passwort für die lokale Anwendung legst du beim ersten Start separat fest.

Premium und Ultimate gibt es nur auf Anfrage. [Kontakt über die Website](https://artikeldeck.de/#download)

## Was ist hier auf GitHub?

Hier findest du die Dokumentation, Versionshinweise und [SHA-256-Prüfsummen](SHA256SUMS). Die automatisch erstellten GitHub-Archive enthalten nur diese Unterlagen. Die Installationspakete erhältst du kostenlos nach Anmeldung im Portal.

## Erster Start

1. Lade das passende ZIP-Paket herunter und vergleiche seine Prüfsumme mit der Datei SHA256SUMS. Verwende unter Windows PowerShell mit `Get-FileHash .\artikeldeck-windows-x64-0.6.0.zip`, unter macOS `shasum -a 256 artikeldeck-free-0.6.0.zip` oder unter Linux `sha256sum artikeldeck-free-0.6.0.zip`.
2. Entpacke die ganze Datei. Unter Windows x64 startest du Artikeldeck.cmd. Unter Linux und macOS brauchst du Python 3.11 oder 3.12 mit venv und pip. Führe im entpackten Ordner `./setup.sh` und danach `./start.sh` aus.
3. Lege ein eigenes lokales Passwort fest. Öffne die Anwendung auf deinem Rechner unter http://127.0.0.1:8765/ und melde dich mit diesem Passwort an.
4. Übernimm die Seriennummer aus deinem Downloadkonto. Hat der Rechner keinen Internetzugang, übertrage den Installationscode auf einem anderen Gerät in dein Downloadkonto und füge den Freischaltcode lokal ein. Die Einrichtung der Python-Umgebung benötigt zuvor die Abhängigkeiten.
5. Lade die drei Musterartikel und teste eine Preisänderung. Nach der Freischaltung funktioniert die lokale Artikelpflege offline.

## Freigabe und sichere Updates

Der Katalog funktioniert nach der Aktivierung offline. Beim ersten Marktplatzzugriff und danach bei Nutzung alle 30 Tage prüft das Portal die kostenlose Freigabe. Dazu sendet Artikeldeck einen signierten Nachweis und einen Installationscode. Artikel und Zugangsdaten der Marktplätze bleiben aus dem Abgleich heraus. Bei einer vorübergehenden Störung gelten sieben Tage Reserve. Eine bereits aktivierte lokale Artikelverwaltung bleibt auch ohne erneute Online-Freigabe verfügbar.

Das Portal prüft die signierten Paketinformationen bei jedem Download. Für ein Update ab Version 0.3.0 speicherst du die ZIP zusammen mit [release.json](release.json) und [release.sig](release.sig) im selben Ordner. Prüfe das Paket vor dem Entpacken mit der alten, vertrauenswürdigen Installation.

- Windows im bisherigen Artikeldeck-Ordner unter cmd.exe mit `runtime\python.exe verify_update.py "%USERPROFILE%\Downloads\artikeldeck-windows-x64-0.6.0.zip"`
- macOS oder Linux mit `.venv/bin/python verify_update.py ~/Downloads/artikeldeck-free-0.6.0.zip`

Passe den Dateinamen an die Zielversion an. Installiere nur nach erfolgreicher Prüfung und Datensicherung. Bei der ersten Installation kannst du die Prüfsumme über diese Seite abgleichen. Der [öffentliche Prüfschlüssel](release.pub) gehört zur Paketprüfung. Das Windows-Programm selbst hat keine Authenticode-Signatur.

## Vor dem Wechsel

- Für den Abruf von Afterbuy benötigst du Partner- und Account-Token. Bereits übernommene Artikelnummern werden beim erneuten Abruf übersprungen.
- Für eBay benötigst du eigene API-Zugangsdaten. Teste zuerst in der Sandbox. Die Windows-Testversion ist auf die Sandbox ausgelegt. Prüfe vor jedem echten Angebot in der Linux- oder macOS-Ausgabe Preis, Bestand und bereits bestehende Angebote.
- Free zählt bis zu 25 unterschiedliche eBay-SKUs je Installation ab dem Entwurf. Die Stückzahl ist dafür unerheblich. Kunden- und Bestellexporte bleiben als lokales Archiv verfügbar.
- Eine Seriennummer gilt für einen Datenordner. Sichere bei gestoppter Anwendung catalog.db und free.license sowie getrennt davon master.key. Bewahre die Sicherungen verschlüsselt auf. Bei einer Wiederherstellung benötigst du alle drei Dateien.

## Rückmeldungen

Bitte beschreibe bei Fehlern nur Betriebssystem, Version und die Schritte mit den Musterartikeln. Veröffentliche keine Seriennummern, Freischaltcodes, Zugangsdaten, Datenbanken oder Kundendaten.

Artikeldeck ist ein unabhängiges Projekt. Für die Software gelten die [Nutzungsbedingungen](https://artikeldeck.de/?p=license).
