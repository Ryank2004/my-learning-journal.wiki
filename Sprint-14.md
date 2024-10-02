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

Ook hebben we nog een [teamcanvas](https://miro.com/app/board/uXjVKjpQFeY=/) ingevuld om te achterhalen wat onze sterker/zwakke punten zijn, wat onze eigen doelen zijn en team doelen zijn. 

## 24/09📅

Ik heb vandaag gebeld in Teams met mijn groep om de User Stories, taken en code conventies te bespreken. we hebben alle taken in het [projectboard](https://github.com/users/Ryank2004/projects/5/views/1) gezet. Hier vind je ook de code conventies.

Dit is de door ons gekozen [User Story](https://github.com/Ryank2004/Oncollaboration-Sprint-14/issues/9)

### Breakdownschets navbar

Ik heb ook een breakdownschets gemaakt van de mobiele navigatiebalk en daarna ben ik op mijn eigen branch begonnen.
Ik ben er achter gekomen dat je met ```+layout.svelte```  dingen kan maken die op elke pagina blijven te staan, zoals een navigatiebalk dus. In deze file moet je ```<slot />``` neerzetten. Dat renderd de content van de pagina.

**Breakdownschets**

![IMG_2405](https://github.com/user-attachments/assets/54b4b235-3ac4-4fb5-b211-09a0326a379b)

**Navbar mobiel met active state**

Ik heb dit design overgenomen uit het Figma design. Er is een breakpoint op 600px waarbij alles wat groter word. Vanaf 1000px komt er een ander design.

<img width="443" alt="Screenshot 2024-10-02 at 15 05 18" src="https://github.com/user-attachments/assets/3192cb9a-5972-4e06-b09e-3aeedb2005cc">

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

### Navbar desktop bouwen



![IMG_2406](https://github.com/user-attachments/assets/00facd8d-d9b1-41f2-88dd-127897656d04)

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