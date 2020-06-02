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

<a name="Seriële communicatie"></a>
## Seriële communicatie
![ClassDiagram_Communicatie](uploads/0f8d325cf370b9655e34343f71edc242/ClassDiagram_Communicatie.png)
##

### Low-level en High-level code
Voor de Seriële communnicatie wordt gebruik gemaakt van een *low-level* data handler en een *high-level* data handler. Deze levels hebben niks met moeilijkheid te maken, maar met hoe dicht ze op de hardware werken. Hoe dichter op de hardware, hoe lager level.

In de low-level code (de **SerialCom** klasse) wordt de ontvangen data ingelezen. Er wordt gezocht naar het begin en einde van een bericht met de *start en stop karakters* (meer info hierover is te vinden op de [Systeem werking](systeem-werking#het-protocol-van-rocketlaunch) pagina). Wat er in dit bericht staat is voor de **SerialCom** klasse niet interessant.

In de high-level code (de **MicroBitCommunication** klasse) is het echter wel interessant wat er in het bericht staat. De **MicroBitCommunication** klasse krijgt de data van een compleet bericht van de SerialComm klasse. De MicroBitCommunication klasse gaat het [protocol](systeem-werking#het-protocol-van-rocketlaunch) loslaten op de data om er achter te komen wat er gedaan moet worden.

### De ITransport interface

Tussen de **SerialCom** en **MicroBitCommunication** klassen zit een **interface** (**ITransport**). Deze interface zorgt er voor dat het voor de **MicroBitCommunication** klas niks uitmaakt waar het de data van krijgt (UART, WiFi, Bluetooth, etc.). MicroBitCommunication gebruikt dus deze interface. De **SerialCom** klas implementeerd de ITransport interface. Dit houdt in dat SeriaComm de functies van ITransport implementeerd op een manier die er voor zorgt dat de UART hardware van de Arduino gebruikt wordt. Stel we zouden willen dat de Arduino en Micro:Bit via Bluetooth of WiFi zouden gaan communiceren, dan moet er een nieuwe klasse gemaakt worden dit de ITransport interface implementeert op een manier die de Bluetooth of WiFi hardware gebruikt.

<a name="User interface"></a>
## User interface
![ClassDiagram_UserInterface](uploads/9ec85a234e875f206db3161df032ead6/ClassDiagram_UserInterface.png)
##

De **UserInterface** klasse is verantwoordelijk voor het inlezen van de knoppen en switches die de spelers kunnen gebruiken.

Naast de constructor heeft de UserInterface klasse maar één functie die kan worden aangeroepen vanuit een ander deel van het programma. De **update()** functie. Deze functie kijkt of de start/reset knop korter of langer dan 1 seconden is ingedrukt. Als het korter dan een seconden is ingedrukt betekent dit dat het spel gestart moet worden. Als het langer dan een seconden is ingedrukt moet het spel worden afgesloten/gereset.

Als het spel gestart moet worden dan leest de Arduino of the switch voor het aantal spelers op 1 of 2 spelers staat en op welke game mode de switch voor de verschillende game modes staat. Deze informatie wordt dan gestuurd naar het stukje van het programma dat alles aan elkaar knoopt (de RocketLaunch namespace).

Hieronder zie je eerst een afbeelding waarin het signaal van de knop wordt weergegeven voor verschillende situaties. Daaronder zie je de code die bepaald wat er met dit signaal moet gebeuren. In de afbeelding en de code zie je bijvoorbeeld dat m_startCallback wordt aangeroepen waneer het signaal eerst laag is geweest en daarna, binnen 1 seconden, weer hoog. Wanneer de knop echter ingedrukt blijft zal eenmalig een m_resetCallback worden aangeroepen.

![UserInterfaceStartResetKnop](uploads/dcafbed1cd3ffa8a71eb2451649c5af5/UserInterfaceStartResetKnop.png)

```cpp
void UserInterface::update()
{
  const bool buttonState = digitalRead(m_startResetPin);
  const long currentMillis = millis();

  // Button is pressed down but not yet released
  if ((m_lastButtonState == HIGH) && (buttonState == LOW))
  {
    m_btnChangeTimestampMs = currentMillis;
    m_sentReset = false;
  }
  // Button is still pressed.
  // Check if it is pressed for longer than the reset time threshold
  // This approach makes sure that you don't have to release the button in order to reset the system
  else if ((m_lastButtonState == LOW) && (buttonState == LOW) && (m_sentReset == false))
  {
    if ((currentMillis - m_btnChangeTimestampMs) > m_startResetBtnPressThresholdMs)
    {
      m_resetCallback();
      m_sentReset = true;
    }
  }
  // Button was released
  // Check if the button was released withing the start time threshold
  else if ((m_lastButtonState == LOW) && (buttonState == HIGH))
  {
    if ((currentMillis - m_btnChangeTimestampMs) <= m_startResetBtnPressThresholdMs)
    {
      m_startCallback(getPlayerCountSelection(), getGameModeSelection());
    }
  }

  m_lastButtonState = buttonState;
}
```

<a name="Scorebord aansturing"></a>
## Scorebord aansturing
![ClassDiagram_Scoreboard](uploads/ec4c777cc94017019314d6fb29ce4e17/ClassDiagram_Scoreboard.png)
##

Het aansturen van het scorebord is het grootste deel van de code op de Arduino. De LED matrix die je hieronder ziet wordt gebruikt voor het scorebord. 

<img src="uploads/0e7937a8fc0cff4b9e515142179a9376/WS2812BFLEX-32X8_1-1000x1000.jpg" alt="WS2812BFLEX-32X8" height="500px">

### Indexering
Eigenlijk is deze matrix een opgevouwen LED strip zoals hieronder is te zien. De pijlen die je daar ziet geven aan hoe de LED strip loopt.

```
     c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
     0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2 2 2 3 3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
     - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
 r0 |0 → ↓                                                          |
 r1 |↓ ↑ ↓                                                          |
 r2 |↓ ↑ ↓                                                          |
 r3 |↓ ↑ ↓                                                          |
 r4 |↓ ↑ ↓                                                          |
 r5 |↓ ↑ ↓                                                          |
 r6 |↓ ↑ ↓                                                          |
 r7 |7 ↑ →                                                          |
     - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```
Wat dit betekent is dat er eerste een berekening gedaan moet worden om van een bepaalde X en Y coördinaat (2D) naar een 1D index te gaan.

Als je het ledje op rij (Y) 3 en kolom (X) 0 wilt aansturen zal je index 3 van de LED strip moeten hebben. Wil je het LEDje op rij (Y) 3 en kolom (X) 1 aansturen, dan zal je index 12 van de LED strip moeten hebben.

Voor de configuratie van de LED matrix zoals die van RocketLaunch is de volgende berekening nodig zoals hieronder is te zien. Als eerst wordt gekeken hoeveel LEDjes er in ieder voor de aan te sturen LED zitten. Dit wordt gedaan door:

1. De geselecteerde kolom te vermenigvuldigen met het aantal rijen in een kolom.
    - Dit kan omdat de index altijd bij 0 begint. Als je een LEDje in de tweede kolom (index 1) wilt aansturen dan zijn er in ieder geval 8 LEDjes (1 * 8) voor in de eerdere kolommen (aangezien een kolom 8 rijen heeft). Als je een LEDje in de derde kolom (index 2) dan zijn er in ieder geval 16 LEDjes (2 * 8) voor in de eerdere kolommen. En als je iets in de eerste kolom (index 0) wilt aansturen zijn er in ieder geval 0 LEDjes (0 * 8) voor in de eerdere kolommen.
2. Omdat bij even kolommen de LEDjes bovenaan beginnen en bij oneven kolommen onderaaan, kan er een if-statement worden gebruikt. Als een kolom even is dat wordt de gekozen rij gewoon opgeteld bij de index die berekend was in stap 1. Bij een oneven kolom wordt het omgekeerde gedaan. Als een LEDje op rij 3 aangestuurd moet worden in kolom 1 (oneven kolom) dan wordt het verschil tussen de gekozen rij en de hoogste rij index berekend. Voor dit verschil bij de berekende index van stap 1 op te tellen krijg de juiste index van de X en Y coördinaten.

Voorbeelden (in ieder kolom zitten 8 rijen):
- **X=0, Y=0 -> index = 0**
    1. index = X * 8 = 0 * 8 = 0
    2. Is X (0) even? Ja. -> index = index + Y = 0 + 0 = 0
- **X=1, Y=0 -> index = 15**
    1. index = X * 8 = 1 * 8 = 8
    2. Is X (1) even? Nee. -> index = index + ((8 - 1) - Y) = 8 + (7 - 0) = 15
- **X=1, Y=7 -> index = 8**
    1. index = X * 8 = 1 * 8 = 8
    2. Is X (1) even? Nee. -> index = index + ((8 - 1) - Y) = 8 + (7 - 7) = 8
- **=2, Y=3 -> index = 19**
    1. index = X * 8 = 2 * 8 = 16
    2. Is X (2) even? Ja. -> index = index + ((8 - 1) - Y) = 16 + 3 = 19

```cpp
size_t linearIndex = column * numRows;

if ((column % 2) == 0)
{
    // Columns with an even index
    linearIndex += row;
}
else
{
    // Columns with an uneven index
    linearIndex += ((numRows - 1) - row);
}
```

### Sprites
Sprites zijn 2D afbeeldingen die (vroeger) vaak in games werken gebruikt. Door meerdere sprites achter elkaar te laten zien die op elkaar lijken maar net een andere positionering van het object hebben kan je het laten lijken of het object echt beweegt. Hieronder zie je bijvoorbeeld meerdere sprites die redelijk op elkaar lijken. 

![marioKartSprites](uploads/0b57780750adb36efa9ca329cde7fdff/marioKartSprites.gif)

In RocketLaunch worden ook sprites gebruikt. Dit is dan niet om iets te laten bewegen, maar om iets te laten zien wat stilstaat. De score. Hierondere zie je de sprites van de getallen. Deze sprites staan in het geheugen van de Arduino en kunnen op het scorebord worden getoond.

Elke sprite is de grootte van 5 pixels/LEDjes hoog en 3 pixels breed. De zwarte blokjes zijn de pixels van de sprite die op het scoreboard moeten worden geschreven. De transparante blokjes nemen de kleur van de achtergrond van het scorebord aan.

<img src="uploads/9c6bab864570c84c53b5a08a89524b8a/NumericSpritesMetAchtergrond.png" alt="NumericSpritesMetAchtergrond" height="500px">

Om de data van een sprite te definiëren wordt de volgende code gebruikt. Wat je ziet is dat er een struct is gemaakt die de data van een sprite bijhoudt. Deze struct wordt voor alle karakters/cijfers gevuld met data. De data is de grootte van de sprite (in pixels/LEDs), de kleur en de sprite mask. De sprite mask is hetgeen wat bepaald welke pixels transparant zijn of niet (0: transparant; 1: niet transparant).

De sprite mask is een 1D array, echter wordt er een 2D sprite in gedefinieerd. Dit kan omdat elk item van de array een bepaald aantal bits heeft (8 bits in het geval van een uint8_t type). Door niet de het item in het geheel een waarde te geven maar te definiëren welke bits van het item 0 en 1 moeten zijn kan je dus 8x zo veel data opslaan (mits je alleen een 0 en 1 gebruikt).

```cpp
struct Sprite
{
  MatrixUtil::XY spriteSize;
  CHSV colorHSV;

  // Bitmask per row
  // A sprite may only have a maximum of 8 columns to reduce memory usage
  uint8_t* spriteMask; 
};

//-----
// character_1_Sprite
const uint8_t character_1_SpriteWidth = 3;
const uint8_t character_1_SpriteHeight = 5;

const uint8_t character_1_SpriteMask[character_1_SpriteHeight] =
{

  0b010,
  0b110,
  0b010,
  0b010,
  0b111
};

const Sprite character_1_Sprite
{
  {character_1_SpriteWidth, character_1_SpriteHeight},
  CHSV(HSV_RAINDBOW_RED, 255, 255),
  character_1_SpriteMask
};
//-----

//-----
// character_2_Sprite
const int8_t character_2_SpriteWidth = 3;
const int8_t character_2_SpriteHeight = 5;

const uint8_t character_2_SpriteMask[character_2_SpriteHeight] =
{

  0b010,
  0b101,
  0b001,
  0b010,
  0b111
};

const Sprite character_2_Sprite
{
  {character_2_SpriteWidth, character_2_SpriteHeight},
  CHSV(HSV_RAINDBOW_RED, 255, 255),
  character_2_SpriteMask
};
//-----

//
// Hetzelfde voor de andere cijfers
// 
```

Om de positie van de sprites op het scorebord te bepalen word de pixel linksboven als pixel 0 gezien (net zoals bij de indexering van de LEDs op het scorebord). Als pixel 0 van de sprite op bijboorbeeld een negatieve X of Y coördinaat wordt wordt dat wordt maar een deel van de sprite op het scorebord getoond.

### SpriteViewer klas
De SpriteViewer heeft the verantwoordelijkheid om een sprite om een bepaalde plek, met een bepaalde kleur, op het scorebord te plaatsen.

De constructor van de SpriteViewer klas krijgt een kopie van de de sprite data en een pointer naar de data voor het scorebord. De reden dat de meegegeven sprite een kopie is en geen pointer is zodat er meerdere van dezelfde sprites op het scorebord kunnen staan, zonder dat de aanpassing van de kleur van de ene sprite invloed heeft op de andere sprite. Dit betekend dus ook dat voor elke losse sprite een SpriteViewer object gemaakt wordt.

Het is echter niet nodig om de SpriteViewer instantie in leven te houden voor de gehele tijd dat de sprite op het scorebord moet staan. Zodra de data van de sprite naar het scoreboard is geschreven (dus naar de pointer van de matrix) met de **setSpriteOnScreen()** functie staat de data in de pointer en kan de SpriteViewerInstantie verwijderd worden.

### Animaties
Er zijn een aantal verschillende animaties in RocketLaunch. Zo zijn er bijvoorbeeld animaties voor het starten en stoppen van het spel en voor wanneer het systeem idle is. Niet elke animatie duurt even lang en heeft ook niet evenveel frames. Voor de animaties wordt gebruik gemaakt van een **'frame counter'**. Dit wil zeggen dat in het programma weet hoeveel frames een animatie heeft. Ook weet het programma hoe lang een animatie moet duren. Door de duratie te delen door het aantal frames weet het programma hoelang een frame moet worden getoond.

Telkens wanneer de state van het systeem veranderd (bijvoorbeeld van idle naar start) wordt de lengte van een frame opnieuw berekent. Telkens als de **update()** functie van de Scoreboard klasse wordt aangeroepen wordt er gekeken of het al tijd is om een nieuwe frame te laten zien. Als het inderdaad tijd is dan wordt de frame counter met eentje opgehoogd en wordt de nieuwe frame naar het scherm geschreven. Wanneer een animatie klaar is (alle frames van de animatie zijn getoond) wordt de counter weer terug gezet naar 0 om opnieuwe de animatie te laten zien. Wanneer een frame klaar is wordt ook een signaal gegeven aan de rest van het programma om te laten weten van een animatie ronde klaar is. Meer hierover in het stukje over [Game control](#Game control).

Hieronder zie je de start animatie en daaronder de losse frames.

![StartAnimatieScorebord_compressed](uploads/26e32cb77fafd7e9cde7ba2e8c49a3bb/StartAnimatieScorebord_compressed.mp4)

![AnimatieFrames](uploads/e6e1412aab7ced8cbb2f312cb6937c9b/AnimatieFrames.png)

<a name="Game control"></a>
## Game control
![ClassDiagram_GameControl](uploads/27435b234c0695a5ebcf09f4d78170c6/ClassDiagram_GameControl.png)
##

Het grootste gedeelte van het programma is opgezet zodat alles wordt gemanaged door een centrale loop. Dit zorgt er voor dat alle actie/reactie gebeurtenissen makkelijk gemanaged kunnen worden.

![ClassDiagram_MainFlow](uploads/f2fdb74e021ecd1a0fe9f16ac6856d4e/ClassDiagram_MainFlow.png)

Wanneer de UserInterface klasse leest dat de het spel gestard moet worden, dan wordt het spel niet meteen gestart. Dit signaal gaat eerst naar de RocketLaunch manager die het vervolgens weer doorgeeft aan de GameStateManager. De GameStateManager past dan de state aan. Omdat de state is veranderd krijgt de RocketLaunch manager het signaal dat het spel gestart moet worden. RocketLaunch laat nu aan de Scoreboard en MicroBitCommunication klassen weten dat het spel gestart is.

</details>