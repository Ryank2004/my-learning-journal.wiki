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


## 15/10📅

### Het opzetten van een Next.js project

1. **Open de terminal** in VSCode:
   - Zorg dat je in de root van je project staat in de terminal.

2. **Gebruik `npx` om Next.js te installeren**:
   - Gebruik het volgende commando om Next.js te installeren zonder een nieuwe map aan te maken:
     ```bash
     npx create-next-app@latest .
     ```
   - Het `.` achter het commando betekent dat Next.js in de huidige map wordt geïnstalleerd.

3. **Pas de scripts aan in `package.json`**:
   - Nadat het installatieproces voltooid is, zal Next.js automatisch scripts toevoegen aan je `package.json`. Deze zouden er zo uit moeten zien:

     ```json
     "scripts": {
       "dev": "next dev",
       "build": "next build",
       "start": "next start",
       "lint": "next lint"
     }
     ```

4. **Start de development server**:
   - Start de development server met het volgende commando:
     ```bash
     npm run dev
     ```
   - Je kunt nu de app bekijken op `http://localhost:3000`.

5. **Controleer de werking**:
   - Ga naar je browser en open `http://localhost:3000`. Als alles goed is gegaan, zie je de standaard welkomstpagina van Next.js.

### Het opzetten van mijn filetree

In vergelijking met Sveltekit maakt Next.js geen gebruik van een lib map. Je moet zelf een component map maken in de app. In deze map maak je vervolgens een nieuwe map voor het component met daarin de naamvancomponent.js + module.css files.

Ik wacht nog even met componenten, eerst ga ik alle pagina's maken van de website. Dat zijn tot nu toe home, webinars, contourings en profile. Dit werkt hetzelfde als Sveltekit. Je maakt een map aan met daarin een page.js en module.css. Het enige verschil hier is dat je een apart CSS bestand is en niet allemaal samen in een bestand zoals bij sveltekit. Er staat module.css, zodat React snapt dat het geen globale CSS is en dat het alleen kan worden gebruikt op de componenten waar het word ingeladen.

Het layout.js bestand werkt hetzelfde als in Sveltekit. Hier kan je dingen plaatsen die je altijd op de pagina wilt hebben staan, zoals een header en Footer.

**Layout pagina**
```JSX
import "./globals.css";
import Navigation from "./components/Navigation/Navigation";

export const metadata = {
  title: "OnCollabarion",
  description: "Een platform voor radiotherapeuten",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <Navigation />
        <main>{children}</main>
      </body>
    </html>
  );
}
```

De metadata is de informatie die je normaal in de head van je HTML hebt staan.
Ook importeer je hier de globale CSS styling, zodat die overal word toegepast.

De functie Rootlayout is een speciaal component die de globale layout van mijn applicatie definieert.
` { children } ` is alle content van de pagina die moet worden gerenderd.

