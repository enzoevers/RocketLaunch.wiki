# Content
- [Doelen](#doelen)
- [Frame](#frame)
- [Elektronica bord](#elektronica-bord)

# Doelen
## Afmetingen
RocketLaunch heeft vier doelen. Twee daarvan zijn kleiner dan de anderen. Hieronder zie de afmetingen van een groot en klein doel. De zwarte buitenrand is van hout en hier komen de LEDjes op. De grijze binnenkant is het daadwerkelijk doel en is van aluminiumfolie gemaakt zodat het als een switch kan werken. 

<img src="uploads/7d1cbf759873e9812ec02e29ddaac2b3/Doel_afmetingen.png" alt="Doel_afmetingen" height="500px">

Voor het maken van de doelen is een tool gemaakt (in FreeCAD) die je kan 3D printen. De stl kan je hier downloaden: [RocketLaunchDoelTemplate.zip](uploads/cea2c24df408c3337a82701de68f7810/RocketLaunchDoelTemplate.zip). De drie gaatjes met de verticale lijnen zijn voor de plaatsing van de LEDs.

<img src="uploads/c95889b9cc89eb7e22746710ae8cd82a/RocketLaunchDoelTemplatePrint.jpg" alt="RocketLaunchDoelTemplatePrint" width="35%">
<img src="uploads/155a169a260810faf68d355c51fcf836/RocketLaunchDoelTemplate_Gebruik.jpg" alt="RocketLaunchDoelTemplate_Gebruik" width="60%">

## LED plaatsing
Op de rand komen een aantal LEDs. Deze LEDs geven aan welke doelen voor welk team zijn (als er met twee personen wordt gespeeld). Deze LEDs kunnen natuurlijk ook dienen voor verschillende spellen. Bijvoorbeeld een spel waarbij telkens de LEDs van een random doel aan gaan en dat daar dan op geschoten moet worden.

Om voor elke ring dezelfde **LED-dichtheid** te behouden is het handig om altijd een afstand van $`\pi`$ cm tussen de LEDs op de ring te hebben. Dit is omdat voor het berekenen van de omtrek van een cirkel altijd $`\pi`$ nodig is. Het aantal LEDs is dan als volgt te berekenen:

$`OmtrekCirkel = 2 \pi r`$

Te verdelen over stukken met lengte $`\pi`$ geeft:

$`AantalLEDs = 2 \pi r / \pi = 2r \iff diameter`$

De hoeveelheid LEDs op een ring is dus gelijk aan de diameter van die ring

Omdat LEDs midden op de buitenrand zitten is de diameter het gemiddelde van de buitenmaat en de binnenmaat: 

$`AantalLEDs_{GroteCirkel} = (40cm+32cm)/2 = 36 \iff HoekTussenLEDs_{GroteCirkel} = 360°/36 = 10°`$

$`AantalLEDs_{KleineCirkel} = (30cm+22cm)/2 = 26 \iff HoekTussenLEDs_{kleineCirkel} = 360°/26 \approx 13.85°`$ 

## Trigger mechanisme
**TODO**

# Frame
**TODO**

# Elektronica bord

<img src="uploads/5342f3159e5a5e2993182a9540dd92fc/RocketLaunchHardwarePlaat_90Degree.PNG" alt="RocketLaunchHardwarePlaat_90Degree" height="600px">