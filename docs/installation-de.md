# Installation · Deutsch

Unabhängiges, inoffizielles Community-Projekt. Die englische Oberfläche und den englischen Export findest du in dashboard-generator-en.html. Wähle die Sprache vor der Eingabe. Beim Wechsel wird ein neuer Generator geöffnet.

## 1. Vorbereiten

Für Home Assistant mit [Audi Connect](https://github.com/audiconnect/audi_connect_ha) oder vergleichbaren Entitäten und [button-card 7.x](https://github.com/custom-cards/button-card). Die Community Edition installiert keine Komponenten. Prüfe, dass die Karte als Frontend-Ressource geladen ist.

Öffne unter Einstellungen → Geräte & Dienste → Entitäten das gewünschte Fahrzeug. Verwende die Entitäts-ID, nicht den Anzeigenamen. Für jedes Fahrzeug ein eigenes Dashboard erzeugen. Prüfe besonders bei mehreren Autos, dass alle Entitäten zum selben Gerät gehören.

## 2. Zuordnen

Öffne dashboard-generator.html lokal. Für den Einstieg reichen **Akkustand** in Prozent und **Reichweite** in Kilometern. Ein Beispiel ist keine Gerätesuche. Nach einem Probelauf am besten zurücksetzen und nur tatsächlich verfügbare Entitäten eintragen.

| Bereich | Erwartete Daten |
|---|---|
| Übersicht | Kilometerstand in km, Zeitstempel der Fahrzeugdaten, Kabelsensor mit an = verbunden |
| Laden | kW, Minuten, Ziel in Prozent, Lademodus. Für einen Regler eine number-Entität im Slider-Modus des gewünschten Ladeprofils wählen. Die Bedienung ändert dieses Profil direkt. |
| Klimatisierung | climate-Entität in °C, Restzeit in Minuten, optional Zustand. Die Thermometertaste öffnet zunächst nur die Detailseite. Die optional aktivierbare Zusatzsteuerung setzt heat_cool und Unterstützung für set_temperature, turn_on und turn_off voraus. |
| Fahrzeugstatus | Binärsensoren für Türen, Fenster und Verriegelung sowie Reststrecke und Resttage bis zur Inspektion |
| Warnungen | Numerischer Sensor mit optionalen Attributen texts oder warnings mit text. Die Wartungsanzeige wird separat ausgewertet. |
| Standort | device_tracker mit Koordinaten und optionaler Sensor für den Positionszeitpunkt. Position kann veraltet sein. |
| Aktualisierung | Ausschließlich einen button zum Anfordern neuer Fahrzeugdaten zuordnen. Antippen löst die Aktion direkt aus und kann das API-Kontingent belasten. |

Die KI-generierte Abbildung eines fiktiven SUV-Coupés ist als Standardbild im Generator und im erzeugten Dashboard eingebettet. Du musst es nicht hochladen. Die Position des Kabels ist auf die Standardgrafik abgestimmt. Am besten eignet sich ein freigestelltes Frontfoto. Der Generator kann das Foto auf deinem Home-Assistant-Server nicht vorab anzeigen. Für ein eigenes Foto eine bereinigte PNG-, WEBP- oder JPEG-Datei im www-Ordner von Home Assistant ablegen, etwa www/auto.png. Im Generator /local/auto.png eintragen. Nur einfache Datei- und Ordnernamen ohne Leerzeichen nutzen. Dateien unter /local/ können ohne Anmeldung abrufbar sein. Keine Bilder mit Kennzeichen oder Standort-Metadaten verwenden.

### Hauptseite wie im Beispiel

Mit **Beispiel laden** werden erfundene IDs eingesetzt. Sie müssen vor der Installation ersetzt werden. Die Vorschau zeigt stets Beispieldaten, auch wenn bereits eigene IDs eingetragen sind. Sie dient der Layoutkontrolle. Die Tasten sind in Home Assistant aktiv.

- **Übersicht** mit allen drei Feldern für Zeitstempel, Ladekabel und Kilometerstand. Für eine antippbare Aktualisierung zusätzlich **Aktualisierung** aktivieren. Der Zeitstempel stammt aus den gemeldeten Fahrzeugdaten.
- **Laden**, **Klimatisierung**, **Fahrzeugstatus** und **Warnungen** für die vier Kacheln aktivieren. **Standort** fügt die Kartentaste hinzu. Der Warnhinweis führt zu den Meldungen. Bei erreichter Inspektionsgrenze wird eine zusätzliche Warnung gezählt. Ohne Warnsensor führt ein Wartungshinweis zum Fahrzeugstatus.
- Die grüne Leuchte an der Säule folgt einer positiven Ladeleistung. Der Kabelsensor bestimmt, ob die Verbindung sichtbar ist. Die Berechnung erfordert die angegebenen Einheiten.
- Die Angaben für die Reichweite und den Ladestand stammen in Home Assistant aus den eigenen Sensoren. Sprache, Bildschirmgröße und Schriftart beeinflussen die Darstellung. Navigation setzt eine reguläre Dashboard-Adresse mit eigenem Pfad voraus.
- Nach dem Herunterladen sorgfältig prüfen, dass keine Demo-IDs übrig sind. Die langen Zeichenfolgen in der YAML enthalten das eingebettete WebP. Verwende die vollständige Datei.

## 3. Installieren und prüfen

1. YAML herunterladen oder kopieren. Der Generator prüft das Format der IDs, kann offline aber weder Existenz noch Einheiten überprüfen.
2. Ein neues, leeres Dashboard mit eigener Adresse anlegen. Unter Bearbeiten → Drei Punkte → Rohkonfigurationseditor die gesamte YAML einfügen. Kein einzelner Karteneditor. Vor dem Ersetzen vorhandener Konfigurationen eine Sicherung anlegen.
3. Zuerst Akkustand und Reichweite mit der Fahrzeug-App vergleichen. Die Detailseiten über die Kacheln öffnen. Ein Strich steht für fehlende Werte.
4. Bedienelemente nur für berechtigte Nutzer konfigurieren. Die zusätzliche Klimataste fragt vor Start und Stopp nach. Der native Thermostat und der Profilregler können unmittelbar schalten. Anzeigen und Bestätigungsdialoge sind keine Zugriffskontrolle.
5. Bei fehlender Bestätigung den Zustand im Fahrzeug kontrollieren. Keine schnellen Wiederholungen. Bei Flugmodus, schlafendem Fahrzeug oder fehlenden Berechtigungen können Daten fehlen oder Aktionen scheitern.

## 4. Wartung als eigene Automation

Die Dashboard-Grenzen gelten für die Anzeige. Für eine Meldung bei geschlossenem Dashboard die Datei maintenance-warning.yaml nach config/blueprints/automation/community_ev/ in der eigenen Installation kopieren. Automationen neu laden und unter Einstellungen → Automationen & Szenen → Blueprints eine Automation aus der Vorlage erstellen. Beide Restsensoren zuordnen, dieselben Grenzwerte wie im Generator setzen und der Automation einen eindeutigen Fahrzeugnamen geben.

Die Meldung erscheint in Home Assistant bei höchstens 1.000 km **oder** höchstens 14 Tagen mit den Standardwerten. Die Automation prüft Änderungen, Neustart und Neuladen. Für eine erste Prüfung nach dem Speichern die Aktionen manuell ausführen. Ein fehlender Wert wird nicht zu null. Entwarnung erst bei zwei gültigen Werten oberhalb der jeweiligen Grenze. Es gibt keine Smartphone-Pushnachricht. Pro Automation wird eine Meldung aktualisiert. Eine manuell geschlossene Meldung kann bei der nächsten Auswertung erneut erscheinen.

## 5. Rückweg

Die separate Automation deaktivieren und eine etwaige Meldung schließen. Das neue Dashboard entfernen oder die gesicherte Fassung zurückspielen. Bereits an das Fahrzeug gesendete Einstellungen werden dadurch nicht zurückgesetzt.
