# Federschrift – Android-App

Die ganze App steckt in `app/src/main/assets/index.html`. Der Java-Teil ist nur eine Hülle (WebView) mit drei Extras:
Zwischenablage lesen, Bilder/PDFs speichern (Bilder → *Bilder/Federschrift*, PDFs → *Downloads/Federschrift*) und Teilen.
Außerdem kannst du Text aus jeder App per **Teilen → Federschrift** direkt als neues Dokument öffnen.

## APK bekommen – Weg 1: GitHub (kostenlos, ohne Android Studio)
1. Neues Repository auf GitHub anlegen und den Inhalt dieses Ordners hochladen (inkl. `.github`-Ordner).
2. Tab **Actions** öffnen → Workflow „APK bauen“ läuft automatisch (ca. 3–5 Minuten).
3. Auf den fertigen Lauf klicken → unten unter *Artifacts* **Federschrift-APK** herunterladen, ZIP entpacken.
4. `app-debug.apk` aufs Handy, öffnen, „Installation aus unbekannten Quellen“ erlauben.

## Weg 2: Android Studio
Ordner mit *File → Open* öffnen, warten bis Gradle fertig ist, dann *Build → Build App Bundle(s)/APK(s) → Build APK(s)*.

## Hinweise
- Mindestens Android 8. Unter Android 8/9 wird nur gespeichert (Teilen von Dateien erst ab Android 10).
- Alle Daten (Handschriften, Einstellungen) bleiben auf dem Gerät. Unter „Handschrift → Sichern“ kannst du sie als Datei exportieren.
- Für den Play Store bräuchtest du ein signiertes Release-Bundle (`bundleRelease`) und ein Entwicklerkonto (einmalig 25 $).
