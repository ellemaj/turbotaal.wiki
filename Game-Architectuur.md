TurboTaal is ontwikkeld in TypeScript volgens de principes van Object-Oriented Programming (OOP). De game is volledig opgebouwd zonder externe game libraries of frameworks. Hierdoor is de structuur transparant, leerzaam en volledig controleerbaar.

De architectuur is gericht op duidelijke klassenscheiding, herbruikbaarheid van code en onderhoudbaarheid.

## Architectuurprincipes

Bij het ontwerpen van TurboTaal zijn de volgende principes toegepast:
- Object-Oriented Programming (OOP)
- Scheiding van verantwoordelijkheden (Single Responsibility Principle)
- Modulaire opbouw met classes en modules
- Duidelijke scheiding tussen logica, data en weergave

Elke class heeft één duidelijke taak binnen het systeem.

## Overzicht systeemstructuur

De game bestaat uit vier hoofdlagen:
- Presentation Layer (UI)
- Game Logic Layer
- Data Layer
- Core Engine Layer

Deze lagen communiceren met elkaar via objecten en methodes.

1. Presentation Layer (UI)

Deze laag bevat alle code die verantwoordelijk is voor de weergave in de browser.

Verantwoordelijkheden

Renderen van het circuit

Tonen van vragen en antwoordknoppen

Weergave van timer, snelheid en voortgang

Afhandelen van gebruikersinput (klikken, toetsenbord)

De UI bevat geen spelregels, maar roept methodes aan in de game logic.

2. Game Logic Layer

Deze laag bevat de kern van het spel en is volledig opgebouwd met TypeScript classes.

Belangrijke classes

Voorbeelden van classes:

Game – regelt de algemene spelstatus

Race – beheert het verloop van een race

Player – bewaart spelerdata (tijd, snelheid, fouten)

QuestionManager – selecteert en controleert vragen

Track – bevat eigenschappen van een circuit

Taken

Controleren van antwoorden

Berekenen van snelheidsveranderingen

Bijhouden van tijd en voortgang

Bepalen van winst/verlies

3. Data Layer

De Data Layer beheert alle spelinhoud.

Inhoud

Vraagsets per circuit

Moeilijkheidsniveaus

Configuraties van tracks

Spelerresultaten

Deze data wordt via aparte TypeScript modules geladen, zodat content kan worden aangepast zonder de game logic te wijzigen.

4. Core Engine Layer

De Core Engine vormt de technische basis van de game.

Taken

Game loop (updaten van spelstatus)

Tijdmetingen

Coördinatie tussen UI en Game Logic

Deze laag bevat geen spelinhoud, alleen technische ondersteuning.

Technische opzet

TurboTaal is opgebouwd met:

TypeScript voor typeveiligheid en schaalbaarheid

Node modules voor projectstructuur en buildproces

ES modules voor duidelijke bestandsstructuur

Er worden geen externe game engines of libraries gebruikt. Alle functionaliteit is zelf geïmplementeerd.

Communicatiestructuur

De onderdelen communiceren als volgt:

UI → Game → Race → QuestionManager → Data
Data → QuestionManager → Race → Game → UI


Hierdoor blijft elke laag onafhankelijk en overzichtelijk.

Voordelen van deze architectuur

Deze opzet zorgt voor:

Goed testbare code

Duidelijke taakverdeling binnen het team

Makkelijk uitbreidbaar systeem

Professionele softwarestructuur volgens OOP-principes

Uitbreidbaarheid

Door het gebruik van classes en interfaces kunnen eenvoudig nieuwe onderdelen worden toegevoegd, zoals:

Nieuwe circuits als Track subclass

Extra spelmodi

Nieuwe vraagtypes

Zonder bestaande code te breken.