# Bringe das Zeugnis schrittweise nach 3NF:

![image](https://github.com/user-attachments/assets/c83fb92c-de40-4800-8eef-18051c9a20d4)

Vorgehen: Alle Attribute werden gesammelt:

## Bringe die Tabelle in 1 NF: 

```
1NF_Zeugnis (**Nachname**, **Vorname**, **Schuljahr**, **Halbjahr**, **Fächer**, **Geburtsdatum**, Geburtsort, Beruf, Fachklasse, Fehlstd, UnentschFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort,  Lernbereich)

```

## Bringe die Tabelle in 2 NF: 

```
1NF_Zeugnis (**Nachname**, **Vorname**, **Schuljahr**, **Halbjahr**, **Fächer**, **Geburtsdatum**, Beruf, Fachklasse, Fehlstd, UnentschFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort,  Lernbereich)

Student (**Nachname**, **Vorname*, **Geburtsort**)

```