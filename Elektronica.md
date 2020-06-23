# Content
- [Tools](Tools)
- [Elektronica](Elektronica)
    - [Connecties](#connecties)
    - [Schema](#schema)
    - [Ccomponenten](#componenten)

# Tools
<a name="Tools"></a>
<details> 
<summary>Klik om uit te vouwen</summary>

Om het elektronica schema te maken voor RocketLaunch is [KiCad](https://kicad-pcb.org/) gebruikt.

![kicad_logo](uploads/97221ce714350f5c62e356b4f3c6a2e9/kicad_logo.png)

</details>

# Elektronica
<a name="Elektronica"></a>
<details> 
<summary>Klik om uit te vouwen</summary>

## Connecties
Als we nog eens kijken naar wat er allemaal moet wordenn aangesloten dan zul je zien dat er beste veel connecties zijn.

![Hardware_integratie](uploads/66ef39feb222579ad2c01b929ea6d8d2/Hardware_integratie.png)

- Power supply:
    - 5V
    - GND
- 4x doelen met ieder:
    - 5V van power supply
    - GND
    - LED data
    - Knop signaal
- Scorebord:
    - 5V van power supply
    - GND
    - LED data
- Communicatie signalen:
    - UART Tx
    - UART Rx
    - Communicatie enable van Arduino
    - Communicatie enable van Micro:Bit
- Micro:Bit voltage reference:
    - 3.3V
    - GND
- Arduino voltage reference:
    - 5V
    - GND
- Confetti kanon relais:
    - 5V van Arduino
    - GND van Arduino
    - Trigger signaal van Arduino
    - 5V van power supply
    - GND van Power supply

Als je dit gaat aansluiten, en dan zelf nog maar 1 doel aansluit in plaats van alle 4, ziet dit er zo uit zoals hieronder. Zoals je ziet niet echt ideaal.

![RocketLaunchBreadboardPrototype](uploads/98d6865b9c915c6c888d2aebd426affc/RocketLaunchBreadboardPrototype.jpg)

Om dit op te lossen moet er als eerst duidelijk worden vastgelegd welke signalen waar moeten worden aangesloten. Daarna kan er op perfboard gezet worden of er kan een PCB gemaakt worden. Dit wordt besproken in de volgende kopjes.  

## Schema

Een elektronica schema wordt gebruikt om overzicht te krijgen over waar wat moet worden aangesloten. Dit is handig voor het in elkaar zetten. Maar het is ook handig om te achterhalen waar gekeken moet worden wanneer iets niet helemaal goed werkt.

In een schema is het ook belangrijk om te weten dat niet alles met elkaar verbonden hoeft te zijn. Zolang twee of meer 'draden' hetzelfde label hebben denkt het programma dat deze draden met elkaar verbonden zijn. Dit maakt het mogelijk om meer overzicht te krijgen in je schema.

Hieronder zie je het schema voor RocketLaunch.

![RocketLaunchCircuit.svg](uploads/9803a06f1024037c2e77fde73324dcf2/RocketLaunchCircuit.svg)

Wanneer dit op een perfboard wordt geplaatst ziet dit er zo uit. Een stuk beter dan de breadboard variant.

![RocketLaunchPerfboardWithoutButtons](uploads/64fe08c19662095602d5410278359561/RocketLaunchPerfboardWithoutButtons.jpg)
![PerfboardWiringVerticalWithMicroBit](uploads/215886440ba60c8a8f87480645eb581c/PerfboardWiringVerticalWithMicroBit.jpg)
![RocketLaunchArduinoShieldSoldering](uploads/e145e1f0db7b4365b4e35f5b36cc91b8/RocketLaunchArduinoShieldSoldering.jpg)

## Componenten

</details>