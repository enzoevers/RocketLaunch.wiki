# Content
- [Functionaliteit](#Functionaliteit)
- [Communicatie Arduino <--> Micro:Bit](#Communicatie Arduino-Micro:Bit)
    - [Signaaldraden](#Signaaldraden)
    - [Protocol](#Protocol)
    - [Ontvang-enable signalen](#Ontvang-enable signalen)

<a name="Functionaliteit"></a>
# Functionaliteit
![Hardware_integratie](uploads/66ef39feb222579ad2c01b929ea6d8d2/Hardware_integratie.png)

In de afbeelding hierboven zie je in grote blokken wat waar waar aan gekoppeld is. Ook zie je wat de belangrijkste functies zijn.

In de afbeeldingen hieronder zie je in meer detail hoe de flow van het systeeem werkt. (De Nederlands versie is nog in de maak)

![Flowchart](uploads/d5975d23c0a9074464f606a19d36ad67/Flowchart.png)

De rechthoekige groene blokken zijn een process opzich. In de afbeelding hieronder is dit process in meer detail uitgewerkt.

![Flowchart_animation_process](uploads/c3169abadb92ad1bab0fc56907662a33/Flowchart_animation_process.png) 

<a name="Communicatie Arduino-Micro:Bit"></a>
# Communicatie Arduino <--> Micro:Bit
<a name="Signaaldraden"></a>
## Signaaldraden
Tussen de Micro:Bit en Arduino lopen 4 signaaldraden. Twee daarvan zijn voor de **UART** communicatie (**U**niversal **A**synchronous **R**eceiver- **T**ransmitter) (de bovenste twee in de afbeelding hieronder). De pin waar data van verzonden wordt is de **Tx** pin (van **T**ransmit). De pin waar data op ontvangen wordt is de **Rx** pin (van **R**eceive).

De andere twee (de onderste twee in de afbeelding hieronder) zijn er om er voor de zorgen dat de Arduino/Micro:Bit alleen data stuurt naar de ander als de ander het ook kan ontvangen.

![Arduino_Microbit_UART_Signalen](uploads/400d5ef38b92661157db214a241ac9c3/Arduino_Microbit_UART_Signalen.png)

<a name="Protocol"></a>
## Protocol

### Achtergrond informatie
Een protocol is een vooraf afgesproken manier van hoe met elkaar om te gaan. Voorbeelden zijn bijvoorbeeld dat je jezelf voorstelt als je een iemand voor het eerst ontmoet en dat je je naam zegt als je de telefoon opneemt.

De Micro:Bit en de Arduino praten ook met elkaar. Ze vertellen dat er mag worden gestart en welke speler een punt heeft gescoord. Als programmeur moeten we dan wel vaststellen wat het protocol is wat ze met elkaar gaan spreken. Anders weet de ontvanger (de Micro:Bit of Arduino) van een bericht niet wat er mee gedaan moet worden.

**Maar**, alleen maar bepalen wat ze gaan zeggen is nog niet genoeg. Er moet ook worden bepaald hoe een bericht start en hoe een bericht eindigt. Als wij als mensen een tekst lezen weten we dat om een woord altijd spaties staan, dat een zin begint met een hoofdletter en eindigt met een punt, tussen alinea's een witregel zit, etc. Als we geen spatieszoudenhebbendanisditbestmoeilijktelezen.

Als we de onderstaande tekst-code uitvoeren op een Arduino, of de blokken code op een Micro:Bit, om de tekst "*Hallo :)*" te versturen en kijken naar de data die over de **Tx** lijn wordt verstuurd ziet dat er uit als een lijnn die heel vaak omhoog en omlaag gaat.

```cpp
void setup() 
{
  Serial.begin(115200);  
}

void loop() 
{
  // De code blijft continue "Hallo :)" sturen. 
  Serial.print("Hallo :)");
}
```

![MicroBitSerieelCode](uploads/be2334c64f09e6c0c908912d8901e08a/MicroBitSerieelCode.PNG)

![SerialLogicAnalyser_HelloOnly_NoDelay](uploads/aec4e64b243f7219b785af7f92682eb9/SerialLogicAnalyser_HelloOnly_NoDelay.PNG) 

Niet heel duidelijk toch? Toch wordt de data gewoon verstuurd zoals we zouden willen zoals je ziet.

![InkedSerialLogicAnalyser_HelloOnly_NoDelay_LI](uploads/40bad1e5398a3a31f40b2659344428b4/InkedSerialLogicAnalyser_HelloOnly_NoDelay_LI.jpg)

Alles wat de Arduino (en Micro:Bit, en eigenlijk alle microprocessoren) op de pinnen zet ziet er ongeveer uit zoals je hierboven ziet. Het is een **digitaal signaal**. Dit betekent dat het signaal 'hoog' of 'laag' is, '0' of '1', 'aan' of 'uit'.

Als je altijd hetzelfde bericht aan het verzenden/ontvangen bent dan zou je kunnen tellen hoeveel karakters er in bericht zitten, kijken wanneer je het eerste karakter van een bericht hebt ontvangen en dan tellen hoeveel karakters je nog moet ontvangen om het hele bericht binnen te krijgen. Meestal will je echter verschillende berichten versturen van verschillende lengtes.

Om dit goed te laten gebeuren kan je gebruik maken van **start en stop karakters**. Dit kan elk karakter zijn wat je maar wilt, zolang dat karakter in geen enkel bericht voor kan komen wat je wilt verzenden. 

Een bericht bestaat vaak uit meerdere delen. Als je wilt sturen dat de snelheid naar 50% moet dan stuur je bijvoorbeeld "*snelheid:50*". In dit geval moeten we ook weten wanneer het onderwerp eindigd en de waarde start. Dit kan met een **waarde scheider karakter** Dit werkt  precies zoals de start en stop karakters. Zoek een karaktere uit wat in heel enkel onderwerp en waarde terug kan komen en gebruik dit om de delen te scheiden.

### Het protocol van RocketLaunch
In het geval van RocketLaunch zijn de volgende **protocol karakters** gekozen:
- Start karakter: **#**
- Stop karakter: **%**
- Waarde scheider karakter: **;**

Nu moet er ook nog worden bepaald welke onderwerpen en welke waarden er gestuurd gaan worden. Om zo snel mogelijk de data over te sturen worden er geen hele zinnen gestuurd maar enkel een getal. Waneer de Arduino/Micro:Bit het getal als onderwerp ontvangt weet de code wat er moet gebeuren.

#### Arduino verstuurd naar Micro:Bit
| Onderwerp | Vertstuurd getal | Eerste meegestuurde waarde | Voorbeeld |
| :--       | :-:              | :--                        | :--       |
| Aantal spelers | 1 | 1: Als er alleen wordt gespeeld.<br>2: Als er met twee personen wordt gespeeld. | #1;2% |
| Spel mode | 2 | 1: Speel tot het maximum aantal punten.<br>2: Score zo veel mogelijk punten binnen de tijd. | #2;1% |
| Start het spel | 3 | Niks | #3% |
| Stop het spel | 4 | Niks | #4% |

#### Micro:Bit verstuurd naar Arduino
| Onderwerp | Vertstuurd getal | Eerste meegestuurde waarde | Tweede meegestuurde waarde | Voorbeeld |
| :--       | :-:              | :--                        | :--                        | :--       |
| Doel geraakt | 1 | 1: Punten voor speler 1.<br>2: Punten voor speler 2. | De waarde van het geraakte doel. | #1;2;10% |

<a name="Ontvang-enable signalen"></a>
## Ontvang-enable signalen
Waarom zijn deze extra singalen nodig? Dit heeft te maken met **interrupts** en het **aansturen van de LED strips**. Maar voordat we het over de LED strip gaan hebben moeten we eerst weten hoe de UART op een microprocessor werkt. Samen met de afbeelding hieronder zal ik het proberen duidelijk te maken. 

Als er een nieuw karakter op de **Rx** lijn binnenkomt (**1**) dan is er een stukje hardware dan het ontvangen karakter opslaat. Dit is echter maar klein stukje opslag. Daarom triggered dit stukje hardware een interrupt (**2**). Een interrupt wil zeggen dat de code die de microprocessor op dat moment aan het uitvoeren is onmiddelijk wordt gestopt om de interrupt af te handelen. Waneer de interrupt van de UART hardware afgaat dan wordt het ontvangen karakter in een grote opslag geplaatst door de software (**3**). Als dit is gedaan dan kan de microprocessor weer verder gaan met waar het mee bezig was.

![UartInterrupt](uploads/98008d98a1541f0ab24ed442904f489f/UartInterrupt.png)

Wat heeft dit te maken met de LED strip? Om kort te zijn. Om de LED strip aan te sturen van dit type (WS2812B) worden de interrupts uitgeschakeld tijdens het schrijven van de kleur naar de LED strip. Dit betekend dat karakters die door de UART hardware worden ontvangen terwijl er een kleur naar de LED strip wordt geschreven niet naar de grotere opslag kunnen worden verplaatst (want er de interrupts zijn uitgeschakeld) en dus verloren gaan.

Om te voorkomen dat de karakters verloren gaan zijn de extra signalen toegevoegd. Voordat de Arduino/Micro:bit naar de LED strip gaat schrijven wordt het ontvang-enable signaal naar 0 geschreven. De andere processor leest nu dus een 0 op dit signaal en weet dat het geen bericht moet gaan sturen omdat het anders verloren gaat.

- Ontvang-enable signaal is **0**: Het kan nu geen bericht ontvangen.
- Ontvang-enable signaal is **1**: Het kan nu een bericht ontvangen.
