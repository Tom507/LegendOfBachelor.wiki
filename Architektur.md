# Projekt Aufbau 

Aus Entwickler Sicht wollen wir klare Stuckturen schaffen um im Verlaufe des Projekt einen Möglichst Cleanen Code zu erreichen. Daher Teilen wir Game-objeckte in Klassen auf die mal nur ein Objekt,  wie die [Player] Klasse mal mehrer Objekte wie [Interactebels] haben werden. Es muss eine Monster und Interacteble Klasse geben, sowie Eine UI-Maschine, eine Shop, eine Bibliotheks und natürlich die Antagonisten Klasse.

// Übersichtsdiagramm
## Die Kommunikation
Die Kommunikation zwischen den Klassen erfolgt durch Events also Subskription von Key-Methoden. Das heißt als Beispiel das die Methode [Interaction] zwar vom Spieler ausgelöst wird also auch die Methode in dieser Klasse steht, jedoch wird schickt die Ausführung der Methode einen Befehl and die Klasse [LoB-Events] hier werden alle Subskription Methoden wie bei einer Postleitstelle verwalltet und dann an die Subskribent die, um beim Beispiel zu bleiben die [Interaction] Methode subskribt haben eine Mitteilung bekommen das diese jetzt ausgeführt wurde. Die Subskribent haben dann eigene befehle was auf den Befehl, der LoB-Event-Klasse, hin zu tun ist.

## Klassenstates


Die ## [Player] Klasse soll die Funktion zur [Bewegung], [Interaction] und  [Pausierung] besitzen. Auch eine  [Abbruch] Funktion soll es geben. Außerdem soll er variablen für [Hp],  [Defens]  und [Offens ] Werte haben,  sowie ein Inventar für die Artefakte Besitzen. // wie funktioniert der Spieler?

Das ## [Monster] soll auch eine [Animations/Bewegungs] Funktion besitzen und in der lage sein  den [Player] in einen Kampf zu ziehen anders herum soll auch der [Player] in der Lage sein fliehende [Monster] anzugreifen wenn er/sie ihnen/ihm zu nahe kommt/kommen. Um das beides zu gewährleisten werden beide Klassen eine [currentstate] Variable erhalten die über einen Switch/case geändert werden kann und so den [Player/ Monster-status] im laufenden Spielframe angibt. Die Interaktionen der Software läuft wie schon erklärt über Subskriptions die Interaktion von Modellen z.B. Player und Shop erfolgt über [Trigger] und die Funktion [onTriggerenter] von UNITY .

//TODO Kilian umschreiben in IST status


Das Monster:
![Monster Zustandsdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/Zustandsdiagramm_Monster.png)
Der Spieler:
![](https://github.com/Tom507/LegendOfBachelor/blob/master/Zust%C3%A4ndeSpieler.png)
Das Quiz:
![Quiz Zustandsdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/Zustandsdiagramm_Quiz.jpg)
Das UI des Quiz:
![UI Quiz Zustandsdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/Zustandsdiagramm_UI_Quiz.PNG)
Die Kampfinteraktion:
![Sequenzdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/Sequence%20Digram.jpg)