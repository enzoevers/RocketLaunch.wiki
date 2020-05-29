<img src="uploads/e3db1b8abe1688dfbb0f3dce71dc6661/arduino-2168193_640.png" alt="Arduino Uno" height="250px">

# Content
- [Tools & libraries](#Tools & libraries)
    - [Tools](#Tools)
    - [Libraries](#Libraries)
- [Code](#Code)
    - [Overview](#Overview)
    - [Seriële communicatie](#Seriële communicatie)
    - [User interface](#User interface)
    - [Scorebord aansturing](#Scorebord aansturing)
    - [Game control](#Game control)

<a name="Tools & libraries"></a>
# Tools & libraries
<details> 
<summary>Klik om uit te vouwen</summary>

<a name="Tools"></a>
## Tools
Voor RocketLaunch is de [Arduino IDE](https://www.arduino.cc/en/Main/Software) (Integrated Development Environment) gebruikt.

![ArduinoIdeLeeg](uploads/a8c52433608611dbfbb12dd46d276d8b/ArduinoIdeLeeg.PNG)

<a name="Libraries"></a>
## Libraries
Voor RocketLaunch is de [FastLED](http://fastled.io/) libary gebruikt. Deze library is te downloaden via de Arduino IDE door de klikken op **Schets > Bibliotheek gebruiken > Bibliotheken beheren**. Daarna zie je het venster zoals hieronder. Zoek naar FastLED. Wanneer je deze in de lijst hebt gevonden installeer je de library.

![IdeBibliotheekBeheren](uploads/32c4ae576033e3cdf0b69ee61af93f0f/IdeBibliotheekBeheren.PNG)

Om de FastLed library te gebruiken voeg je boven aan je code de volgende regel toe:

```cpp
#include <FastLED.h>
```

Voorbeelden van het gebruik van de Library zijn te vinden in **Bestand > Voorbeelden > FastLED**. Het kan zijn dat je de Arduino IDE opnieuw moet openen na het installeren van de library om de voorbeelden te kunnen zien.

</details>

<a name="Code"></a>
# Code
<details> 
<summary>Klik om uit te vouwen</summary>

<a name="Overview"></a>
## Overview
Hieronder zie je de globale structuur van het programma op de Arduino. Wanneer je wat grotere programma's gaat maken is het handig om het in **klassen** op te delen. Een klas is eigenlijk de blauwdruk van een object. Het zorgt er voor dat je code overzichtelijk en onderhoudbaar is.

In het klassen diagram zie je ook dat elke klas een bepaalde kleur heeft. Dit is om duidelijk te maken welke klassen samen een bepaalde verantwoordelijk hebben.

De klas **RocketLaunch** zit aan de top en houd zorgt er voor dat de data van de ene klas op de juiste manier aan de ander klas wordt gegeven.

![ClassDiagram_simpel](uploads/a8112e48f2ba218ead7eb1a2ae625319/ClassDiagram_simpel.png)

### Callbacks

<a name="Seriële communicatie"></a>
## Seriële communicatie
![ClassDiagram_Communicatie](uploads/0f8d325cf370b9655e34343f71edc242/ClassDiagram_Communicatie.png)

### Low-level en High-level
Voor de Seriële communnicatie wordt gebruik gemaakt van een *low-level* data handler en een *high-level* data handler. Deze levels hebben niks met moeilijkheid te maken, maar met hoe dicht ze op de hardware werken. Hoe dichter op de hardware, hoe lager level.

In de low-level code (de **SerialCom** klasse) wordt de ontvangen data ingelezen. Er wordt gezocht naar het begin en einde van een bericht met de *start en stop karakters* (meer info hierover is te vinden op de [Systeem werking](systeem-werking#het-protocol-van-rocketlaunch) pagina). Wat er in dit bericht staat is voor de **SerialCom** klasse niet interessant.

In de high-level code (de **MicroBitCommunication** klasse) is het echter wel interessant wat er in het bericht staat. De **MicroBitCommunication** klasse krijgt de data van een compleet bericht van de SerialComm klasse. De MicroBitCommunication klasse gaat het [protocol](systeem-werking#het-protocol-van-rocketlaunch) loslaten op de data om er achter te komen wat er gedaan moet worden.

### De ITransport interface

Tussen de **SerialCom** en **MicroBitCommunication** klassen zit een **interface** (**ITransport**). Deze interface zorgt er voor dat het voor de **MicroBitCommunication** klas niks uitmaakt waar het de data van krijgt (UART, WiFi, Bluetooth, etc.). MicroBitCommunication gebruikt dus deze interface. De **SerialCom** klas implementeerd de ITransport interface. Dit houdt in dat SeriaComm de functies van ITransport implementeerd op een manier die er voor zorgt dat de UART hardware van de Arduino gebruikt wordt. Stel we zouden willen dat de Arduino en Micro:Bit via Bluetooth of WiFi zouden gaan communiceren, dan moet er een nieuwe klasse gemaakt worden dit de ITransport interface implementeert op een manier die de Bluetooth of WiFi hardware gebruikt.

<a name="User interface"></a>
## User interface
De **UserInterface** klasse is verantwoordelijk voor het inlezen van de knoppen en switches die de spelers kunnen gebruiken.

![ClassDiagram_UserInterface](uploads/9ec85a234e875f206db3161df032ead6/ClassDiagram_UserInterface.png)

Naast de constructor heeft de UserInterface klasse maar één functie die kan worden aangeroepen vanuit een ander deel van het programma. De **update()** functie. Deze functie kijkt of de start/reset knop korter of langer dan 1 seconden is ingedrukt. Als het korter dan een seconden is ingedrukt betekent dit dat het spel gestart moet worden. Als het langer dan een seconden is ingedrukt moet het spel worden afgesloten/gereset.

Als het spel gestart moet worden dan leest de Arduino of the switch voor het aantal spelers op 1 of 2 spelers staat en op welke game mode de switch voor de verschillende game modes staat. Deze informatie wordt dan gestuurd naar het stukje van het programma dat alles aan elkaar knoopt (de RocketLaunch namespace).

<a name="Scorebord aansturing"></a>
## Scorebord aansturing
![ClassDiagram_Scoreboard](uploads/ec4c777cc94017019314d6fb29ce4e17/ClassDiagram_Scoreboard.png)

<a name="Game control"></a>
## Game control
![ClassDiagram_GameControl](uploads/27435b234c0695a5ebcf09f4d78170c6/ClassDiagram_GameControl.png)

</details>