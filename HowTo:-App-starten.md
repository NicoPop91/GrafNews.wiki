Um die App zu starten gibt es drei Möglichkeiten:

### Lokaler Server
Die aufwändigste Methode die App zu starten ist zugleich die einzige, wie mit einem iOS Gerät auf die App zugegriffen werden kann. Hierfür ist es notwendig lokal auf einem Rechner den Entwicklungsserver der App zu starten.
Folgende Schritte sind durchzuführen:
* Klone das Projekt in ein lokales Verzeichnis
* Öffne die Kommandozeile und navigiere in das Verzeichnis `React Native Frontend`
* Installiere alle nötigen Node Module mit dem Befehl `npm install`
* Starte den Server mit dem Befehl `npm start`
* Installiere die Expo App für [Android](https://play.google.com/store/apps/details?id=host.exp.exponent&referrer=www) oder [iOS](https://itunes.apple.com/app/apple-store/id982107779)
* Scanne den auf der Konsole anzeigten QR-Code oder öffne den angegeben Link mit Expo (unter iOS 11 einfach mit den Kamera den QR-Code scannen, es sollte dann angeboten werden diesen mit der Expo App zu öffnen)

### Expo
Wenn ein Android Gerät verwendet wird, kann mit Hilfe der Expo App GrafNews auch ohne das lokale Starten eines Server geöffnet werden. Für iOS wurde die Funktion vor einigen Wochen mit einem Patch deaktiviert, sodass nur noch derjenige, der die App veröffentlicht hat auf diesem Weg darauf zugreifen kann. Folgende Schritte sind zu unternehmen:
* Installiere die Expo App für [Android](https://play.google.com/store/apps/details?id=host.exp.exponent&referrer=www) oder [iOS](https://itunes.apple.com/app/apple-store/id982107779)
* Öffne den folgenden Link mit Expo: exp://exp.host/@martinrippel/GrafNews

### APK
Zuletzt kann unter Android/Android Studio eine native App von GrafNews intalliert werden. Die APK Datei dazu findet sich [hier](https://1drv.ms/u/s!AkGTV5T1zgG0huV5ukTcwOw29ar5SQ). Am einfachsten ist es die App in Android Studio mit Hilfe eine virtuellen Devices zu installieren. Wurde ein solches erstellt kann die APK Datei einfach per Drag and Drop auf den Homescreen des Devices gezogen werden, wodurch die App installiert wird. 
Achtung: Die Vorgehensweise mit Android Studio hat den Nachteil, das evtl. die Standortbestimmung nicht funktioniert, was zu Problemen führen kann. In diesem Fall sollte die App auf einem echten Gerät installiert werden.

### Hinweis
Beim starten der App werden keine News geladen. Dies liegt daran, dass zunächst in den [Developer Information](https://github.com/NicoPop91/GrafNews/wiki/Developer-Information) die aktuell gültige Server-Url des Backends hinterlegt werden muss. Wurde diese korrekt eingestellt, so kann der [News Feed](https://github.com/NicoPop91/GrafNews/wiki/Dashboard-News-Feed) durch das herunterzeihen des Bildschrims aktualisiert werden, sodass News geladen werden.