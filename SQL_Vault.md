# Standardbefehle
## Erstellen / Löschen
### Datenbanken
```sql
CREATE DATABASE <Datenbankname>;
````
> erstellt eine neue Datenbank
```sql
USE <Datenbankname>;
```
> wählt die Datenbank als aktives Arbeitsziel aus
```sql
DROP DATABASE <Datenbankname>;
```
> löscht eine Datenbank samt allen Tabellen unwiderruflich
### Tabellen
```sql
CREATE TABLE <Tabellenname> (
  <Spalte> <Datentyp> <Constraints>
```
> erstellt eine neue Tabelle
>
>`NOT NULL`: keine NULL-Werte erlaubt
>`UNIQUE`: Werte müssen eindeutig sein (NULL mehrfach erlaubt) 
>`PRIMARY KEY`: eindeutiger Hauptschlüssel (NOT NULL + UNIQUE, 1x pro Tabelle)
>`FOREIGN KEY`: verweist auf Schlüssel einer anderen Tabelle (Integrität) 
>`CHECK`: prüft Bedingung beim Schreiben/Ändern 
>`DEFAULT`: setzt Standardwert bei fehlendem Wert
```sql 
DROP TABLE <Tabellenname>;
```
> löscht eine Tabelle unwiderruflich
```sql
INSERT INTO <Tabellenname> (<Spalte1>, <Spalte2>)
VALUES 
(<Wert1a>, <Wert2a>),
(<Wert1b>, <Wert2b>);
```
> fügt Datensätze in einem Befehl ein
## Abfragen / Filtern
### SELECT
```sql
SELECT * FROM <Tabellenname>;
```
> zeigt alle Spalten und Zeilen einer Tabelle an
```sql
SELECT <Spalte1>, <Spalte2> FROM <Tabellenname>;
```
> zeigt nur ausgewählte Spalten an
```sql
SELECT <Spalten> FROM <Tabellenname>
WHERE <Bedingung>;
```
> filtert Zeilen mit Vergleichsoperatoren (`=`, `!=`/`<>`, `<`, `<=`, `>`, `>=`)
```sql
SELECT <Spalten> FROM <Tabellenname>
WHERE <Bedingung1> <AND/OR> <Bedingung2>;
```
> und/oder Bedingungen
```sql
SELECT <Spalten> FROM <Tabellenname>
WHERE <Spalte> LIKE '<Muster>';
```
> Textsuche mit `%` (beliebig viele Zeichen) und `_` (genau ein Zeichen)
```sql 
SELECT <Spalten> FROM <Tabellenname>
WHERE <Spalte> BETWEEN <Start> AND <Ende>;
```
> prüft Wertebereich inklusive Grenzen
```sql
SELECT <Spalten> FROM <Tabellenname>
WHERE <Spalte> IN (<Wert1>, <Wert2>);
```
> prüft auf mehrere konkrete Werte
```sql
SELECT <Spalten> FROM <Tabellenname>
WHERE <Spalte> IS NULL;
```
> findet leere `NULL`-Werte (`IS NOT NULL` für nicht leere Werte)
### ORDER BY / LIMIT
```sql
SELECT <Spalten> FROM <Tabellenname>
ORDER BY <Spalte> <Option>;
```
> sortiert Ergebnisse
>
> `ASC` Standard, z. B. A–Z oder klein nach groß
> `DESC` Z–A oder groß nach klein
```sql
SELECT <Spalten> FROM <Tabellenname>
ORDER BY <Spalte1> ASC, <Spalte2> DESC;
```
> mehrstufige Sortierung
```sql
SELECT <Spalten> FROM <Tabellenname>
LIMIT <Anzahl>;
```
> begrenzt die Ausgabe auf die ersten N Zeilen
```sql 
SELECT <Spalten> FROM <Tabellenname>
LIMIT <Anzahl> OFFSET <Überspringen>;
```
> überspringt die ersten Zeilen und gibt danach N Zeilen aus
## Verknüpfen
### INNER JOIN
> verbindet Zeilen aus zwei oder mehr Tabellen über eine gemeinsame Schlüsselspalte (`PRIMARY KEY` = `FOREIGN KEY`)

```sql
SELECT <Spalten>
FROM <Tabelle1>
INNER JOIN <Tabelle2> ON <Tabelle1>.<Schlüssel> = <Tabelle2>.<Schlüssel>;
```
> liefert nur Datensätze, bei denen in **beiden** Tabellen ein passender Treffer existiert (`JOIN` ohne Zusatz entspricht `INNER JOIN`)
```sql
SELECT <Alias1>.<Spalte>, <Alias2>.<Spalte> AS <Spalten_Alias>
FROM <Tabelle1> <Alias1>
JOIN <Tabelle2> <Alias2> ON <Alias1>.<Schlüsselspalte> = <Alias2>.<Schlüsselspalte>;
```
> verknüpft Tabellen mit Tabellen-Aliasen (`<Alias1>`, `<Alias2>`) und benennt Ausgabespalten mit `AS <Spalten_Alias>` um
### LEFT JOIN
```sql
SELECT <Spalten>
FROM <Tabelle1>
LEFT JOIN <Tabelle2> ON <Tabelle1>.<Schlüsselspalte> = <Tabelle2>.<Schlüsselspalte>;
```
> liefert **alle** Zeilen aus der linken Tabelle (`Tabelle1`) plus passende Treffer aus `Tabelle2` (ohne Treffer stehen `NULL`-Werte in den Spalten von `Tabelle2`)
```sql
SELECT <Spalten>
FROM <Tabelle1>
LEFT JOIN <Tabelle2> ON <Tabelle1>.<Schlüsselspalte> = <Tabelle2>.<Schlüsselspalte>
WHERE <Tabelle2>.<Schlüsselspalte> IS NULL;
```
> filtert gezielt auf Datensätze aus `Tabelle1`, die in `Tabelle2` **keinen** passenden Eintrag haben
### RIGHT JOIN
```sql
SELECT <Spalten>
FROM <Tabelle1>
RIGHT JOIN <Tabelle2> ON <Tabelle1>.<Schlüsselspalte> = <Tabelle2>.<Schlüsselspalte>;
```
> liefert **alle** Zeilen aus der rechten Tabelle (`Tabelle2`) plus passende Treffer aus `Tabelle1` (lässt sich meist durch Vertauschen der Tabellen als `LEFT JOIN` schreiben)
