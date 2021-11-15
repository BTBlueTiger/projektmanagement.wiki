In diesem Wiki-Eintrag finden Sie eine Darstellung des konzeptuellen Datenmodells in Form eines Entity-Relationship-Diagramms. Anzumerken ist, dass die hier aufzufindenden Illustrationen möglicherweise noch von den Front-End-Mockups abweichen können, da diese getrennt voneinander entwickelt werden und eine Synchronisation erst nach gegenseitiges Mentoring geschehen kann.

# Das Datenmodell
![FH-Guide ER-Diagramm](https://i.ibb.co/NKJr0Jn/FH-Guide-ER.png)

# Erläuterungen Attribute

Hinweis: Wie schon in der Einleitung vorgemerkt sind bis zum aktuellen Zeitpunkt nicht zwangsläufig alle Entitäten und alle Attribute der Entitäten vorhanden, da hier noch Absprache mit den anderen Gruppen von Nöten ist, um eine reibungslose Synchronisation zu garantieren. Des weiteren können die Datentypen noch abweichen. Fremdschlüssel durch Beziehungen erläutert, nicht durch Attribute.

## Account

### accountid

Primär Schlüssel, darf nicht leer sein, (Zahl aufsteigend?), Datentyp Integer, Account soll durch die ID eindeutig identifizierbar sein.

### username

Darf nicht leer sein, Datentyp String, dargestellter Name von Benutzern.

### email

Darf nicht leer sein, Datentyp String, zum anmelden auf der Plattform (und verifizieren des Accounts?).

### password

Darf nicht leer sein, Datentyp String, verschlüsselt gespeichert, zum anmelden auf der Plattform.

### createdate

Darf nicht leer sein, Datentyp datetime, um mögliche Änderungen der Datenstrukturen bei alten Accounts auszugleichen.

## Schedule

### scheduleid

Primär Schlüssel, darf nicht leer sein, (Zahl aufsteigend?), Datentyp Integer, Stundenplan soll durch die ID eindeutig identifizierbar sein.

### expiredate

Datentyp datetime, Stundenplan kann ab einem bestimmten Zeitpunkt nicht mehr gültig sein.

### createdate

Darf nicht leer sein, Datentyp datetime, Zeitpunkt wann der Stundenplan erstellt (und/oder modifiziert?) wurde.

## FAQ

### faqid

Primär Schlüssel, darf nicht leer sein, (Zahl aufsteigend?), Datentyp Integer, FAQ-Beitrag soll durch die ID eindeutig identifizierbar sein.

### question

Darf nicht leer sein, Datentyp String, Frage der FAQ.

### answer

Darf nicht leer sein, Datentyp String, Antwort auf die Frage.

## Rating

### ratingid

Primär Schlüssel, darf nicht leer sein, (Zahl aufsteigend?), Datentyp Integer, Bewertung soll durch die ID eindeutig identifizierbar sein.

### categorie

Darf nicht leer sein, Datentyp String(?), Kategorie die bewertet wurde (z.B. Schwierigkeit, Java-Kenntnisse etc.).

### value

Darf nicht leer sein, Datentyp Float, Gewichtung der Bewertung.

## Module

### moduleid

Primär Schlüssel, darf nicht leer sein, (Zahl aufsteigend?), Datentyp Integer, Modul soll durch die ID eindeutig identifizierbar sein.

### name

Darf nicht leer sein, Datentyp String, Name des Moduls.

### description

Nicht unbedingt verpflichtend(?), Datentyp String, Beschreibung zum Modul.

### weekday 

(wird sehr wahrscheinlich geändert / ausgelagert)
Darf nicht leer sein, Datentyp String, Wochentag an dem das Modul stattfindet.

### startingtime 

(wird sehr wahrscheinlich geändert / ausgelagert)
Darf nicht leer sein, Datentyp time, Uhrzeit wann das Modul startet.

### length 

(wird sehr wahrscheinlich geändert / ausgelagert)
Darf nicht leer sein, Datentyp Float(?), Länge der Veranstaltung.

### active

Darf nicht leer sein, Datentyp Integer (in boolean form?), Gibt an ob ein Modul Aktiv ist.

### dependencies 

(wird sehr wahrscheinlich geändert / ausgelagert)
Datentyp String, Abhängigkeiten die erfüllt sein müssen, dass das Modul aktiv wird.

### tags 

(wird sehr wahrscheinlich geändert / ausgelagert)
Datentyp String, Tags zum filtern nach Modulen.

# Erläuterungen Beziehungen

Hinweis: Siehe Hinweis 

## Account - Schedule

Ein Account kann beliebig viele Stundenpläne erstellen, während ein Stundenplan nur von einem Account erstellt werden kann. Somit liegt der Fremdschlüssel für die Beziehung im Schedule.

## Account - FAQ

Ein Account kann beliebig viele FAQ-Beiträge erstellen, während ein FAQ-Beitrag nur von einem Account aus erstellt werden kann. Somit liegt der Fremdschlüssel im FAQ.

## Account - Rating

Ein Account kann beliebig viele Bewertungen erstellen. Eine Bewertung kommt immer von genau einem Account. Fremdschlüssel liegt somit im Rating.

## Schedule - Module

Ein Modul kann in beliebig vielen Stundenplänen auftauchen, während in einem Stundenplan auch beliebig viele Module auftauchen können. Zur Auflösung der Beziehung muss eine zusätzliche Tabelle erstellt werden, wo die ModulID und die ScheduleID als Fremdschlüssel eingetragen sind.

## FAQ - Module

Ein FAQ-Beitrag ist immer an genau einem Modul gerichtet, während ein Modul beliebig viele FAQ-Beiträge haben kann. Fremdschlüssel liegt somit im FAQ.

## Rating - Module

Eine Bewertung ist immer an genau einem Modul gerichtet, während ein Modul beliebig viele Bewertungen bekommen kann. Fremdschlüssel im Rating.