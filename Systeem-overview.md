# Content
- [Functionaliteit](#Functionaliteit)
- [Arduino <--> Micro:Bit](#Arduino-Micro:Bit)
    - [Signaaldraden](#Signaaldraden)
    - [Protocol](#Protocol)
    - [Ontvang-enable signalen](#Ontvang-enable signalen)

<a name="Functionaliteit"></a>
# Functionaliteit
![Hardware_integratie](uploads/66ef39feb222579ad2c01b929ea6d8d2/Hardware_integratie.png)


<a name="Arduino-Micro:Bit"></a>
# Arduino <--> Micro:Bit
<a name="Signaaldraden"></a>
## Signaaldraden
Tussen de Micro:Bit en Arduino lopen 4 signaaldraden. Twee daarvan zijn voor de **UART** communicatie (**U**niversal **A**synchronous **R**eceiver- **T**ransmitter) (de bovenste twee in de afbeelding hieronder). De pin waar data van verzonden wordt is de **Tx** pin (van **T**ransmit). De pin waar data op ontvangen wordt is de **Rx** pin (van **R**eceive).

De andere twee (de onderste twee in de afbeelding hieronder) zijn er om er voor de zorgen dat de Arduino/Micro:Bit alleen data stuurt naar de ander als de ander het ook kan ontvangen.

![Arduino_Microbit_UART_Signalen](uploads/400d5ef38b92661157db214a241ac9c3/Arduino_Microbit_UART_Signalen.png)

<a name="Protocol"></a>
## Protocol
Een protocol is een vooraf afgesproken manier van hoe met elkaar om te gaan. Voorbeelden zijn bijvoorbeeld dat je jezelf voorstelt als je een iemand voor het eerst ontmoet en dat je je naam zegt als je de telefoon opneemt.

De Micro:Bit en de Arduino praten ook met elkaar. Ze vertellen dat er mag worden gestart en welke speler een punt heeft gescoord. Als programmeur moeten we dan wel vaststellen wat het protocol is wat ze met elkaar gaan spreken. Anders weet de ontvanger (de Micro:Bit of Arduino) van een bericht niet wat er mee gedaan moet worden.

**Maar**, alleen maar bepalen wat ze gaan zeggen is nog niet genoeg. Er moet ook worden bepaald hoe een bericht start en hoe een bericht eindigt. Als wij als mensen een tekst lezen weten we dat om een woord altijd spaties staan, dat een zin begint met een hoofdletter en eindigt met een punt, tussen alinea's een witregel zit, etc. Als we geen spatieszoudenhebbendanisditbestmoeilijktelezen.

Als we de onderstaande code uitvoeren op een Arduino om de tekst "*Hallo :)*" te versturen en kijken naar de data die over de **Tx** lijn wordt verstuurd ziet dat er zo uit:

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

![SerialLogicAnalyser_HelloOnly_NoDelay](uploads/aec4e64b243f7219b785af7f92682eb9/SerialLogicAnalyser_HelloOnly_NoDelay.PNG) 

Niet heel duidelijk toch? Toch wordt de data gewoon verstuurd zoals we zouden willen zoals je ziet.

![InkedSerialLogicAnalyser_HelloOnly_NoDelay_LI](uploads/40bad1e5398a3a31f40b2659344428b4/InkedSerialLogicAnalyser_HelloOnly_NoDelay_LI.jpg)

Alles wat de Arduino (en Micro:Bit, en eigenlijk alle microprocessoren) op de pinnen zet ziet er ongeveer uit zoals je hierboven ziet. Het is een **digitaal signaal**. Dit betekent dat het signaal 'hoog' of 'laag' is, '0' of '1', 'aan' of 'uit'.

<a name="Ontvang-enable signalen"></a>
## Ontvang-enable signalen

