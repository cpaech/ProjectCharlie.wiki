#### Welche IDE sollte verwendet werden
Da dieses Projekt Gradle und die standardisierte Java-Projektstruktur verwendet, ist es nicht mit BlueJ kompatibel. Es wird empfohlen, eine Entwicklungsumgebung wie VSCode zu verwenden und alle vorgeschlagenen Erweiterungen zu installieren.

#### Ausführen des Projekts
Dieses Projekt verwendet Gradle zur Verwaltung seiner Abhängigkeiten (hauptsächlich libGDX – siehe entsprechenden Eintrag). Um das Projekt auszuführen, muss der mitgelieferte Gradle-Builder verwendet werden. Öffne dazu ein Terminal, navigiere in den Ordner, in den du das Repository geklont hast, und führe den folgenden Befehl aus:

`gradlew lwjgl3:run`

Falls die Meldung erscheint:
*Please set the JAVA_HOME variable in your environment to match the location of your Java installation.*
und du BlueJ installiert hast, führe folgenden Befehl aus:

`set JAVA_HOME="C:\Program Files\BlueJ\jdk"`

Versuche es danach erneut. Dieser Schritt muss jedes Mal wiederholt werden, wenn ein neues Terminal geöffnet wird.

#### Bereitstellen des Projekts

Um das Projekt zu verteilen, musst du eine ausführbare JAR-Datei erstellen. Öffne dazu ein Terminal, navigiere in das Projektverzeichnis und führe folgenden Befehl aus:

`gradlew lwjgl3:dist`

Die generierte JAR-Datei befindet sich im Ordner:

`lwjgl3/build/libs/`

Sie enthält den gesamten notwendigen Code sowie alle Grafiken und sonstigen Ressourcen aus dem Ordner android/assets/.
Die JAR-Datei kann entweder per Doppelklick oder über das Terminal mit folgendem Befehl gestartet werden:

`java -jar jar-dateiname.jar`

#### Javadoc ausführen
Dieses Projekt verwendet Javadoc zur Erstellung der Dokumentation. Um die Javadoc-Dateien zu generieren, führe im Terminal den folgenden Befehl aus:

`gradlew javadoc`

Die generierten HTML-Dateien befinden sich im Ordner:

`core\build\docs\`