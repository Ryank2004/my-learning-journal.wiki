# Week 1

## 13/10📅

### Choices, Choices

**Het uitkiezen van een nieuw framework**

Vandaag heb ik met mijn team gekeken op jamstack.org naar verschillende frameworks. Er werden al gelijk een paar opties geclaimd, maar dat was niet erg. Ik heb gekozen voor het framework Next.js dat draait op de JS library React.

Ik heb dit framework gekozen, omdat ik React heel veel om mij heen zie. Ik begrijp dat het steeds minder gebruikt wordt, maar toch lijkt het me handig om te begrijpen. Zo kom ik er misschien ook achter waarom ik Sveltekit zoveel beter word beschouwd.

**Analyseren van Next.js**

Ik ben naar https://nextjs.org gegaan om me in te lezen over Next.js. Er stond gelijk een doorverwijzing voor het doornemen van de React basics voor als je die nog niet onder de knie had. 

**Wat is React?**

React is een JavaScript-bibliotheek die is ontwikkeld door Facebook voor het bouwen van gebruikersinterfaces, met name voor single-page applicaties. Het maakt gebruik van een componentgebaseerde architectuur, waarbij je herbruikbare UI-componenten kunt maken die de staat (state) van de applicatie beheren. React is vooral bekend om zijn snelheid en efficiëntie, dankzij het gebruik van een virtuele DOM (Document Object Model), wat zorgt voor snelle updates en rendering van de user interface.

1. **Componenten bouwen**: React is componentgebaseerd, wat betekent dat je je UI kunt opsplitsen in kleine, herbruikbare componenten. Elk component kan zijn eigen logica en rendering hebben.

2. **State management**: React maakt het eenvoudig om de staat (state) van een component bij te houden, wat handig is voor dynamische gegevens. Wanneer de state van een component verandert, zal React de UI automatisch bijwerken.

3. **Props doorgeven**: Je kunt gegevens doorgeven aan componenten via "props" (afkorting voor properties), wat helpt om componenten dynamisch te maken en data tussen ze te delen.

4. **Virtual DOM**: React gebruikt een virtuele DOM om efficiënt wijzigingen in de UI door te voeren. Dit betekent dat het alleen de delen van de pagina bijwerkt die zijn veranderd, wat zorgt voor betere prestaties.

5. **Declaratieve UI**: In React beschrijf je de UI op een declaratieve manier. Je vertelt React wat je wilt dat de UI eruitziet op basis van de huidige state, en React zorgt voor de rest.

6. **Event handling**: React biedt eenvoudige manieren om gebruikersinteracties (zoals klikken, invoer, etc.) af te handelen via events die je aan componenten kunt koppelen.

7. **React Hooks**: Dit zijn functies zoals `useState`, `useEffect`, en andere die het makkelijker maken om functies binnen functionele componenten te beheren, zonder klassen te gebruiken. Hooks zorgen voor state management en lifecycle functionaliteit.

8. **Routing (via libraries zoals React Router)**: Hoewel React zelf geen ingebouwde router heeft, kun je met behulp van libraries zoals React Router gemakkelijk routing in je applicatie implementeren.

### Wat is Next.js?

**Next.js** is een framework bovenop React die functies biedt zoals:

- **Server-Side Rendering (SSR)**: Pagina's worden op de server gerenderd, wat zorgt voor snellere laadtijden en betere SEO.
- **Static Site Generation (SSG)**: Next.js kan statische HTML-pagina's genereren tijdens de build voor betere prestaties.
- **Dynamic Routing**: In de nieuwste versie van Next.js wordt dynamische routing aangestuurd via de **app**-map, in plaats van de oudere **pages**-map.
- **API routes**: Next.js biedt geïntegreerde API routes, waarmee je backend API's kunt bouwen in dezelfde applicatie.

### Hoe werkt Next.js samen met React?

Next.js is volledig gebaseerd op React en ondersteunt dezelfde componentgebaseerde architectuur. Alle React-functies, zoals hooks en state management, blijven beschikbaar. De nieuwste versie van Next.js gebruikt de **app**-map voor:

- **Bestandsgebaseerde routing**: In plaats van de oude **pages**-map, organiseert de **app**-map de routes met een flexibeler opzet.
- **Server and Client Components**: Je kunt server- en clientgebaseerde componenten combineren om betere prestaties te krijgen.
- **Layouts**: De nieuwe versie introduceert een flexibeler systeem voor layouts, waardoor je makkelijk herbruikbare layouts kunt definiëren voor verschillende pagina's.

Next.js maakt het dus eenvoudiger om React-applicaties te bouwen met geoptimaliseerde rendering, betere routing, en geïntegreerde API-functionaliteiten.
