We use the following Objects:

## coursepass | Durchgangsobjekt
The coursepass Object represents a Timeframe in which a specific course of study is lectured. 

## cplesu | coursepass, lecturer, subject | Durchgangsobjekt, Dozent, Fach
This Objecte represents a Subject which is lectured by a lecturer and is bond to a coursepassobject. It also contains a counter how often it should be hold within a coursepass.

## lecturer | Dozent
Represents a Lecturer, a real Person.
 
## subject | Fach 
Different Subjects

## course of study | Jahrgang 
A Course, i.E. Trainees 2022

## studie section | Studienabschnitt
A Course can have differend studie sections.

## location | Ort
If there are multiple locations (not Rooms) where the subject could be lectured, this Object represents the room.

## room | Raum
This Object represents a room within a location.

## resourcemanager | Resourcenmanager
This Object is accountable for managin the timetable. it will decide when and where the subject is hold.