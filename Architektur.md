# Projekt Aufbau 

Aus Entwickler Sicht wollen wir klare Stuckturen schaffen um im Verlaufe des Projekt einen Möglichst Cleanen Code zu erreichen. Daher Teilen wir Game-objeckte in Klassen auf die mal nur ein Objekt,  wie die [Player] Klasse mal mehrer Objekte wie [Interactebels] haben werden. Es muss eine Monster und Interacteble Klasse geben, sowie Eine UI-Maschine, eine Shop, eine Bibliotheks und natürlich die Antagonisten Klasse.

// Übersichtsdiagramm
## Die Kommunikation
Die Kommunikation zwischen den Klassen erfolgt durch Events also Subskription von Key-Methoden. Das heißt als Beispiel das die Methode [Interaction] zwar vom Spieler ausgelöst wird also auch die Methode in dieser Klasse steht, jedoch wird  bei der Ausführung der Methode einen Befehl and die Klasse [LoB-Events] geschickt. Hier werden alle Subskription Methoden wie bei einer Postleitstelle verwalltet und dann an die Subskribent die, um beim Beispiel zu bleiben die [Interaction] Methode subskribt haben eine Mitteilung bekommen das diese jetzt ausgeführt wurde. Die Subskribent-Funktion löst dann eigene Methoden in den jeweiligen Subskriber KLassen aus,
## Klassenstates


Die **[Player]** Klasse hat die Funktion [Bewegung], [Interaction],  [Abbruch] und  [Pausierung]. Außerdem hat sie variablen für [Hp],  [Defens]  und [Offens ] Werte,  sowie ein Inventar für die Artefakte Besitzen. Der spieler besitzt eine [currentstate] variable die den Playerstate für einen Switch case Speichert. Es gibt die PLayerstates [Kampf], [Bewegen], [Pausierend] und [Shopend].

![](https://github.com/Tom507/LegendOfBachelor/blob/master/Zustandsdiagramm_Spieler_Neu.png)

Das **[Monster]** hat auch eine [Animations/Bewegungs] Funktion und ist in der lage den [Player] in einen Kampf zu ziehen [Playerstate = [Kampf]] anders herum hat auch der [Player] die Möglichkeit fliehende [Monster] anzugreifen wenn er ihnen zu nahe kommt. Demnach hat auch die [Monster] Klasse eine [currentstate] Varibale um den [AIstate] zu speichern. Die Interaktionen der beiden Modelle [Player] und [Monster] oder [Player] und [Shop] erfolgt über [Trigger] und die Funktion [onTriggerenter] von UNITY .Die [OnTriggerenter]-Funktion beschreib was beim eintritt eines Triggers z.B. [PLayer oder [Monter] in diesem bestimmten Fall passiert z.B. [Monster] trift auf [Player] [Kampf] beginnt.

![Monster Zustandsdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/Zustandsdiagramm_Montser_Neu.png)

Das Quiz:

// TODO: Luis Text für quiz verfassen
![Quiz Zustandsdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/Zustandsdiagramm_Quiz_Neu.png)
Das UI des Quiz:


![UI Quiz Zustandsdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/ZustandUIMachine.PNG)


Die Kampfinteraktion:
![Sequenzdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/Sequence%20Digram.jpg)