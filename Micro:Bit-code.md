<img src="uploads/f9dc9c6daa316bc3cd6d446cc65dfdb2/microbit-front.png" alt="microbit-front" height="250px">

Op deze pagina zal worden uitgelegd hoe de Micro:Bit is geprogrammeerd om in het RocketLaunch spel te werken. De beschrijving van de code is opgedeeld in verschillende onderdelen. Op deze manier kan je de beschrijving van bijveerbeeld de LED aansturing gebruiken voor een eigen project.

# Content
- [Tools & libraries](#Tools & libraries)
    - [Tools](#Tools)
    - [Libraries (bibliotheken)](#Libraries-(bibliotheken))
    - [Code op de Micro:Bit zetten](#Code op de Micro:Bit zetten)
- [Code](#Code)

<details>
<summary>Oude versie met blokken</summary>
- [Code](#Code)
    - [Speler en doel management](#Speler en doel management)
    - [LED ring aansturing en animaties](#LED ring aansturing en animaties)
    - [Doel switch lezen](#Doel switch lezen)
    - [Seriële communicatie](#Seriële communicatie)
</details>

<a name="Tools & libraries"></a>
# Tools & libraries

<a name="Tools"></a>
## Tools
Voor dit project is de tool [MakeCode](https://www.microsoft.com/en-us/p/makecode-for-micro-bit/9pjc7sv48lcx?activetab=pivot:overviewtab) gebruikt.

![MakeCodeLeegProject](uploads/87dd697a2b4f31a4a725f1a4827143b0/MakeCodeLeegProject.PNG)

MakeCode kan je zowel in de browser als in een app gebruiken. We raden aan het via de app te gebruiken (gratis te downloaden in de [Microsoft store](https://www.microsoft.com/en-us/p/makecode-for-micro-bit/9pjc7sv48lcx?activetab=pivot:overviewtab)) zodat het uploaden van de code makkelijker gaat.

<a name="Libraries-(bibliotheken)"></a>
## Libraries (bibliotheken)
Een library (bibliotheek) is een stuk code die door iemand is geschreven zodat jij het makkelijk kan gebruiken. Vergelijk het met een een echte bibliotheek waar de boeken hebt met allerlei informatie die al voor jou is geschreven/uitgezocht.

De library die voor de Micro:Bit wordt gebruikt is de [neopixel](https://makecode.microbit.org/pkg/microsoft/pxt-neopixel) library. Deze Library maakt het makkelijk om de LED strips op de doelen aan te sturen. Meer hierover lees je onder het kopje [LED ring aansturing](#LED ring aansturing en animaties).

Om de deze library te installeren open je in een nieuw project eerst het tabje "Geavanceerd" en klikt daarna op "Uitbreidingenn".

![InkedMakeCodeUitbreidingenInstalleren_LI](uploads/5cf5c2a24234cdf1b74207cc3c247a42/InkedMakeCodeUitbreidingenInstalleren_LI.jpg)

Zoek dan naar de neopixel library.

![InkedZoekNaarNeopixelLibrary_LI](uploads/37c11b008f2ab8f725df89ded8f840af/InkedZoekNaarNeopixelLibrary_LI.jpg)

Nu zou je in je project het kopje "NeoPixel" moeten zien staan. Als dat zo is dan is alles goed gegaan en kan je LED strips gaan aansturen. 

![NeoPixelSimpeleDemo](uploads/0b744040c245fe7d1f2ceddd5997a4e9/NeoPixelSimpeleDemo.PNG)

<a name="Code op de Micro:Bit zetten"></a>
## Code op de Micro:Bit zetten

Als je de MadeCode app van de Microsoft store gebruikt is het heel simpel om de code die je hebt gemaakt op de Micro:Bit te zetten.
1. Sluit de Micro:Bit met een USB kabel aan op je computer.

![Micro:Bit aansluiten](https://cdn.sanity.io/images/ajwvhvgo/production/67c3b3ed9f403663bdbe7ddb8b35ce1ddb63d241-1600x946.png?w=653&q=80&fit=max&auto=format)

2. Klik op de Download knop linksonder in de MakeCode editor

![InkedMakeCodeLeegProject_DownloadCode_LI_Crop](uploads/dcbef427090aa4f47a881194ed8057df/InkedMakeCodeLeegProject_DownloadCode_LI_Crop.jpg)

<a name="Code"></a>
# Code

De code bestaat grotendeels uit twee onderdelen:
1. [Het managen van de doelen](#doel-management)
2. [De communicatie met de Arduino](#communicatie)

## Doel management
Er is een doel-klasse gemaakt. Deze klasse heeft als doel om de LEDs op het doel aan te sturen en om te meten of het doel is geraakt. Ook zijn er een aantal datastructuren gemaakt wat het makkelijker maakt om de pinnen voor de bepaald doel te groeperen.

De enumerator (enum) hieronder wordt later in de code gebruikt om makkelijk te zien welk doel op welke plek zit.
```javascript
const TargetSocketLocationEnum = {TopLeft : 0, TopRight : 1, BottomLeft : 2, BottomRight : 3};
```

De PinAssignment klasse wordt gebruikt om de pinnen voor een bepaald doel te groeperen. Je ziet dat bij het groeperen van de pinnen ook al gebruikt wordt gemaakt van de TargetSocketLocationEnum enum.
```javascript
class PinAssignment {
    ledDataPin : DigitalPin;
    switchSignalPin : DigitalPin;

    constructor(ledDataPin : DigitalPin, switchSignalPin : DigitalPin) {
        // Code
    }
}

let pinAssignments: PinAssignment[] = [null, null, null, null];
// ! DO NOT CHANGE THE PINS !
// These pins are hard-wired in the circuit.
pinAssignments[TargetSocketLocationEnum.TopLeft] = new PinAssignment(DigitalPin.P8, DigitalPin.P0);
pinAssignments[TargetSocketLocationEnum.TopRight] = new PinAssignment(DigitalPin.P14, DigitalPin.P11);
pinAssignments[TargetSocketLocationEnum.BottomLeft] = new PinAssignment(DigitalPin.P2, DigitalPin.P5);
pinAssignments[TargetSocketLocationEnum.BottomRight] = new PinAssignment(DigitalPin.P13, DigitalPin.P1);
```

De Target klasse wordt gebruikt om de doelen te maken en te managen. Bij het maken van de doelen zie je ook weer dat er gebruikt wordt gemaakt van de TargetSocketLocationEnum enum en de eerder gemaaktee pin groeperingen (PinAssignment).
```javascript
class Target {
    player = 0;
    points = 0;
    numLeds = 0;
    pinAssignment: PinAssignment;
    lastSwitchState = 1; // Pull-up signal
    lastHit_ms = 0;
    debounceTime_ms = 10;
    registeredHit = true;
    ledStrip: neopixel.Strip = null;
    ledHue = 0;

    constructor(points: number, numLeds: number, pinAssignment: PinAssignment) {
        // code
    }

    setPlayer(player: number) {
        // code
    }

    initLeds() {
        // code
    }

    initSwitch() {
        // code
    }
    
    isHit() {
        // code
    }

    startupAnimation() {
        // code
    }

    stopAnimation() {
        // code
    }

    hitAnimation() {
        // code
    }
}

const pointsBigTarget = 10;
const pointsSmallTarget = 20;

const targetBigLedCount = 36;
const targetSmallLedCount = 26;

let targets: Target[] = [null, null, null, null];
targets[TargetSocketLocationEnum.TopLeft] = new Target(pointsSmallTarget, targetSmallLedCount, pinAssignments[TargetSocketLocationEnum.TopLeft]);
targets[TargetSocketLocationEnum.TopRight] = new Target(pointsSmallTarget, targetSmallLedCount, pinAssignments[TargetSocketLocationEnum.TopRight]);
targets[TargetSocketLocationEnum.BottomLeft] = new Target(pointsBigTarget, targetBigLedCount, pinAssignments[TargetSocketLocationEnum.BottomLeft]);
targets[TargetSocketLocationEnum.BottomRight] = new Target(pointsBigTarget, targetBigLedCount, pinAssignments[TargetSocketLocationEnum.BottomRight]);
```

## Communicatie

Voor de communicatie tussen de Arduino en de Micro:Bit is een protocol opgesteld. Meer over dit protocol lees je [hier](systeem-werking#Protocol).

Om het protocol te gebruiken in de Micro:Bit is een klasse gemaakt. Je ziet:
- De karakter die worden gebruikt om aan te geven in welk deel van het bericht je zit (SerialProtocol.characters).
- De onderwerp-karakters die ontvangen kunnen worden (SerialProtocol.receiveSubjects). De reden van *String.fromCharCode()* wordt gebruikt is omdat het protocol de byte waardes van de getallen 1 ... 4 stuurt en niet de karakters 1 ... 4.
- De onderwerp-karakters die de Micro:Bit kan verzenden naar de Arduino (SerialProtocol.sendSubject).

```javasctript
class SerialProtocol {
    constructor(){}

    characters = {
        start : "#",
        stop : "%",
        valueSeperator : ";"
    }

    receiveSubjects = {
        playerCount : String.fromCharCode(1),
        gameMode : String.fromCharCode(2),
        start : String.fromCharCode(3),
        quit : String.fromCharCode(4)
    }

    sendSubject = {
        hit : 1
    }
}
```

**TODO: LED interrupt uitleg**

```javascript
function enableCommunication () {
    pins.digitalWritePin(commEnableOutPin, 1);
}

function disableCommunication () {
    pins.digitalWritePin(commEnableOutPin, 0);
}
```

<details>
<summary>Oude versie met blokken</summary>

De code van de Micro:Bit bestaat uit de volgende onderdelen:
- [Speler en doel management](#Speler en doel management)
- [LED ring aansturing en animaties](#LED ring aansturing en animaties)
- [Doel switch lezen](#Doel switch lezen)
- [Seriële communicatie](#Seriële communicatie)

Deze zullen nu verder worden toegelicht

<a name="Speler en doel management"></a>
## Speler en doel management
### Doel selectie
RocketLaunch kan gespeeld worden met 1 of 2 spelers. Als er met 1 speler wordt gespeeld zijn alle doelen voor die ene speler. Wanneer er met 2 spelers wordt gespeeld zijn er twee doelen voor ieder speler.

Wanneer een doel wordt geraakt moeten de LEDs een korte animatie uitvoeren en moet het punt worden verstuurd naar de Arduino. Aangezien dit voor elk doel hetzelfde is kan er gebruik worden gemaakt van functies om de code compact te houden. Voor meer informatie hierover zie het stulkje [LED ring aansturing en animaties](#LED ring aansturing en animaties). Hier is echter wel wat administratie voor nodig. 

De functie die je hieronder ziet regelt de administratie. Elke doel heeft zijn eigen ID. Dit ID wordt meegegeven aan de functie als argument. Deze functie wordt altijd aangeroepen voordat er iets met een doel gedaan wordt. Op basis van de meegegeven ID worden namelijk een aantal globale variabelen gezet zoals de kleur van de LEDs en het aantal punten.

![MicroBitSetCurrentTargetFunctie](uploads/44796f3ac93393b33acf555fd90a7502/MicroBitSetCurrentTargetFunctie.PNG)

In de functies die de [LED animaties](#Animaties) uitvoeren zie je dan ook dat er als eerste de SetCurrentTarget functie wordt aangeroepen met het ID van een bepaald doel. Op deze manier weet het programma hoeveel LEDs er op het doel zitten en welke kleur ze moeten krijgen.

Ook in het stukje van [Seriële communicatie](#Seriële communicatie) zie je dat deze functie wordt aangeroepen voordat een bericht wordt gemaakt en verzonden. Dit is zodat het bericht het juiste aantal gescoorde punten doorgeeft voor de juiste speler.


### Score buffer
Wanneer een doel is geraakt dan moet dit punt worden doorgestuurd naar de Arduino. Om dit te doen is er een First In First Out (FIFO) buffer gemaakt. Eerder in deze wiki is al uitgelegd waarom het [ontvang-enable](systeem-werking#Ontvang-enable signalen) signalen tussen the Micro:Bit en Arduino zitten. Dit was omdat de microprocessoren tijdens het aansturen van de LED strips geen ontvangen data kunnen opslaan wat dus verloren gaat.

De FIFO zorgt er voor dat alle punten die worden gemaakt door de spelers met zekerheid aankomen bij de Arduino. Wanneer een doel wordt geraakt wordt het ID van dat doel in de FIFO buffer gezet. Meer hierover lees je [hier](#software-oplossing).

In de afbeelding hieronder zie je in het 'de hele tijd' blok dat er eerste voor alle doelen wordt gekeken of het geraakt is. Daarna wordt er gekeken of er nieuwe punten zijn in de FIFO buffer zijn gekomen. Dan wordt er ook gekeken of de Arduino nieuwe data kan ontvangen (door te kijken of het signaal of pin P3 hoog is). Als dat zo is dan wordt de eerste in de rij (het oudste punt) er uit gehaald. Vervolgens wordt de [SetCurrentTarget functie](#doel-selectie) aangeroepen met wat er in de FIFO buffer stond, wordt het punt naar de Arduino verstuurd en wordt de animatie op de LED ring uitgevoerd.
 
![MicroBitHitFifo](uploads/19c795f86d470c974a23eb7e9f0d9646/MicroBitHitFifo.PNG)

<a name="LED ring aansturing en animaties"></a>
## LED ring aansturing en animaties
### Initialiseren
Om te werken met LED strips moet als eerst een library worden geïnstalleerd zoals beschreven in [Libraries-(bibliotheken)](#Libraries-(bibliotheken)).

Als eerste moeten er vier LED strips worden gemaakt. Voor ieder doel één. Om redenen die in [Speler en doel management](#Speler en doel management) zullen worden uitgelegd krijgt iedere doel ook een eigen ID.

Als eerste worden er in het "bij opstarten" blok twee variabelen gemaakt op het aantal leds per doel op te slaan. 

<img src="uploads/156ba042bba49f2f2355e0b0878fe43e/MicroBitLedStripLedCount.PNG" alt="MicroBitLedStripLedCount" height="125px">

Deze variabelen worden daarna gebruikt om de LED strips te maken. Nadat de LED strip is gemaakt word er een 'rainbow' kleur naar de LED strip geschreven voor eerst de kleur aan te geven en daarna 'show' aan te roepen.

![MicroBitCreateLedStripFunctie](uploads/cc42fa83144fe9d369777a8b68adad46/MicroBitCreateLedStripFunctie.PNG)

<a name="Animaties"></a>
### Animaties
Iedere doel/LED strip kent drie animatie:

TODO: Zet een video vann elke animatie er bij

<a name="Start animatie"></a>
#### Start
Wanneer de Micro:Bit het bericht van de Arduino krijgt dat het spel gestart kan worden wordt de volgende functie aangeroepen voor elk doel. Wat deze functie doet is:
1. Alle LEDs uitzetten.
2. Één voor één de LEDs aanzetten met de kleur van de juiste speler met telkens 10ms wachttijd tussen elke LED.

![MicroBitStartupAnimationFunctie](uploads/0fe4fd3524ae8875507d0c3e97a4120d/MicroBitStartupAnimationFunctie.PNG)

#### Stop
Wanneer de Micro:Bit het bericht van de Arduino krijgt om het spel te stoppen wordt de volgende functie aangeroepen voor elk doel. Deze functie doet eigenlijk het omgekeerde van de start functie. Met telkens 10ms tussentijd worden de LEDs één voor één uitgezet. Wanneer alle LEDs uit zijn komt worden de regenboog kleuren weer getoond die je ook ziet bij het opstarten van het systeem. 

![MicroBitStopAnimationFunctie](uploads/b9c71e5c1f25a735a1f348a8b80edb90/MicroBitStopAnimationFunctie.PNG)

#### Doel geraakt
Wanneer een doel is geraakt wordt de volgende functie uitgevoerd voor alleen het doel dat geraakt is. Wat deze functie doet is:

1. Bepalen bij welke LED index het midden van de ring is.
2. Vanaf het midden de LEDs naar beide kanten uit laten gaan.
3. Wanneer de hele LED strip uit is wordt de [start](#Start animatie) animatie uitgevoerd. 

![MicroBitHitAnimationFunctie](uploads/8325a862a56b37184f0411e525ec33d7/MicroBitHitAnimationFunctie.PNG)

<a name="Doel switch lezen"></a>
## Doel switch lezen
### Signaal waarden
Het doel mechanisme bestaat uit twee aluminium vellen die tegen elkaar aan komen als er op geschoten wordt. Wat dit voor de elektronica betekend is dat het een open circuit is wanneer het doel niet is geraakt/ingedrukt (de aluminium contacten raken elkaar niet aan) en een gesloten circuit wanneer het doel is geraakt (de aluminium contacten raken elkaar aan).

Een open circuit kan er echter voor zorgen dat het signaal naar de pin die leest of het doel is geraakt **floating** is. Dit wil zeggen dat je niet met zekerheid kan zeggen welk voltage er op een bepaald moment op de pin staat als het circuit open is.

Om dit op te lossen gebruiken we het **pull-up** mechanisme. Dit zorgt er voor dat we met zekerheid kunnen zeggen wat het voltage op de pin is wanneer het doel een open circuit is.

In de afbeelding hieronder zie je links dat het voltage kan schomellen wanneer er een compleet open circuit is. De andere twee zijn het pull-down (middelste) en pull-up (rechts)(gebruikt in RocketLaunch) mechanisme. Beide zorgen er voor dat je weet welk voltage er op een pin staat in een deels open circuit.

![Pull-mechanisme](https://theoo.nl/Pull-up%20en%20pull-down%20weerstand/schema.png)

Een pull-up zetten in Micro:Bit ziet er uit zoals hieronder. Voor elke pin die aangesloten is aan een doel switch is een pull-up gezet.

<img src="uploads/fba7d74e593480b47d6fd0ffd7672377/MicroBitSwitchPullUpCode.PNG" alt="MicroBitSwitchPullUpCode" height="250px">

Wat dit betekent is dat het signaal op de pin altijd hoog is als het doel niet is geraakt/ingedrukt. Wanneer het doel is geraakt/ingedrukt komt wordt het signaal op de pin laag. Om te weten of een knop is geraakt moet er dus gekeken worden of het signaal van hoog naar laag is gegaan en daarna weer omhoog.

Het signaal van het raken van een doel zou er dus zo uit moeten zien. Je ziet hier het voltage van het signaal dat de Micro:Bit binnenkrijgt. Als de Micro:Bit dit binnenkrijgt weet het dat een speler heeft gescoord.

![MetCondensatorMetKnopOpBreadboard](uploads/254b818444a13f10880caeca4a8d428e/MetCondensatorMetKnopOpBreadboard.png)

Dit soort signalen kan je meten met een oscilloscope. Dit is een meetinstrument waarmee je voltages met heel veel detail kan meten. We zullen de oscilloscope in het volgende stukje gebruiken om een probleem op te lossen.

<img src="uploads/7cf520e844dcb0524c8f3fe62d2ab41e/SDS1204X-E.png" alt="SDS1204X-E" height="250px">

### Debounce
Bounce is ruis op in een signaal wanneer je een knop indrukt of loslaat zoals hieronder te zien. 

<img src="https://i0.wp.com/embedds.com/wp-content/uploads/2013/08/button_bounce.jpeg?ssl=1" alt="bounce">

Het is belangrijk om te bedenken dat een digitaal signaal alleen laag en hoog / 0 en 1 / 0V en 3.3V. Vooral dat laatste is belangrijk. Het voltage. **Ergens tussen 0V en 3.3V moet bepaald worden wanneer het signaal 0 is en wanneer het 1 is**. De 'bounce' ruis van een knop kan een aantal keer over deze grens gaan waardoor het lijkt alsof de knop meerdere keren is ingedrukt.

#### Hardware oplossing
De simpelste manier het meeste van deze ruis weg te nemen is om een condensator (zie hieronder) parallel tussen het signaal en ground (0V) te plaatsen Zoals je hieronder ziet. 

<img src="https://upload.wikimedia.org/wikipedia/commons/2/28/Electronic-Component-Elec-Capacitors.jpg" alt="Condensator" height="200px">
<a href="https://www.youtube.com/watch?v=fMZb9fl21DU&feature=youtu.be">
<img src="uploads/033185b4d7aaee6664325e48f4e77f15/InkedParallelCondensatorMiniRockertLaunch_LI_Crop.jpg" alt="ParallelCondensatorMiniRockertLaunch" height="400px">
</a>

![ParallelCapacitor](uploads/9ae4667cbb3425caa7af2191c2583e14/ParallelCapacitor.png)

Een condensator is een soort van batterijtje dat heel snel kan opladen en ontladen. Dit helpt om ruis af te vlakken en dus het probleem van de debounce the verkleinen. Dit zie je ook in de metingen van de oscilloscope hieronder.

![ParallelCapacitor_Scope](uploads/796aa24b583eb8729a35bfbc8b37cf04/ParallelCapacitor_Scope.png)

#### Software oplossing
Hoewel een condensator al heel veel helpt zou het zomaar kunnen dat er toch nog een keer een piek komt. Daarom wil je ook in de software nog wat meer zekerheid implementeren.

Omdat we kunnen zien dat ruis heel snel heen en weer gaat (het heeft een hoge frequenctie) kunnen we in de software zeggen dat we pas iets doen met het signaal als het langer dan een bepaalde tijd dezelfde waarde heeft gehad. Dit doen we met de volgende structuur:

![DebounceFlow](uploads/bc99784fe39b3fb2565c2c6b3230bf34/DebounceFlow.png)

In Micro:Bit software kan dit er zo uit zien voor één van de doelen:

![MicroBitDebounceTargetBigTopLeftFunctie](uploads/4996bbcbcaadab4e54d2c1e02a21ad56/MicroBitDebounceTargetBigTopLeftFunctie.PNG)

- Als eerste wordt gekeken wat de huidige waarde van het signaal is.
- Er wordt gekeken of de dit verschilt met de vorige lezing.
- Als er inderdaad een verschil is dan:
    - Wordt de huidige tijd opgeslagen.
    - Wordt de huidige signaal waarde als nieuwe vorige waarde opgeslagen. Dit zorgt er voor dat de volgende keer de tijd niet wordt aangepast (als het signaal in ieder geval niet veranderdt).
    - Wordt de variabel "PointTargetBigTopLeftRecorded" naar 0/false gereset. Dit wordt gebruikt om maar één punt te tellen per indrukking.
    - Daarna wordt gekeken of het punt al is geregristreerd doormiddel van de "PointTargetBigTopLeftRecorded" variabel, Wordt er gekeken of het signaal lang genoeg hetzelfde is gebleven en wordt er gekeken of het signaal 0 is (0 betekend ingedrukt).
    - Als alle er aan alle criteria van het vorige punt wordt voldaan kan het punt in de wachtrij worden gezet en wordt de "PointTargetBigTopLeftRecorded" variabel naar 1/true gezet. Er zal nu geen punt meer worden geregristreerd voor dit doel totdat de knop/switch in het doel weer los is. 

<a name="Seriële communicatie"></a>
## Seriële communicatie
### Verzenden
Wanneer een doel is geraakt moet dit naar de Arduino worden vestuurd. Dit gaat via een serieel protocol (UART). Voor meer informatie over hoe UART werkt (binnen RocketLaunch) lees het stukje [Communicatie Arduino <--> Micro:Bit op de Systeem werking pagina](systeem-werking#Communicatie Arduino-Micro:Bit).

Om de data snel te verzenden wordt gebruik gemaakt van een stukje JavaScipt code. Je kan naar JavaScript switchen door boven aan in je project op JavaScipt te klikken. 

![MakeCodeBlokkenEnJavaScript](uploads/f08de48367deaf5526b8e77080084800/MakeCodeBlokkenEnJavaScript.PNG)

![MicroBitSendHitOverSerialFunctieJavaScript](uploads/812df751d846baf3a920d143bddefe2a/MicroBitSendHitOverSerialFunctieJavaScript.PNG)

Als je nu weer terug gaat naar de blokken zie je dat elke lijn die je in JavaScript heb geschreven grijs is. Het laatste blokje ("serial schrijg buffer") is echter niet grijs. Dit komt omdat deze te vinden is in het "Serieel" tabje onder "Geavanceerd". In het stukje [Score buffer](#score-buffer) zie je hoe deze functie wordt gebruikt.

![MicroBitSendHitOverSerialFunctie](uploads/807e6701d9e3f47727178863970f3d3e/MicroBitSendHitOverSerialFunctie.PNG)

### Ontvangen
Het ontvangen van data bestaat uit twee onderdelen.
1. De data tussen een start en stop karakter inlezen.
2. De ontvangen data analyseren om te weten wat er is ontvangen.

Voor beide stappen is een protocol nodig. Het Protocol van RocketLaunch is uitgelegd in [Communicatie Arduino <--> Micro:Bit op de Systeem werking pagina](systeem-werking#Communicatie Arduino-Micro:Bit).

Voor RocketLaunch is **#** het start karakter en **%** het stop karakter. In de code hieronder wordt dus gekeken wanneer er een **#** karakter binnenkomt. Vanaf het moment dat dit is binnengekomen wordt alle ontvangen data opgeslagen totdat er een **%** karakter binnenkomt. Wanneer dit wordt ontvangen weet de Micro:Bit dat het alle tot nu toe ontvangen data moet gaan analyseren.

![MicroBitSerieelOntvangenMetProtocol](uploads/49aa03e66dab90fb31b614be451cf56e/MicroBitSerieelOntvangenMetProtocol.PNG)

Het analyseren gebeurt met de code hieronder. Als we kijken naar het [protocol](systeem-werking#het-protocol-van-rocketlaunch) van RocketLaunch zien we dat een onderwerp altijd maar 1 karakter is. Om het voor onszelf makkelijk te maken nemen we dus simpelweg het eerste karakter van de ontvangen data en gebruiken dit als onderwerp. Van te voren zijn er al variabelen gemaakt die het duidelijk maken welk getal hoort bij welk onderwerp.

![MicroBitSerialReceiveSubjects](uploads/145e11f0f9989d14079375fe1ecd6900/MicroBitSerialReceiveSubjects.PNG)

Als we dus het eerste karakter hebben opgeslagen in de ReceivedSubjectByte variabel kunnen we gaan kijken welk onderwerp is ontvangen. Het is belangrijk om te bedenken dat we karakter (dus tekst) binnen hebben gekregen. twerijl de onderwerp-variabelen getallen zijn. Om van de getallen ook een karakter te maken moeten het het '**tekst van karaktercode**' blokje gebruiken. Op deze manier kunnen de verschillende onderwerpen van het protocol worden vergeleken met het ontvangen onderwerp.

Wanneer het onderwerp 'PlayerCount' is dan weten we van het protocol dat er een waarde bij hoort (de hoeveelheid spelers). Normaal gesproken zou je in de ontvangen data eerst nog zoeken naar het waarde-scheider karakter. Echter weten we bij dit protocol dat de waarde bij dit onderwerp altijd het derde karakter (index 2) is. Daarom wordt er gekeken of het karakter op index 2 een waarde heeft van 1 of 2. Op basis hiervan wordt het aantal spelers ingesteld.

![MicroBitParseStringFunctie](uploads/b3dc6fbd0467ecad7b12021014c9900f/MicroBitParseStringFunctie.PNG)

### Ontvang-enable signaal
Zoals als uitgelegd in het stukje [Communicatie Arduino <--> Micro:Bit op de Systeem werking pagina](systeem-werking#Communicatie Arduino-Micro:Bit) wordt er gebruik gemaakt van een ontvang-enable signaal. De twee functies die je hieronder ziet worde gebruikt wanneer je LED strips worden aangestuurd zoals te zien in de code onder het kopje [Score buffer](#score-buffer).

Voordat de LED strip wordt aangestuurd wordt het signaal naar 0 gezet zodat de Arduino weet dat het geen data moet gaan verzenden. Als de LED strip is aangestuurd kan de communicatie weer geenabled worden door het signaal naar 1 te zetten.

<img src="uploads/f06751d974e0e3191f1fc2ff29e99df2/MicroBitEnableDisableCommunicationFunctie.PNG" alt="MicroBitEnableDisableCommunicationFunctie" height="250px">
</details>