# Projekt Styleguide

Willkommen zum Styleguide dieses Projekts.

## Inhaltsverzeichnis

- [Einleitung](#einleitung)
- [Namenskonventionen](#namenskonventionen)
- [Code-Struktur](#code-struktur)
- [Formatierung](#formatierung)
- [Best Practices](#best-practices)

---

## Einleitung

Dieser Styleguide legt die Regeln für einheitlichen, lesbaren und wartbaren Code im Projekt fest.

Codesprache: Englisch
Allgemeine Dokumentationssprache: Deutsch

---

## Namenskonventionen

### Variablen

- Verwende `camelCase`.
- Beispiel: 
    ```java
    int maxWert;
    String benutzerName;
    ```

### Methoden

- Verwende `camelCase`.
- Beispiel:
    ```java
    void berechneSumme() { ... }
    ```

### Klassen

- Verwende `PascalCase`.
- Beispiel:
    ```java
    public class BenutzerVerwaltung { ... }
    ```

### Konstanten

- Verwende `UPPER_CASE`.
- Beispiel:
    ```java
    public static final int MAX_ANZAHL = 10;
    ```

---

## Code-Struktur

### Dateien und Ordner

- Gruppiere Klassen nach Funktionalität in Paketen/Ordnern.
- Beispiel:
    ```
    /model/Benutzer.java
    /service/BenutzerService.java
    /controller/BenutzerController.java
    ```

---

## Formatierung

### Einrückung

- Verwende Tabs (konsistent im gesamten Projekt).
- Beispiel:
    ```java
    if (bedingung) {
        aktion();
    }
    ```

### Zeilenlänge

- Maximal 120 Zeichen pro Zeile.

### Leerzeilen

- 1 Leerzeile zwischen Methoden.
- 2 Leerzeilen zwischen Klassen.

### Klammern

- `{` steht auf der gleichen Zeile wie die Kontrollstruktur.
- Beispiel:
    ```java
    if (istAktiv) {
        starteProzess();
    }
    ```

### Attribute

- Immer als `private` deklarieren, außer sie müssen öffentlich sein.
- Beispiel:
    ```java
    private int alter;
    ```

---

## Best Practices

### Aussagekräftige Namen

- Beispiel:
    ```java
    int anzahlBenutzer; // statt a oder b
    ```

### Keine Hardcodierten Werte

- Verwende Konstanten.
- Beispiel:
    ```java
    public static final int MAX_VERSUCHE = 3;
    ```

### Sauberer und dokumentierter Code

- Nutze JavaDoc für Methoden und Klassen.
- Beispiel:
    ```java
    /**
     * Berechnet die Summe zweier Zahlen.
     */
    public int berechneSumme(int a, int b) { ... }
    ```

### Vermeide Duplikate

- Wiederhole keinen Code, sondern nutze Methoden.
- Teile Code in kleine, wiederverwendbare Methoden auf.

### Unit-Tests

- Schreibe Tests für kritische Funktionen.
- Beispiel mit JUnit:
    ```java
    @Test
    public void testBerechneSumme() {
        assertEquals(5, berechneSumme(2, 3));
    }
    ```

### Versionskontrolle

- Nutze Git für alle Änderungen.

### Getter und Setter

- Nur wenn unbedingt notwendig.

### Selbsterklärender Code

- Schreibe Code, der ohne Kommentare verständlich ist.

### Konstruktoren

- Initialisiere Attribute im Konstruktor. Nicht direkt in der Klasse.
- Beispiel:
    ```java
    public Benutzer(String name) {
        this.name = name;
    }
    ```