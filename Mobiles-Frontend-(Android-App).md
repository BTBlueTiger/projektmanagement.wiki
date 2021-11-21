Auf dieser Seite gibt es eine Einsicht in die Entwicklung des mobilen Frontends, also der Android App.
Diese Seite wird während der Entwicklung ständig aktualisiert.

Im Moment befindet sich die Entwicklung in der Design-Phase. Deshalb gibt es noch nichts zu sehen außer Vorlagen und Entwürfe.

# User Interface

Das UI befindet sich im Moment in Entwicklung, aber erste Vorlagen wurden schon erstellt.

## Struktur

Dieses Diagramm stellt die Navigation in der App dar. Informationen zu den einzelnen Komponenten gibt es weiter unten auf dieser Seite.

![Diagramm der UI-Struktur](https://cdn.discordapp.com/attachments/570719032651808790/911982076931227668/ui_structure.png)

## Themes

Das UI soll einen Light- und einen Darkmode unterstützen.
Die genauen Hintergründe und Schriftfarben wurden noch nicht festgelegt.
Es müssen noch Primär- und Sekundärfarben ausgewählt werden, die der App einen Wiedererkennungswert geben.
Schriftart sollte auch festgelegt werden. Ansonsten wird die Standard-Schriftart benutzt.
Fest ausgesuchte Farben sorgen auch für ein einheitliches Aussehen. Im Idealfall sollen die Farben mit denen aus dem Web-Frontend übereinstimmen.

## Mockups

Für die Hauptseite der Module und den weiterführenden Seiten wurde schon ein Mockup erstellt.
Die Bilder der Mockups enthalten Markierungen und Anmerkungen.
Außerdem sind das alles nur Ideen. Wenn jemand Verbesserungsvorschläge hat, dann bitte sagen.

### Mockup der Modulliste

Diese Ansicht sieht man, wenn man unten in der Navigationsleiste die Module antippt (im Mockup "Dashboard").
Sie soll später filterbar sein nach Studiengang und Semester. Es soll eine benutzerdefinierte Suche geben und
eine Ansicht mit Modulen, die zu dem Studenten passen (etwa wie "Persönlicher Schreibtisch" in ILIAS).

![Bild vom GUI-Mockup der Modulliste](https://cdn.discordapp.com/attachments/570719032651808790/909567639574175836/unknown.png)

Hier wird jedes Modul aufgelistet. Jedes Modul hat ein Symbol (vielleicht streichen wir das), einen Namen (und Abkürzung), einen Vertreter, eine Beschreibung und "Skill-Bewertungen". Zu den Skills später mehr. Hier wird nur der Durchschnitt der zwei am meisten bewerteten Skills angezeigt.

### Mockup eines ausgewählten Moduls

Wenn man eines der Module antippt, landet man auf dieser Seite. Dieses Beispiel nimmt das OOP-Modul.
Die Seite ist scrollbar, da sie etwas länger ist. Dadurch wurde das Bild in zwei Teile geteilt. Das erste Bild ist der obere Teil der Seite und
das zweite Bild ist der untere Teil der Seite.

![Bild vom GUI-Mockup eines ausgewählten Moduls](https://cdn.discordapp.com/attachments/570719032651808790/909567663091646524/unknown.png)
![Bild vom GUI-Mockup eines ausgewählten Moduls (gescrollt)](https://cdn.discordapp.com/attachments/570719032651808790/909567682418966558/unknown.png)

Die obere Beschreibung innerhalb des Mockups ist derselbe Text wie in der Modulliste, nur diesmal ausgeschrieben.
Da drunter kommen Eckdaten, wovon manche Benutzerdefiniert sind (vom Modulersteller erstellt) und manche immer existieren.

Danach kommen die Inhalte. Der Inhalte-Abschnitt listet die Kurse des Moduls auf. Kurse sind Untereinheiten des Moduls.
Am Beispiel OOP ist ein Kurs die Vorlesung und ein anderer Kurs das Praktikum. Diese werden mit CardViews dargestellt, welche sich von horizontal scrollen lassen.
Jeder Kurs hat eine kurze Beschreibung und wieder Eckdaten nach demselben Prinzip wie eben.
Die "Immer am"-Zeile zeigt den Tag und die Uhrzeit an, wann der Kurs wöchentlich stattfindet.
Bei der Erstellung des Mockups habe ich nicht berücksichtigt, dass ein Kurs an mehreren Zeiten stattfinden kann.
Hier kommen also später mehr Daten hin. Evtl. anders dargestellt, damit es kompakter ist.

*Ein Problem mit den Zoom-Daten*<br>
Die benutzerdefinierten Daten sind Daten, die Studenten für sich persönlich hinzufügen können. Die entsprechende Schaltfläche wird noch hinzugefügt.
Evtl. sollten Zoom-Daten nicht benutzerdefiniert sein. Aber da die App öffentlich zugänglich ist, ist das erst mal eine Lösung, damit nicht irgendwelche Leute an die Zoom-Daten kommen, die nicht im Modul sind. Man könnte überlegen, die App mit der/den Hochschule/n zu verbinden, sodass Benutzer ihre Hochschul-Daten eingeben, aber dann muss die Hochschule die App "benutzen", damit das geht. Oder der Dozent macht das Modul passwortgeschützt, sodass nur Studenten mit einem Passwort in das Modul schauen können und die Zoom-Daten sehen (Passwort z.B. in der Vorlesung geteilt). Das ist vorteilhaft, da auch andere Daten evtl. nur die richtigen Studenten angehen. Das würde auch die Ansicht evtl. verschönern.

Mit der Schaltfläche "Zur Kursansicht" öffnet sich die Kursansicht, die mehr Details zu den Kursen zeigt.

Ganz unten auf der Seite sieht man die Bewertungen von Studenten / Dozenten.
Diese sollen Erfahrungen mit dem Modul teilen.
Jede Bewertung hat einen optionalen Text und eine Bewertung von "Skills", die von dem Modul gefordert werden.
In dem Mockup zum Beispiel findet die bewertende Person, dass die Logik-Fähigkeit ganz gut gefordert wird und dass die Java-Fähigkeit ein wenig gefordert wird. Welche Skills bewerten werden, ist den bewertenden selbst überlassen. Es müssen nicht alle Skills bewertet werden. Die Skills, die bewertet werden können, sind aber festgelegt. Jeder Skill hat ein Symbol, eine Farbe und einen Namen.
Die Bewertungen sind auch wie die Kurse horizontal scrollbar.
Über den Bewertungen wird der Durchschnitt aller Bewertungen angezeigt.

### Kursansicht

Auf diese Seite gelangt man, wenn man die "Zur Kursansicht"-Schaltfläche auf der Modulseite antippt.
Hier werden alle wichtigen Informationen zu einem Kurs angezeigt.

![](https://cdn.discordapp.com/attachments/570719032651808790/909575889883369523/unknown.png)

Hier werden, wie in der Vorschau, alle wöchentlichen Termine angezeigt. Hier kommt später eine schönere Kalender-Ansicht hin.
Weiter unten gibt es eine "Roadmap". Dort werden alle wichtigen Termine aufgelistet. Falls für alle Kalenderwochen Termine vorhanden sind, wird die aktuelle Kalenderwoche markiert. Alle Termine sind ausklappbar und zeigen weitere Informationen, wie zum Beispiel eine kurze Beschreibung oder ein Link zu einer ILIAS-Aufgabe.

### Mockup des FAQ-Bereichs

Neben der Modulliste gibt es noch einen FAQ-Bereich. Diesen erreicht man, indem man unten in der Navigationsleiste auf die FAQ-Schaltfläche tippt.
Hier findet man am Anfang der Seite ein Inhaltsverzeichnis aller Fragen und Antworten. Weiter unten sind alle Fragen und Antworten aufgelistet, wie in dem ersten Bild zu sehen ist. Das Inhaltsverzeichnis besteht aus Kategorien und den Fragen. Jede Frage ist einer Kategorie zugeordnet. Tippt man auf eine Kategorie, wird sie aufgeklappt und die Fragen in dieser Kategorie werden aufgelistet. Tippt man auf eine der erschienenen Fragen, wird die App automatisch so weit nach unten scrollen, bis man die Frage erreicht hat. Unter der Frage steht dann ein Antworttext. Man könnte überlegen, anstatt nach unten zu scrollen auch eine neue Seite zu öffnen, in der die Frage angezeigt wird. Das würde die Seite übersichtlicher machen, wenn es zu viele Fragen gibt.

Tippt man oben auf die "Frage einreichen"-Schaltfläche, gelangt man zu dem Formular, mit welchen man eine neue Frage einreichen kann. Das Formular ist ziemlich selbsterklärend.
Wenn man auf "Einreichen" tippt, wird die Frage für Administratoren sichtbar. Administratoren haben eine Liste der eingereichten Fragen und überprüfen diese regelmäßig. Wenn sie der Meinung sind, dann eine Frage in die FAQ aufgenommen werden kann, können sie diese Frage ggf. abändern und dann in die FAQ mit aufnehmen. Fragen, die nicht aufgenommen werden sollen, können von den Administratoren gelöscht werden.

![Bild des FAQ-Bereichs](https://cdn.discordapp.com/attachments/570719032651808790/911968790269538334/faq1.png)
![Bild des Einreichsformulars für FAQ](https://cdn.discordapp.com/attachments/570719032651808790/911968790915448912/faq2.png)