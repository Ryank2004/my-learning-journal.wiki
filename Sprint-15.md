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

Hier in het stukje code staat al dat ik een Navigation component inlaad.
Dat klopt, want die heb ik ook gemaakt.

Ik heb wat aanpassingen moeten maken, want in mijn Sveltekit project maak ik gebruik van de `page` store.
In Next.js maak je gebruik van een hook, dat is een speciaal soort functie die het mogelijk maakt om bepaalde functionaliteiten in functionele componenten te gebruiken. In Next.js is usePathname een hook die wordt geïmporteerd vanuit next/navigation. Deze hook geeft mij toegang tot het huidige path van de URL binnen de Next.js-applicatie. Zo kan ik de active class toepassen als "pathname" overeen komt met de URL.

Ik gebruik de startsWith functie ipv de `===` operator, zodat een subpagina binnen de de pagina's ook een active state hebben. Bij een aparte webinar heeft de navigatie nog steeds een actie state bij /webinars. Dit komt doordat de URL nog steeds start met /Webinars, want de URL is /webinars/webinar-1

In Next.js worden alle componenten standaard serverside gerenderd. Ik heb specifiek moeten zeggen dat dit een client component is met `"user client"`, want het component moet de URL ophalen uit de browser.

- **Server Components**:
  - Worden **gerenderd op de server** en kunnen **server-side** logica uitvoeren, zoals het ophalen van data uit een database of API zonder dat de client (browser) hierbij betrokken is.
  - Server Components **hebben geen toegang** tot browser-specifieke API's zoals de URL, `window`, `document`, en andere browserfunctionaliteiten, omdat ze niet in de browser draaien.
  - Deze componenten sturen **voorgegenereerde HTML** naar de client, wat leidt tot betere prestaties en minder JavaScript op de client.

- **Client Components**:
  - Worden **gerenderd in de browser** (client-side), en hebben daarom **wel toegang** tot zaken zoals de huidige URL, browser-events, en dynamische gebruikersinteracties.
  - Client Components kunnen gebruik maken van **React hooks** zoals `useState`, `useEffect`, en in dit geval **`usePathname`**, omdat die afhankelijk zijn van de client (browser) voor hun functionaliteit.


**Navigation component**
```Javascript
"use client";

import { usePathname } from 'next/navigation';
import styles from './Navigation.module.css';

export default function Navigation() {
    const pathname = usePathname();

    return (
      <nav className={styles.nav}>
        <ul className={styles.ul}>
          <li>
            <a href="/" className={`${styles.link} ${pathname === '/' ? styles.active : ''}`}>
              <svg className='icon' xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960" width="24px" fill="currentColor">
                <path d="M240-200h120v-240h240v240h120v-360L480-740 240-560v360Zm-80 80v-480l320-240 320 240v480H520v-240h-80v240H160Zm320-350Z"/>
              </svg>
              Home
            </a>
          </li>
          <li>
            <a href="/webinars" className={`${styles.link} ${pathname.startsWith('/webinars') ? styles.active : ''}`}>
              <svg className='icon' xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960" width="24px" fill="currentColor">
                <path d="M840-120v-640H120v320H40v-320q0-33 23.5-56.5T120-840h720q33 0 56.5 23.5T920-760v560q0 33-23.5 56.5T840-120ZM360-400q-66 0-113-47t-47-113q0-66 47-113t113-47q66 0 113 47t47 113q0 66-47 113t-113 47Zm0-80q33 0 56.5-23.5T440-560q0-33-23.5-56.5T360-640q-33 0-56.5 23.5T280-560q0 33 23.5 56.5T360-480ZM40-80v-112q0-34 17.5-62.5T104-298q62-31 126-46.5T360-360q66 0 130 15.5T616-298q29 15 46.5 43.5T680-192v112H40Zm80-80h480v-32q0-11-5.5-20T580-226q-54-27-109-40.5T360-280q-56 0-111 13.5T140-226q-9 5-14.5 14t-5.5 20v32Zm240-400Zm0 400Z"/>
              </svg>
              Webinars
            </a>
          </li>
          <li>
            <a href="/contourings" className={`${styles.link} ${pathname.startsWith('/contourings') ? styles.active : ''}`}>
              <svg className='icon' xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960" width="24px" fill="currentColor">
                <path d="M200-80q-33 0-56.5-23.5T120-160v-560q0-33 23.5-56.5T200-800h40v-80h80v80h320v-80h80v80h40q33 0 56.5 23.5T840-720v560q0 33-23.5 56.5T760-80H200Zm0-80h560v-560H200v560Zm160 0v-72l-72-84q-11-11-19.5-30t-8.5-44q0-13 2.5-25.5T271-440q-5-11-8-23.5t-3-26.5q0-25 8.5-44t19.5-30l72-84v-72h60v83q0 5-7 19l-80 94q-7 8-10 16.5t-3 17.5q0 20 13 34.5t33 14.5q9 0 17-3t14-10q17-17 38.5-26t44.5-9q23 0 44.5 9t38.5 26q7 7 15 10t16 3q20 0 33-14.5t13-33.5q0-9-3.5-17.5T627-523l-80-95q-4-4-5.5-9t-1.5-10v-83h60v72l73 86q14 16 20.5 34.5T700-489q0 13-3.5 25.5T688-440q6 12 9 24.5t3 25.5q0 25-8.5 44T672-316l-72 84v72h-60v-83q0-6 7-19l80-94q7-8 10-17t3-18q-11 5-22 7.5t-23 2.5q-20 0-40-8t-35-24q-7-8-17.5-12t-22.5-4q-11 0-21.5 4T440-413q-15 16-34.5 24t-39.5 8q-12 0-23.5-2.5T320-391q0 9 3 18t10 17l80 94q3 5 5 9.5t2 9.5v83h-60Zm-160 0v-560 560Z"/>
              </svg>
              Contouring
            </a>
          </li>
          <li>
            <a href="/profile" className={`${styles.link} ${pathname.startsWith('/profile') ? styles.active : ''}`}>
              <svg className='icon' xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960" width="24px" fill="currentColor">
                <path d="M480-480q-66 0-113-47t-47-113q0-66 47-113t113-47q66 0 113 47t47 113q0 66-47 113t-113 47ZM160-160v-112q0-34 17.5-62.5T224-378q62-31 126-46.5T480-440q66 0 130 15.5T736-378q29 15 46.5 43.5T800-272v112H160Zm80-80h480v-32q0-11-5.5-20T700-306q-54-27-109-40.5T480-360q-56 0-111 13.5T260-306q-9 5-14.5 14t-5.5 20v32Zm240-320q33 0 56.5-23.5T560-640q0-33-23.5-56.5T480-720q-33 0-56.5 23.5T400-640q0 33 23.5 56.5T480-560Zm0-80Zm0 400Z"/>
              </svg>
              Profile
            </a>
          </li>
        </ul>
      </nav>
    )
}
```

## 20/10📅

### Het ophalen van data met Next.js

Om de gegevens voor de webinars op te halen, maak ik gebruik van een functie genaamd fetchData. Deze functie werkt asynchroon, wat betekent dat ik de data ophaal zonder dat de rest van de applicatie moet wachten totdat alles is binnengekomen. Ik maak twee API-aanvragen tegelijk en wacht op beide met behulp van Promise.all. Zodra de data binnen is, zet ik het om naar een bruikbaar formaat met .json() en retourneer ik het in een object.

Binnen de Home functie gebruik ik de opgehaalde data om de nieuwste webinars weer te geven. Met behulp van de map() methode loop ik door de array van webinars en geef ik elk webinar dynamisch weer. Hierbij gebruik ik de key om ervoor te zorgen dat elk element uniek is, zodat React efficiënter weet welk item het moet updaten. Ik pas ook mijn CSS-modules toe om ervoor te zorgen dat elk onderdeel de juiste styling heeft. Zo wordt alles netjes weergegeven op de pagina.


```javascript

import styles from "./page.module.css";
import WebinarOverview from './components/Webinar-overview/webinarOverview';

const baseURL = 'https://fdnd-agency.directus.app/items/';

async function fetchData() {
  const webinarUrl = `${baseURL}avl_webinars?fields=*.*.*&sort[]=-date`;
  const contouringUrl = `${baseURL}avl_contourings?fields=*.*.*`;

  const [webinarsRes, contouringsRes] = await Promise.all([
    fetch(webinarUrl),
    fetch(contouringUrl),
  ]);

  const webinars = await webinarsRes.json();
  const contourings = await contouringsRes.json();

  return { webinars: webinars.data, contourings: contourings.data };
}

export default async function Home() {
  const { webinars, contourings } = await fetchData();

  // Zorg ervoor dat je de eerste 4 webinars pakt nadat ze zijn opgehaald
  const newestWebinars = webinars.slice(0, 4);

  return (
    <main className={ styles.main }>
      <h1 className={styles.h1}>Home</h1>
      <section>
        <h2 className={styles.h2}>Webinars</h2>
        <div className={styles.carrousel}>
          {newestWebinars.map((webinar, index) => (
            <div className={styles.kaart} key={index}>
              <WebinarOverview {...webinar} />
            </div>
          ))}
        </div>
        <a className={styles.a} href="/webinars">SEE ALL WEBINARS</a>
      </section>
    </main>
  );
}

```

In het WebinarOverview component werk ik met een client-side component, wat betekent dat de code op de client wordt uitgevoerd. Ik gebruik CSS-modules om de styling lokaal te houden en conflicten met andere componenten te voorkomen. Het component ontvangt data via props, zoals de titel, thumbnail, duur, sprekers, en categorieën van elk webinar. Deze data wordt vanaf de homepagina doorgegeven via de spread operator (...webinar), waardoor elke eigenschap van het webinar-object als losse props naar het component gaat.

```javascript

'use client';  // Dit maakt het een client-side component

import styles from "./webinarOverview.module.css";

const WebinarOverview = ({ slug = "", thumbnail = "", duration = "", title = "", speakers = [], categories = [] }) => {
  return (
    <article className={styles.webinarCard}>
      <a className={styles.a} href={`/webinars/${slug}`}>
        <div className={styles.containerImage}>
          <img
            className={styles.img}
            src={`https://fdnd-agency.directus.app/assets/${thumbnail.id}`}
            alt="thumbnail"
          />
          <p className={styles.duration}>{duration}</p>
        </div>
        <h3 className={styles.h3}>{title}</h3>
        <p className={styles.speakers}>
          {speakers.map((speaker, index) => (
            <span key={index}>{speaker.avl_speakers_id.fullname}</span>
          ))}
        </p>
        <div className={styles.categories}>
          {categories.map((category, index) => (
            <p className={styles.category} key={index}>
              {category.avl_categories_id.name}
            </p>
          ))}
        </div>
      </a>
    </article>
  );
};

export default WebinarOverview;


```
## 23/10📅

### Testen

Ik heb een lighthouse test uitgevoerd waarbij de performer best laag was. Hier op desktop kreeg ik een 79 en op mobiel was het 61. Dit komt voornamelijk door de lange laadtijd van de images.

<img width="1012" alt="Screenshot 2024-10-25 a t 12 54 17" src="https://github.com/user-attachments/assets/b2687972-f993-4657-9a6d-b256f6bacd66">

Ik ben er achter gekomen dat Next.js een ingebouwd Image component heeft. Dit zorgt voor de optimalisatie van de images. Dit bevat lazy loading, automatische compressie, en het genereren van verschillende afbeeldingsformaten voor responsieve weergave op verschillende schermgroottes. Zie hier het resultaat als ik dat toepas:

![Screenshot 2024-10-25 at 13 01 11](https://github.com/user-attachments/assets/d50922c1-dfb0-4898-aa1b-fe5a8369129b)

## 25/10📅

### Presentatie Next.js

**Standpunt**

Ik gebruik Next.js voor een klein project en ben nieuw met framework.

**Pluspunten:**

1. Sterk ecosysteem en brede community:
Next.js is een van de meest populaire frameworks binnen het JavaScript-ecosysteem, met een grote community en uitgebreide bibliotheken. Dit zorgt voor veel beschikbare tools, tutorials, en integraties, wat het makkelijker maakt om oplossingen te vinden en snel te ontwikkelen.

2. Server-Side Rendering (SSR) en Static Site Generation (SSG):
Next.js biedt krachtige mogelijkheden voor Server-Side Rendering en Static Site Generation. Dit verbetert de prestaties en SEO van de applicaties, omdat pagina's kunnen worden gegenereerd op de server of als statische bestanden. Ook biedt Next.js ondersteuning voor Incremental Static Regeneration (ISG), wat betekent dat je statische pagina's kunt vernieuwen zonder een volledige herbouw.

3. API Routes:
Next.js heeft ingebouwde ondersteuning voor API-routes, waardoor je server-side functionaliteit (zoals API-endpoints) in dezelfde codebase kunt beheren zonder een aparte backend. Dit maakt het een volwaardig full-stack framework.
React als basis:
Doordat Next.js bovenop React is gebouwd, biedt het toegang tot het uitgebreide ecosysteem en de tools van React, zoals de React DevTools en de Context API. Voor ontwikkelaars die al bekend zijn met React is de leercurve van Next.js relatief laag.

4. Flexibiliteit in rendering:
Met de komst van Server Components en Client Components in de nieuwste versie biedt Next.js ontwikkelaars veel controle over de rendering, waardoor ze kunnen kiezen wanneer een component op de server of client wordt gerenderd. Dit is vooral nuttig voor het optimaliseren van performance en het beheren van client-side interacties.

5. Image optimalisatie:
Next.js biedt een ingebouwde ```<Image />``` component die afbeeldingen automatisch optimaliseert voor de beste prestaties. Dit omvat lazy loading, automatische compressie, en het genereren van verschillende afbeeldingsformaten voor responsieve weergave op verschillende schermgroottes.

**Minpunten:**

1. Complexiteit in Server/Client Components:
De scheiding tussen Server Components en Client Components kan verwarrend zijn voor beginners, omdat je moet weten wanneer en waar je data moet ophalen en hoe het verschilt tussen client-side en server-side rendering.

2. Zwaarder framework:
Next.js heeft relatief meer overhead vanwege zijn vele ingebouwde functionaliteiten. Voor kleinere projecten kan het daarom wat overkill zijn en voelt het soms wat "zwaar" in vergelijking met lichtergewicht frameworks zoals SvelteKit.

3. Steilere leercurve voor volledige optimalisatie:
Hoewel Next.js gemakkelijk te starten is, kan het lastiger zijn om de volledige kracht en flexibiliteit van het framework te benutten zonder diepgaande kennis van React en server-rendering.

4. Geen CSS-in-JS standaard:
Next.js biedt geen standaard CSS-in-JS oplossing, wat betekent dat ontwikkelaars een CSS-oplossing zoals styled-components of Emotion zelf moeten integreren als ze dat willen gebruiken. Hoewel dit flexibiliteit biedt, kan het voor nieuwere gebruikers verwarrend zijn.





