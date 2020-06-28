# Projekt Aufbau 

Aus Entwickler Sicht wollen wir klare Strukturen schaffen, um im Verlaufe des Projekts einen möglichst cleanen Code zu erreichen. Daher Teilen wir Game-Objekte in Klassen auf, die mal nur ein Objekt,  wie die [Player] Klasse, oder auch mal mehrer Objekte, wie [Interactebels], haben werden. Es muss eine Monster und Interacteble Klasse geben, sowie Eine UI-Maschine, eine Shop-, eine Bibliothek- und natürlich die Antagonisten Klasse.

// Übersichtsdiagramm
## Die Kommunikation
Die Kommunikation zwischen den Klassen erfolgt durch Events, also Subscription von Event-Methoden. Das heißt beispielsweise, dass die Methode [Interacting] vom Spieler ausgelöst wird. Bei der Ausführung der Methode einen Befehl an die Klasse [LoB-Events] geschickt.
```C#
    if (Input.GetButtonDown("Interaction"))
    {
        LOBEvents.current.Interacting();
    }
```
Hier werden alle Subscriber Methoden wie bei einer Postleitstelle verwaltet und dann an die Subskriber die z.B. die [Interacting] Methode subscribed haben weitergeleitet. 
```C#
    public event Action onInteracting;
    public void Interacting()
    {
        if (onInteracting != null)
        {
            onInteracting();
        }
    }
```
Die Event-Funktion [onInteracting()] löst dann eigene Methoden in den jeweiligen Subscriber Klassen aus.

```C#
    LOBEvents.current.onInteracting += BuySelectedItem;

    private void BuySelectedItem()
    {
        
        ...
    }
```

## Klassenstates


Die **[Player]** Klasse hat die Funktion [Bewegung], [Interaction],  [Abbruch] und  [Pausierung]. Außerdem hat sie Variablen für [Hp],  [Defens]  und [Offens] Werte,  sowie ein Inventar für die Artefakte des Spielers. Der Spieler besitzt eine [currentstate] Variable die den Playerstate für einen Switch Case speichert. Es gibt die Playerstates [Kampf], [Bewegen], [Pausierend] und [Shopend].

![](https://github.com/Tom507/LegendOfBachelor/blob/master/Zustandsdiagramm_Spieler_Neu.png)

Die **[Player]** Klasse hat die Funktion [Bewegung], [Interaction],  [Abbruch] und  [Pausierung]. Außerdem hat sie Variablen für [Hp],  [Defens]  und [Offens] Werte,  sowie ein Inventar für die Artefakte des Spielers. Der Spieler besitzt eine [currentstate] Variable die den Playerstate für einen Switch Case speichert. Es gibt die Playerstates [Kampf], [Bewegen], [Pausierend] und [Shopend].

![](https://github.com/Tom507/LegendOfBachelor/blob/master/Zustandsdiagramm_Spieler_Neu.png)

## Interactebel Trigger


Sobalt der [Player] eine [Interaction Box] betritt und dort Die [Interaction] Taste [F] betätigt besitzt die Interactionsbox eine vordefinierte Eigenschafft die bestimmt was infolge der Spieler interaction passiert. Dieses Programmiermodell wurde bei den [Toren] der Burg sowie bei der [Bilbiothek] und dem [Shop] verwendet.

## Bibliothek

Die [Bilbiothek] im Spiel hat das Ziel den spieler auf die Kämpfe außerhalb der Stadt vorzubereiten. Hierzu gibt es in der Stadt eine [Lern-Kommilitonin]. Wenn mit ihr [Interagriet] wird kann der Spieler aus den 4 Fragenbereichen einen Auswählen und die Fragen dort üben ohne Konsequentzen zu fürchten, denn er erhält weder Schaden noch teilt er welchen aus. Der Spieler Kann außerdem mit Hilfe der [Escape] Taste vom Fragen wieder in den Auswahlbischirm gelangen und durch nochmalinge betätigung der Escape taste die Bilbiothek ganz verlassen.


### Das **[Monster]**
Das **[Monster]** hat eine [Animations/Bewegungs] Funktion und ist in der Lage, den [Player] in einen Kampf zu ziehen [Playerstate = [Kampf]]. Andersherum hat auch der [Player] die Möglichkeit, fliehende [Monster] anzugreifen, wenn er ihnen zu nahe kommt. Folglich hat auch die [Monster] Klasse eine [currentstate] Varibale, um den [AIstate] zu speichern. Die Interaktionen der beiden Modelle [Player] und [Monster], oder [Player] und [Shop], erfolgt über [Trigger] und die Funktion [onTriggerEnter] von UNITY. Die [OnTriggerEnter]-Funktion beschreibt, was beim Eintritt in einen Trigger z.B. [PLayer oder [Monster], in diesem bestimmten Fall passiert. Beispielsweise [Monster] trifft auf [Player] --> [Kampf] beginnt.

![Monster Zustandsdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/Zustandsdiagramm_Montser_Neu.png)

### Das Quiz:

Das [Quiz] stellt dem [Player] im Kampf eine Frage. Diese Frage wird vom [Player] entweder richtig oder falsch beantwortet.
Bei richtiger Antwort fügt der [Player] dem [Monster] [Damage] zu, bei falscher Antwort erhält der [Player][Damage].
Die visuelle Umsetzung der beiden Ergebnisse übernimmt die [UIMachine] mit den Funktionen [flashRight()/flashWrong()].
Der Kampf läuft nach beantworteter Frage weiter, durch die Funktion [NextQuestion] wird dem [Player] eine weitere Frage
gestellt.
Tritt nun das Event Kampf-Ende auf, wird die UIMachine zurück auf die GameUI gesetzt und das Quiz wird beendet.
![Quiz Zustandsdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/Zustandsdiagramm_Quiz_Neu.png)

### Das UI:

Das User Interface (UI) von "Legend Of Bachelor" ist in die Bereiche GameUI, QuizUI und ShopUI untergliedert (weitere Bereiche, wie BibliothekUI, folgen).

#### GameUI:
  Das GameUI ist das UI, das der Spieler während er über die Karte läuft sieht. Aktuell beinhaltet es nur den Lebensbalken 
  des Spielers.
  Folgen sollen noch Elemente, die dem Spieler zeigen, wie viele Schlüssel, wie viel Geld und wie viele Erfahrungspunkte 
  er hat.
  Auch ein kleines Inventar für die im Shop gekauften Items soll noch implementiert werden.

#### QuizUI:
  Das QuizUI öffnet sich, sobald ein Monster den Trigger-Radius des Spielers betritt. Zur Zeit werden folgende Elemete 
  eingeschaltet:
  - Lebensbalken des Spielers
  - Lebensbalken des Monsters
  - eine Überschrift
  - die gestellte Frage
  - 4 Antwortmöglichkeiten

  Bei Beantwortung einer Frage werden für jeweils 3 Sekunden folgende Elemente eingeblendet:
  - Frage falsch beantwortet --> Text "Falsch" erscheint
  - Frage richtig beantwortet --> Text "Richtig" und zwei Smilies erscheinen

  Das QuizUI schließt sich erst wieder, wenn:
  1. Alle Fragen beantwortet wurden, bzw. das Monster stirbt
  oder
  2. Der Spieler stirbt.

  Weiterhin soll noch ein UI-Element implementiert werden, das nach dem Quiz anzeigt, was der Spieler gewonnen hat 
  (Erfahrungspunkte, Geld, Schlüssel für Luckes Lair)

#### ShopUI:
  Das ShopUI geht auf, sobald der Spieler in den Trigger vor dem Shop tritt. Folgende UI-Elemente erscheinen:
  - Ein Hinweistext oben links im Eck, in dem steht, wie man ein Item kauft und wie man den Shop wieder verlässt
  - Nachricht "Gekauft!" --> erscheint für 2 Sekunden, sobald der Spieler ein Item gekauft hat
  - Nachricht "Nicht genug Geld" --> erscheint für 2 Sekunden, wenn der Spieler versucht ein Item zu kaufen, für das er 
    nicht genug Geld hat

  Angaben zum Preis der Items sollen noch folgen, sind bisher aber noch nicht implementiert.

![UI Quiz Zustandsdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/ZustandUIMachine.PNG)


Die Kampfinteraktion:
![Sequenzdiagramm](https://github.com/Tom507/LegendOfBachelor/blob/master/Sequence%20Digram.jpg)