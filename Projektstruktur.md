# Projektstruktur-Dokumentation

Dieses Projekt besteht aus mehreren Ordnern, die jeweils spezifische Aufgabenbereiche abdecken. Im Folgenden werden die einzelnen Ordner und deren Funktionen detailliert beschrieben:

## 1. `assets`

Dieser Ordner enthält sämtliche Ressourcen, die im Spiel verwendet werden. Dazu gehören unter anderem:

- Konfigurationsdateien  
- Grafiken  
- Weitere medienbezogene Inhalte  

Kurz gesagt: Alles, was für die Darstellung und Konfiguration des Spiels benötigt wird, befindet sich hier.

## 2. `core/src`

In diesem Verzeichnis befindet sich der zentrale Quellcode des Spiels. Dies ist der Hauptarbeitsbereich während der Entwicklung.

- Package-Name: `main.java.io.github.cpaech.charlie`  
- Enthält die gesamte Spiel-Logik und Steuerung  

Entwickler verbringen den Großteil ihrer Zeit in diesem Ordner.

## 3. `html`

Dieser Ordner beinhaltet den notwendigen Code, um das Spiel für Webbrowser zu kompilieren und auszuführen.

Typische Inhalte:

- HTML-spezifische Build-Skripte  
- Web-spezifische Konfigurationen  

Er ist relevant, wenn das Spiel als Webanwendung bereitgestellt werden soll.

## 4. `lwjgl`

Dieser Ordner enthält Code und Konfigurationen für den Desktop-Export des Spiels unter Verwendung von LWJGL (Lightweight Java Game Library).

Hier werden unter anderem folgende Einstellungen vorgenommen:

- Initialisierung des Spiel-Fensters  
- Plattformabhängige Anpassungen  
- Systemressourcen für den Desktop-Start

---