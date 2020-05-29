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
    - [Speler management](#Speler management)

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
![ClassDiagram_simpel](uploads/a8112e48f2ba218ead7eb1a2ae625319/ClassDiagram_simpel.png)

<a name="Seriële communicatie"></a>
## Seriële communicatie

<a name="User interface"></a>
## User interface

<a name="Scorebord aansturing"></a>
## Scorebord aansturing

<a name="Speler management"></a>
## Speler management

</details>