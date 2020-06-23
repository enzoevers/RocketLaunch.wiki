# Content
- [Tools](Tools)
- [Elektronica](Elektronica)
    - [Connecties](#connecties)
    - [Schema](#schema)
    - [Componenten](#componenten)

<a name="Tools"></a>
# Tools

Om het elektronica schema te maken voor RocketLaunch is [KiCad](https://kicad-pcb.org/) gebruikt.

![kicad_logo](uploads/97221ce714350f5c62e356b4f3c6a2e9/kicad_logo.png)

<a name="Elektronica"></a>
# Elektronica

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

**TODO: Update foto met nieuwe startknop**

![RocketLaunchPerfboardWithoutButtons](uploads/64fe08c19662095602d5410278359561/RocketLaunchPerfboardWithoutButtons.jpg)
![PerfboardWiringVerticalWithMicroBit](uploads/215886440ba60c8a8f87480645eb581c/PerfboardWiringVerticalWithMicroBit.jpg)
![RocketLaunchArduinoShieldSoldering](uploads/e145e1f0db7b4365b4e35f5b36cc91b8/RocketLaunchArduinoShieldSoldering.jpg)

## Componenten
Zoals al duidelijk te zien was zijn de Arduino Uno en Micro:Bit gebruikt. Daarnaast zijn er gebruikt:
- Weerstanden
<img src="uploads/63b4ed4ad39914e1c5123dd3db116a44/R381KSS-2.jpg" alt="1K_Resistor" height="150px">

- Condensatoren
<img src="uploads/df26de338ee3b081806bdf44d5f9b45a/1uf_ceramic_cap.jpg" alt="1uf_ceramic_capacitor" height="150px">

- Logic level converters
<img src="uploads/b79ec06e89d98394bb7ae1e3a28cc0af/LogicConverter4Ch.jpg" alt="LogicConverter4Ch" height="150px">

- IDC (**I**nsulation-**D**isplacement **C**ontact) connectors
<img src="uploads/0aa1c888d6d8deb7ceb3a38c1ab738cc/IDCConnector.jpg" alt="IDC_connector" height="150px">
<img src="uploads/3a29e0467503a23aae59e5e2ccf80d80/RocketLaunchIdcConnectors.jpg" alt="RocketLaunchIdcConnectors" height="150px">


- JST-XH (**J**apan **S**olderless **T**erminal) connectors
<img src="uploads/654657fd2d08f8f2766ec1b4b4a3144f/XHP-3-JST-FNT-MED.jpg" alt="JST_XH_connector" height="150px">

- JST-SM (**J**apan **S**olderless **T**erminal) connector
<img src="uploads/b7343a9ba55b2929d875a5b57799dd51/JST_SM.jpg" alt="JST_SM_connector" height="150px">

- Schroef terminal block
<img src="uploads/650b5829295ea711aff102f7177fc860/2pin_terminal-1000x1000.jpg" alt="2pin_terminal-1000x1000" height="150px">

- Start/reset knop
<img src="uploads/b9b47c91b7f021f49484eaa962bed0df/small_arcade_button_-_green-1000x1000.jpg" alt="small_arcade_button_-_green" height="150px">

- Tuimelschakelaar
<img src="uploads/29bdd862c4f8ac3bb65700547120f8bd/Tuimelschakelaar.jpg" alt="Tuimelschakelaar" height="150px">

- Power supply (5V, 26A)
<img src="uploads/a26c9572721c6fd624485ceaaa043eb5/meanwell_RS-150-5-1000x1000.jpg" alt="meanwell_RS-150-5" height="150px">

### Uitleg van een aantal componenten

#### Weerstand en condensator
Deze componenten worden gebruikt voor de 'debounce' van het raken van het doel. Om hier meer over te weten kan je het beste het deel over debounce op de [Micro:Bit pagina](/Micro:Bit-code#hardware-oplossing) van deze wiki lezen.

#### Logic level converters
Een logic level converter heeft de taak om het voltage van een signaal te verhogen of verlagen. In dit systeem is dit nodig omdat de Micro:Bit op 3.3V werkt en de Arduino op 5V. Voor de communicatie lopen er signalen tussen deze twee. Als de draden direct op de bordjes aangesloten zouden worden kan de Arduino en/of de Micro:Bit kapot gaan.

Hieronder zie je dat de Micro:Bit aangeeft dat het signalen op 3.3V wilt ontvangen en uitsturen en dat de Arduino aangeeft dat het op 5V signalen wilt ontvangen en uitsturen. Wanneer er dan een signaal op channel 3 door de Micro:Bit wordt gezet (LV3) dan komt ditzelfde signaal op op de andere kant van de channel (HV3), maar dan met 5V, weer uit om naar de Arduino te gaan. Anderson werkt dit hetzelfde.

![LogicLevelConverter](uploads/9d640ec79ce217ee9c7ecf8cde3ef55a/LogicLevelConverter.png)

#### Power supply
RocketLaunch moet natuurlijk ergens stroom van krijgen om te werken. Een paar AA batterijen zal echter niet werken. Dit komt omdat de LEDs veel stroom vragen. De WS2812B LEDs zijn RGB LEDs. Een WS2812B LED bestaat dus eigenlijk uit 3 LEDs (zie de afbeelding hieronder). Een rode, groene en blauwe. Een gemiddelde LED is helder genoeg bij 20mA. Wanneer een circuit wordt gemaakt met een LED er in zal er dus ook altijd voor gezorgd worden dat er ~20mA over te LED gaat (door het gebruik van een weerstand). Één WS2812B LED zal dus maximaal ~60mA gebruiken wanneer alle drie de LEDs helemaal aan zijn (en witte kleur krijgt).

<img src="uploads/47f6008313e0d270ef8010d8b7a1b59c/NeoPixel-Images.png" alt="NeoPixel-Images" height="300px">

Op de pagina over het frame in deze wiki is berekend dat de twee kleine doelen ieder 26 LEDs zullen hebben en de twee grote doelen ieder 36 LEDs. Het scoreboard heeft zelf ook nog 256 LEDs (32 x 8). In totaal zijn er dus 380 LEDs die ieder maximaal 60mA kunnen gebruiken. **Voor de LEDs moet er dus minimaal 22,8 Ampère zijn.**

Naast de LEDs moeten de Arduino en Micro:Bit ook nog stroom krijgen. De Arduino zal nooit meer dan 1A gebruiken. De Micro:Bit kan [maximaal 120mA](https://tech.microbit.org/hardware/powersupply/#:~:text=USB%20Powering&text=%E2%80%9CUSB%20VREG%20electrical%20specifications%E2%80%9D%20indicates,sensor%2C%20and%20the%20LED%20display.) gebruiken wanneer het via de USB connector stroom krijgt (wat het geval is bij RocketLaunch).

In totaal zal het gehele systeem dus maximaal ~23A gebruiken en zal een power supply van 26A dus genoeg zijn.