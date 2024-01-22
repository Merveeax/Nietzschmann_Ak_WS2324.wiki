# Dokumentation

## Inhaltsverzeichnis

### 1. Einleitung

CampusCarpool ist eine fortschrittliche Fahrgemeinschafts-Webanwendung, die Studierenden eine effiziente Möglichkeit bietet, gemeinsam zum Campus zu pendeln. Die Anwendung erleichtert die Organisation von Fahrgemeinschaften durch die Integration von Daten aus zwei APIs und bietet eine benutzerfreundliche Plattform für die Verbindung von Fahrern und Mitfahrern.

### 2. Systemarchitektur

Die Systemarchitektur von CampusCarpool umfasst die nahtlose Integration von zwei APIs zur Echtzeitdatenaktualisierung. Die Webanwendung besteht aus Frontend- und Backend-Komponenten, die miteinander kommunizieren, um eine reibungslose Benutzererfahrung zu gewährleisten.

### 3. Nutzungsszenarien

Ein Studierender bietet eine Fahrgemeinschaft an, indem er Datum, Startpunkt, Endpunkt und Automodell angibt. Ein suchender Studierender gibt sein Interesse an, indem er Datum, Start- und Endpunkt angibt. Die Anwendung sucht nach passenden Angeboten und zeigt kompatible Fahrgemeinschaften an.

### 4. Benutzerregistrierung und -authentifizierung

Um CampusCarpool nutzen zu können, müssen Benutzer sich registrieren. Der Fahrer gibt dabei seinen Namen, sein Alter, das Automodell und die freien Plätze im Auto an. Bei Übereinstimmungen werden beide Studierende als "kompatibel" markiert. Der Mitfahrer gibt daraufhin seine Kontaktdaten an.

### 5. Fahrgemeinschaftsanfrage und -angebot

Fahrgemeinschaften werden initiiert, indem ein Fahrer eine Anfrage erstellt und ein Mitfahrer Interesse bekundet. Die Anwendung ermöglicht eine klare Kommunikation und Koordination zwischen Fahrern und Mitfahrern.

### 6. Fahrpreisberechnung

Der Fahrpreis wird dynamisch basierend auf der zurückgelegten Strecke in Kilometern und dem gewählten Automodell berechnet. Dies stellt eine transparente und faire Kostenverteilung sicher.

### 7. Kompatibilitäts-Matching

CampusCarpool verwendet ein intelligentes Matching-System, um kompatible Fahrgemeinschaften zu identifizieren. Studierende werden als "kompatibel" markiert, wenn ihre Angebote und Anfragen übereinstimmen.

### 8. Buchung und Bestätigung

Nach erfolgreicher Übereinstimmung gibt der Mitfahrer seine Kontaktdaten an, und die Buchung wird abgeschlossen. Beide Studierenden erhalten eine Bestätigung sowie die Kontaktdaten des Mitfahrers.

### 9. Bewertungsfunktion

Die Anwendung enthält eine Bewertungsfunktion für Qualität und Zuverlässigkeit. Studierende können Erfahrungen teilen und dadurch die Communityqualität steigern.

### 10. Historie und Favoriten

Nutzer haben Zugriff auf vergangene Fahrten und können Favoriten speichern. Dies fördert die Transparenz und erleichtert die erneute Buchung.

### 11. Datenschutz und Sicherheit

CampusCarpool gewährleistet die Einhaltung strenger Datenschutzbestimmungen. Die sichere Übermittlung von Kontaktdaten wird durch Verschlüsselung und sichere Protokolle gewährleistet.

### 12. Zukünftige Erweiterungen

Geplante Erweiterungen umfassen die Integration zusätzlicher Funktionen, wie erweiterte Filteroptionen, Chat-Funktionalitäten und Optimierungen der Benutzererfahrung.

### 13. Code

Fahrerregistrierung und -speicherung:

In der HTML-Datei wird eine Tabelle für Fahrer erstellt, die Input-Felder für Name, Alter, Auto und freie Plätze enthält. Nachdem der Nutzer auf den "Registrieren"-Button geklickt hat, werden alle eingegebenen Daten in den Local Storage abgespeichert. Dabei werden die Informationen im Fahrer-Array gespeichert und in einen JSON-String umgewandelt. Dieser Vorgang wird in der JavaScript-Funktion speichereFahrer() durchgeführt. Die Anzeige der Fahrer in der Tabelle erfolgt mithilfe einer For-Schleife in der JavaScript-Funktion zeigeFahrer().

Zusätzlich bietet die Tabelle eine Auswahlfläche, über die ein Nutzer einen Sitzplatz beim ausgewählten Fahrer buchen kann. Dies löst die Funktion bucheSitzplatz() aus, die die Anzahl der verfügbaren Plätze reduziert. Wenn keine freien Plätze mehr vorhanden sind, wird der Fahrer aus der Tabelle und dem Fahrer-Array entfernt. Dieser Prozess wird durch die Funktion reduzierePlatz() durchgeführt.

### 14. Schlussfolgerung

CampusCarpool bietet eine innovative Lösung für die Organisation von Fahrgemeinschaften unter Studierenden. Die Anwendung fördert nicht nur die Effizienz des Pendelns, sondern auch die soziale Interaktion auf dem Campus. Mit kontinuierlichen Verbesserungen und Erweiterungen strebt CampusCarpool danach, die Bedürfnisse der Benutzer bestmöglich zu erfüllen.