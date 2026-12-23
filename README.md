# Artikeldeck Free

Lokales PIM für eBay, OTTO Market und Gambio mit Artikelimport aus Afterbuy. Kostenlos für Windows x64, macOS und Linux.

**Testversion 0.4.0** · Das Portal befindet sich in Einrichtung. Download und Erstaktivierung sind erst möglich, sobald artikeldeck.de freigeschaltet ist.


[Website](https://artikeldeck.de/) · [Anleitung zum Wechsel von Afterbuy](https://artikeldeck.de/afterbuy-alternative/) · [Downloadkonto und Seriennummer](https://artikeldeck.de/?p=account) · [Schnittstellen](https://artikeldeck.de/schnittstellen/)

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



## Was ist hier auf GitHub?

Hier findest du die Dokumentation, Versionshinweise und [SHA-256-Prüfsummen](SHA256SUMS). Die automatisch erstellten GitHub-Archive enthalten nur diese Unterlagen. Die Installationspakete erhältst du kostenlos nach Anmeldung im Portal.

## Erster Start

1. Lade das passende ZIP-Paket herunter und vergleiche seine Prüfsumme mit der Datei SHA256SUMS. Verwende unter Windows PowerShell mit `Get-FileHash .\artikeldeck-windows-x64-0.4.0.zip`, unter macOS `shasum -a 256 artikeldeck-free-0.4.0.zip` oder unter Linux `sha256sum artikeldeck-free-0.4.0.zip`.
2. Entpacke die ganze Datei. Unter Windows x64 startest du Artikeldeck.cmd. Unter Linux und macOS brauchst du Python 3.11 oder 3.12 mit venv und pip. Führe im entpackten Ordner `./setup.sh` und danach `./start.sh` aus.
3. Lege ein eigenes lokales Passwort fest. Öffne die Anwendung auf deinem Rechner unter http://127.0.0.1:8765/ und melde dich mit diesem Passwort an.
4. Übernimm die Seriennummer aus deinem Downloadkonto. Hat der Rechner keinen Internetzugang, übertrage den Installationscode auf einem anderen Gerät in dein Downloadkonto und füge den Freischaltcode lokal ein. Die Einrichtung der Python-Umgebung benötigt zuvor die Abhängigkeiten.
5. Lade die drei Musterartikel und teste eine Preisänderung. Nach der Freischaltung funktioniert die lokale Artikelpflege offline.

## Freigabe und sichere Updates

Der Katalog funktioniert nach der Aktivierung offline. Beim ersten Marktplatzzugriff und danach bei Nutzung alle 30 Tage prüft das Portal die kostenlose Freigabe. Dazu sendet Artikeldeck einen signierten Nachweis und einen Installationscode. Artikel und Zugangsdaten der Marktplätze bleiben aus dem Abgleich heraus. Bei einer vorübergehenden Störung gelten sieben Tage Reserve. Eine bereits aktivierte lokale Artikelverwaltung bleibt auch ohne erneute Online-Freigabe verfügbar.

Das Portal prüft die signierten Paketinformationen bei jedem Download. Für ein Update ab Version 0.3.0 speicherst du die ZIP zusammen mit [release.json](release.json) und [release.sig](release.sig) im selben Ordner. Prüfe das Paket vor dem Entpacken mit der alten, vertrauenswürdigen Installation.

- Windows im bisherigen Artikeldeck-Ordner unter cmd.exe mit `runtime\python.exe verify_update.py "%USERPROFILE%\Downloads\artikeldeck-windows-x64-0.4.0.zip"`
- macOS oder Linux mit `.venv/bin/python verify_update.py ~/Downloads/artikeldeck-free-0.4.0.zip`

Passe den Dateinamen an die Zielversion an. Installiere nur nach erfolgreicher Prüfung und Datensicherung. Bei der ersten Installation kannst du die Prüfsumme über diese Seite abgleichen. Der [öffentliche Prüfschlüssel](release.pub) gehört zur Paketprüfung. Das Windows-Programm selbst hat keine Authenticode-Signatur.

## Vor dem Wechsel

- Für den Abruf von Afterbuy benötigst du Partner- und Account-Token. Bereits übernommene Artikelnummern werden beim erneuten Abruf übersprungen.
- Für eBay benötigst du eigene API-Zugangsdaten. Teste zuerst in der Sandbox. Die Windows-Testversion ist auf die Sandbox ausgelegt. Prüfe vor jedem echten Angebot in der Linux- oder macOS-Ausgabe Preis, Bestand und bereits bestehende Angebote.
- Free zählt bis zu 25 unterschiedliche eBay-SKUs je Installation ab dem Entwurf. Die Stückzahl ist dafür unerheblich. Die Anwendung übernimmt keine Rechnungen, Kunden oder Bestellungen.
- Eine Seriennummer gilt für einen Datenordner. Sichere bei gestoppter Anwendung catalog.db und free.license sowie getrennt davon master.key. Bewahre die Sicherungen verschlüsselt auf. Bei einer Wiederherstellung benötigst du alle drei Dateien.

## Rückmeldungen

Bitte beschreibe bei Fehlern nur Betriebssystem, Version und die Schritte mit den Musterartikeln. Veröffentliche keine Seriennummern, Freischaltcodes, Zugangsdaten, Datenbanken oder Kundendaten.

Artikeldeck ist ein unabhängiges Projekt. Für die Software gelten die [Nutzungsbedingungen](https://artikeldeck.de/?p=license).
