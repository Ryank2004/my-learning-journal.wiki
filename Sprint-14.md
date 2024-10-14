# Week 1

## 23/09📅

### Kickoff sprint 14

Eind vorige week moesten we 3 projecten uitzoeken bij [FDND-Agency](https://github.com/fdnd-agency). Vandaag kregen we te horen bij welk project je zit en met wie. Ik heb mijn tweede keuze gekregen namelijk Oncollaboration samen met Eva, Zoë en Damian. 


### Oncollaboration

Oncollaboration is een ontwerp voor een online platform voor samenwerking en kennisdeling tussen Indoneschische en Nederlandse radiotherapeuten.

Oncollaboration is het afstudeerwerk van oud-CMD student Sergio Eijben. Sergio is in opdracht van radiotherapeute Judi van Diessen van het Antoni van Leeuwenhoek ziekenhuis afgestudeerd op de vraag over hoe de samenwerking en kennisdeling tussen Indoneschische en Nederlandse radiotherapeuten te verbeteren.

Onze opdracht is dan om op basis van het aangeleverde ontwerp het online platform Oncollabration te ontwikkelen.

### Briefing

In tegenstelling tot vorig jaar moesten we nu zelf onze opdrachtgever benaderen om een briefing in te plannen. We hadden alleen geen contactgegevens ontvangen, maar toevallig werkt Eva bij het AVL en kon Judi makkelijk via Teams bereiken.
Ze kon gelijk om 16.00 via Teams een briefing houden. We hebben vervolgens vragen voorbereid voor het gesprek.
Hier vind je onze briefing met alle benodigde informatie voor het project: [Briefing](https://icthva-my.sharepoint.com/:w:/r/personal/zoe_penner_hva_nl/_layouts/15/Doc.aspx?sourcedoc=%7B57B3B9A3-8061-46B2-A4FA-9BFEC8720364%7D&file=Debriefing%20Oncollaboration.docx&action=default&mobileredirect=true)

**Opzet project, afspraken en teamcanvas**

Ik heb de leertaak geforked en alle teamgenoten uitgenodigd, daarna heb ik Node.js en Sveltekit geïnstalleerd op de main branch.
We hebben afgesproken om vanuit hier op eigen branches te gaan werken. Om overzicht te krijgen binnen het team werken we met een [projectboard](https://github.com/users/Ryank2004/projects/5/views/1). 

### Teamcanvas
Ook hebben we nog een teamcanvas ingevuld om te achterhalen wat onze sterker/zwakke punten zijn, wat onze eigen doele
<img width="960" alt="Screenshot 2024-10-14 at 12 37 01" src="https://github.com/user-attachments/assets/028b19bd-e3d9-46d6-85a1-4cb1e7e15651">
n zijn en team doelen zijn. 


## 24/09📅

Ik heb vandaag gebeld in Teams met mijn groep om de User Stories, taken en code conventies te bespreken. we hebben alle taken in het [projectboard](https://github.com/users/Ryank2004/projects/5/views/1) gezet. Hier vind je ook de code conventies.

Dit is de door ons gekozen [User Story](https://github.com/Ryank2004/Oncollaboration-Sprint-14/issues/9)

### Breakdownschets navbar

Ik heb ook een breakdownschets gemaakt van de mobiele navigatiebalk en daarna ben ik op mijn eigen branch begonnen.
Ik ben er achter gekomen dat je met ```+layout.svelte```  dingen kan maken die op elke pagina blijven te staan, zoals een navigatiebalk dus. In deze file moet je ```<slot />``` neerzetten. Dat renderd de content van de pagina.

**Breakdownschets**

![IMG_2405](https://github.com/user-attachments/assets/54b4b235-3ac4-4fb5-b211-09a0326a379b)

### Navbar mobiel met active state

Ik heb dit design overgenomen uit het Figma design. Er is een breakpoint op 600px waarbij alles wat groter word. Vanaf 1000px komt er een ander design.

<img width="443" alt="Screenshot 2024-10-02 at 15 05 18" src="https://github.com/user-attachments/assets/3192cb9a-5972-4e06-b09e-3aeedb2005cc">

**HTML**
Dit is mijn html structuur. Ik heb ervoor gezorgd dat wanneer de URL overeen komt met de "pathname" het list item een active state krijgt.
Hiervoor moest ik in javascript wel page importeren. 

```html

<nav>
  <ul>
    <li>
      <a href="/" class:active={$page.url.pathname === '/'}>
        <svg class='icon' xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960" width="24px" fill="currentColor"><path d="M240-200h120v-240h240v240h120v-360L480-740 240-560v360Zm-80 80v-480l320-240 320 240v480H520v-240h-80v240H160Zm320-350Z"/></svg>Home
      </a>
    </li>
    <li>
      <a href="/webinars" class:active={$page.url.pathname === '/webinars'}>
        <svg class='icon' xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960" width="24px" fill="currentColor"><path d="M840-120v-640H120v320H40v-320q0-33 23.5-56.5T120-840h720q33 0 56.5 23.5T920-760v560q0 33-23.5 56.5T840-120ZM360-400q-66 0-113-47t-47-113q0-66 47-113t113-47q66 0 113 47t47 113q0 66-47 113t-113 47Zm0-80q33 0 56.5-23.5T440-560q0-33-23.5-56.5T360-640q-33 0-56.5 23.5T280-560q0 33 23.5 56.5T360-480ZM40-80v-112q0-34 17.5-62.5T104-298q62-31 126-46.5T360-360q66 0 130 15.5T616-298q29 15 46.5 43.5T680-192v112H40Zm80-80h480v-32q0-11-5.5-20T580-226q-54-27-109-40.5T360-280q-56 0-111 13.5T140-226q-9 5-14.5 14t-5.5 20v32Zm240-400Zm0 400Z"/></svg>Webinars
      </a>
    </li>
    <li>
      <a href="/contouring" class:active={$page.url.pathname === '/contouring'}>
        <svg class='icon' xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960" width="24px" fill="currentColor"><path d="M200-80q-33 0-56.5-23.5T120-160v-560q0-33 23.5-56.5T200-800h40v-80h80v80h320v-80h80v80h40q33 0 56.5 23.5T840-720v560q0 33-23.5 56.5T760-80H200Zm0-80h560v-560H200v560Zm160 0v-72l-72-84q-11-11-19.5-30t-8.5-44q0-13 2.5-25.5T271-440q-5-11-8-23.5t-3-26.5q0-25 8.5-44t19.5-30l72-84v-72h60v83q0 5-7 19l-80 94q-7 8-10 16.5t-3 17.5q0 20 13 34.5t33 14.5q9 0 17-3t14-10q17-17 38.5-26t44.5-9q23 0 44.5 9t38.5 26q7 7 15 10t16 3q20 0 33-14.5t13-33.5q0-9-3.5-17.5T627-523l-80-95q-4-4-5.5-9t-1.5-10v-83h60v72l73 86q14 16 20.5 34.5T700-489q0 13-3.5 25.5T688-440q6 12 9 24.5t3 25.5q0 25-8.5 44T672-316l-72 84v72h-60v-83q0-6 7-19l80-94q7-8 10-17t3-18q-11 5-22 7.5t-23 2.5q-20 0-40-8t-35-24q-7-8-17.5-12t-22.5-4q-11 0-21.5 4T440-413q-15 16-34.5 24t-39.5 8q-12 0-23.5-2.5T320-391q0 9 3 18t10 17l80 94q3 5 5 9.5t2 9.5v83h-60Zm-160 0v-560 560Z"/></svg>Contouring
      </a>
    </li>
    <li>
      <a href="/profile" class:active={$page.url.pathname === '/profile'}>
        <svg class='icon'xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960" width="24px" fill="currentColor"><path d="M480-480q-66 0-113-47t-47-113q0-66 47-113t113-47q66 0 113 47t47 113q0 66-47 113t-113 47ZM160-160v-112q0-34 17.5-62.5T224-378q62-31 126-46.5T480-440q66 0 130 15.5T736-378q29 15 46.5 43.5T800-272v112H160Zm80-80h480v-32q0-11-5.5-20T700-306q-54-27-109-40.5T480-360q-56 0-111 13.5T260-306q-9 5-14.5 14t-5.5 20v32Zm240-320q33 0 56.5-23.5T560-640q0-33-23.5-56.5T480-720q-33 0-56.5 23.5T400-640q0 33 23.5 56.5T480-560Zm0-80Zm0 400Z"/></svg>Profile
      </a>
    </li>
  </ul>
</nav>

```

**CSS active state**

```css
li a.active {
    color: var(--primary-color);
    border-top: var(--border-nav);
    padding-top: calc(.7em - 2px);
  }
```

## 25/09📅

### Wireframes

We hebben vandaag een presentatie gehad over statische en dynamische data. 
We hebben een paar opdrachten gemaakt waarbij we zelf moesten kiezen welke data statisch of dynamisch was op een artikelen website. 

Vervolgens moesten we in ons groepje Wireframes schetsen van ons project en hetzelfde doen. Bij deze Wireframe hebben we gekeken wat voor data het is als het dan dynamisch was. Zie hier:

![Image (1)](https://github.com/user-attachments/assets/5d0b0b0a-5e22-4d8e-a82e-bea0de2359dd)
![Image (2)](https://github.com/user-attachments/assets/cf786fe3-ade7-429d-90e0-5a07f4416842)
![Image (3)](https://github.com/user-attachments/assets/91907dcb-810e-471d-ae75-c66b025ced7b)
![Image](https://github.com/user-attachments/assets/304ef180-9133-456d-a10b-0777fdf37872)

### Data model

Vervolgens hebben we een Data model gemaakt. Dit is hoe we de Directus omgeving gaan inrichten. Hier moet goed over nagedacht worden. Waar hoort wat bij en wat zijn de relaties?

### Sitemap

![image](https://github.com/user-attachments/assets/2e188390-e30f-45e9-bfec-b60e98b7658b)

## 27/09📅

### Eerste mentor dag

Vandaag was er een code review op de eerste HTML van de eerstejaars.
Ik heb verschillende studenten gereviewd, waaronder een paar uit mijn mentor groepje.
Ik heb geprobeerd er op te letten om documentatie toe te voegen en heel duidelijk te zijn.
Ook heb ik referenties naar hun eigen code gemaakt.

Matthijs: https://github.com/Matthijs217/the-client-website/issues/2
Ties: https://github.com/Ties7/the-client-website/issues/2
Ravi: https://github.com/Ravirkt/the-client-website/issues/1
Branco: https://github.com/Brancovanbeek/the-client-website/issues/3

### Redesign navbar desktop

Ik heb vandaag een redesign gedaan voor de navigatiebalk voor desktop.

Dit is hoe hij er eerst uitzag. Wij als team vonden het niet mooi en handig. Het is namelijk best wel een andere stijl dan de mobiele versie. Ook staat er "start search" terwijl daaronder een searchbar zit. Ook hoeven we niet het logo van het AVL te gebruiken.
<img width="758" alt="Screenshot 2024-10-02 at 15 16 28" src="https://github.com/user-attachments/assets/fca55195-8a66-4388-830d-111c82d0fd5a">

### Breakdownschets navbar desktop

Ik heb de stijl van de mobiele versie overgenomen met de icons. Ook gaan we een eigen logo maken. Dit design is veel makkelijker met breakpoints.

**Breakdownschets**
![IMG_2406](https://github.com/user-attachments/assets/00facd8d-d9b1-41f2-88dd-127897656d04)

### Navbar desktop bouwen

Ik hoef maar een paar dingen aan te passen voor het breakpoint voor het aanpassen van de positie van de navbar. Ook moest ik de active state aanpassen.

**CSS**

```css
@media (min-width: 1080px) {
    .slot {
      margin-top: 64px;
    }

    nav {
      bottom: auto;
      top: 0;
      box-shadow: 0px 4px 17px 0px rgba(0,0,0,0.3);
      padding: 0;
    }

    ul {
      justify-content: right;
    }

    li a {
      flex-direction: row-reverse;
      padding: 1em .5em;
      margin-right: 1.5em;
      font-weight: 700;
    }

    li a.active {
      padding-top: 1em;
      border-bottom: var(--border-nav);
      padding-bottom: calc(1em - 3px);
      border-top: 0;
    }

    .icon {
      width: 32px;
      height: 32px;
      margin-left: .4em;
    }
  }

  @media (min-width: 1920px) {
    .slot {
      margin-top: 72px;
    }

    li a {
      font-size: var(--font-size-3);
    }
  }

```






###

# Week 2

## 30/09📅

### Mobiele carrousel

<img width="548" alt="Screenshot 2024-10-01 at 19 28 41" src="https://github.com/user-attachments/assets/ff0ffa2a-0c42-4911-ba24-6ac0a7a403d4">


Vandaag heb ik aan mijn nieuwe taak gewerkt. Zoë heeft een component gemaakt genaamd WebinarCard. Hier haalt ze de benodigde data op uit Directus en stijlt ze die op de juiste manier. Mijn taak is om van deze kaartjes op de homepagina een carrousel te maken. 
Dit was best simpel. Ik heb om het component een carrousel class gemaakt en binnen de #each loop heb ik een kaart class gemaakt.

```Html

<main>
  <section class="carrousel">
    {#each data.webinars as webinar}
      <div class="kaart">
        <WebinarCard 
          slug = {webinar.slug}
          thumbnail = {webinar.thumbnail}
          duration = {webinar.duration}
          title = {webinar.title}
          speakers = {webinar.speakers}
          categories = {webinar.categories} />
      </div>
    {/each}
  </section>
</main>

```

Vervolgens heb ik styling toegepast om het een slider te maken.
Met ```flex: 0 0 calc``` heb ik gezegd dat het kaartje 100% moet zijn - 20% procent, zodat het volgende kaartje al zichtbaar is. Dat maakt het duidelijk dat je kan swipen voor de gebruiker. Zoë had een ```max-width``` op de kaartjes gezet dus op een geven moment werd de kaart class groter dan het component. Dit zorgt voor veel lege ruimte tussen de kaartjes, daarom staat er vanaf 500px ```flex: 0 0 auto```

```CSS
<style>
  .carrousel {
    display: flex;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    scroll-padding-left: 0px;
    width: 100vw;
    -webkit-overflow-scrolling: touch;
    scroll-behavior: smooth;
  }

  .kaart {
    flex: 0 0 calc(100% - 20%);
    scroll-snap-align: start;
    border-radius: 10px;
    padding: 10px;
    box-sizing: border-box;
  }

 .carrousel::-webkit-scrollbar {
    display: none;
  }

  @media screen and (min-width: 500px){
    .kaart {
      flex: 0 0 auto;
    }
  }
</style>
```

## 02/10📅

### Design Critique workshop

We hebben opdracht gekregen om in een groep van 6 mensen die niet in hetzelfde project te zitten. We moeten ons design verantwoorden aan de groep en die moeten tip's en top's geven. We moeten naar het design kijken met 3 principes in gedachten.

1. Good design makes a product understandable
2. Good design is thorough down to the last detail
3. Good design is as little design as possible

Dit zijn de issues waarbij ik aan deel heb genomen:

Zaineb: https://github.com/Patrickkhr/lose-your-head-the-client-case/issues/38 <br>
Yujing: https://github.com/yujing-student/lose-your-head-the-client-case/issues/3 <br>
Akiko: https://github.com/Akikosophia/tumi-mundo/issues/2 <br>
Koen: https://github.com/fdnd-agency/deloitte/issues/41 <br>

Dit is mijn ontvangen issue: https://github.com/Ryank2004/Oncollaboration-Sprint-14/issues/36

## 04/10📅

### Code & Design review

Vandaag hebben we feedback ontvangen van andere groepen en Justus. Ik had nog een paar laatste aanpassingen gepushed, want mijn carrousel was nog niet helemaal af. Ik moest nog een header in een bepaald font erbij zetten, margin's op de main plaatsen en een button maken.
Zie hier de laatste [commit](https://github.com/Ryank2004/Oncollaboration-Sprint-14/commit/235a6a6687e30d2d59d35317a115b5a9fca81d07) voor dat ik ging mergen. 

Mergen was nog al een opgave, omdat er al veel nieuwe dingen naar de main waren gepushed. IK heb toen goed gekeken naar de pull-request en alle benodigde aanpassingen gedaan, toen is het uiteindelijk goed gegaan. Na de merge zag ik de contouring kaartjes die gemaakt waren door Damian. Hierop heb ik de classes van mijn carrousel hergebruikt. Nu hebben we 2 soorten carrousels. 

Hier zijn de reviews van de peers en Justus:

https://github.com/Ryank2004/Oncollaboration-Sprint-14/issues/55 <br>
https://github.com/Ryank2004/Oncollaboration-Sprint-14/issues/56 <br>
https://github.com/Ryank2004/Oncollaboration-Sprint-14/issues/57 <br>