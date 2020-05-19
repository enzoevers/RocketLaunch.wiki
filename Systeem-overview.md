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



<a name="Ontvang-enable signalen"></a>
## Ontvang-enable signalen

