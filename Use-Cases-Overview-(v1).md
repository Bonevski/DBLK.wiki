Die aktuelle Version ist hier zu finden [Use Cases Overview v2](https://github.com/Bonevski/DBLK/wiki/Use-Cases-Overview-(v2)).


### Dokumentation Use Case Diagramm und Detailed Primary Use Cases

Die Ermittlung der Use Cases und die Verständigung auf Primary Use Cases erfolgte gemeinsam. Dabei wurde diskutiert, welche Akteure und Use Cases es geben soll und welcher User was Ausführen darf. Danach einigten wir uns auf vier Primary Use Cases. 

Das [Use.Case.Diagramm-1.pdf](https://github.com/Bonevski/DBLK/files/8672891/Use.Case.Diagramm-1.pdf) wurde nach den Regeln aus der Vorlesung (SE03_RE_II) erstellt und Die Detailed Primary Use Cases entlang der Angaben in der Übung (LAB04_RE_II). Aus dem zur Verfügung gestellten Beispiel Add Job wurde nichts übernommen, da die gewählten Use Cases deutlich einfacher gehalten sind.


![Use Case Diagramm](https://user-images.githubusercontent.com/95695977/167938616-ef035d21-feb6-4f4a-9eb2-2d2e7eb1e3cd.png)

***
## **Detailed Primary Use Cases**

    - << anzeige Räume (alle) >>
    - << buche Raum >>
    - << storniere Raum >>
    - << administriere Server >> (Name ggf. noch ändern)
   


**<< anzeige Räume (alle) >>**

Name:
anzeige Räume (alle)

Goal:
alle vorhanden Räume sollen mit heutigem Buchungsstatus angezeigt werden (Blockweise)

Actors:
unregistrierter Nutzer, registrierter Nutzer, Admin (registrierter Nutzer)

Trigger:
„Räume“ wird abgerufen

Basic Flow:
Nutzer startet die Applikation und navigiert zu Räume
eine Auflistung dieser folgt

Alternative Flows:  -

Quality Requirements and Constraints:
zügige, korrekte und leserliche Ausgabe 

***

 
**<< buche Raum >>**

Name:
buche Raum

Goal:
Ein Raum soll Blockweise buchenbar sein

Actors:
registrierter Nutzer, Admin 

Trigger:
Nutzer gibt eine Buchungsanfrage ein

Basic Flow:
Nutzer startet die Applikation und navigiert zu Raeume, nachdem diese angezeigt werden können dort  freie Blöcke gebucht werden
es folgt eine Buchungsbestätigung

Alternative Flows:  -Buchung über Raumnummer und Blocknummer

Failed End Condition:
Raum ist zur gewünschten Zeit bereits gebucht  Fehler-Ausgabe

Quality Requirements and Constraints:
zügige, korrekte und leserliche Ausgabe 

***
 
**<< storniere Raum >>**

Name:
storniere Raum

Goal:
Ein gebuchter Raum soll Blockweise stornierbar sein

Actors:
registrierter Nutzer, Admin 

Trigger:
„stornieren“ soll angeklickt werden 

Basic Flow:
Nutzer startet die Applikation und navigiert zu Räume, nachdem diese angezeigt werden können dort gebuchte Raeume stornieren werden
es folgt eine Stornierungsbestätigung

Alternative Flows:  -Stornierung über Raumnummer und Blocknummer


Quality Requirements and Constraints:
zügige, korrekte und leserliche Ausgabe 

***

**<< administriere Server >>**

Name:
administriere Server

Goal:
Adminzugang

Actors:
Admin 

Trigger:
Login authentifiziert als Admin

Basic Flow:
Alle Funktionen sind von dem Admin nutzbar und Eingaben überschreibbar.
Weiterhin können neue Räume angelegt oder vorhandene entfernt werden. 

Quality Requirements and Constraints:
Nur befugten Zugriff gestatten


[Back to First Submission](https://github.com/Bonevski/DBLK/wiki/First-Submission)
