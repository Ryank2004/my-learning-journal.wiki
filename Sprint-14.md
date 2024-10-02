# Week 1

## 23/09

### Kickoff sprint 14

Eind vorige week moesten we 3 projecten uitzoeken bij [FDND-Agency](https://github.com/fdnd-agency). Vandaag kregen we te horen bij welk project je zit en met wie. Ik heb mijn tweede keuze gekregen namelijk Oncollaboration samen met Eva, Zoë en Damian. 


**Oncollaboration**

Oncollaboration is een ontwerp voor een online platform voor samenwerking en kennisdeling tussen Indoneschische en Nederlandse radiotherapeuten.

Oncollaboration is het afstudeerwerk van oud-CMD student Sergio Eijben. Sergio is in opdracht van radiotherapeute Judi van Diessen van het Antoni van Leeuwenhoek ziekenhuis afgestudeerd op de vraag over hoe de samenwerking en kennisdeling tussen Indoneschische en Nederlandse radiotherapeuten te verbeteren.

Onze opdracht is dan om op basis van het aangeleverde ontwerp het online platform Oncollabration te ontwikkelen.

**Briefing**

In tegenstelling tot vorig jaar moesten we nu zelf onze opdrachtgever benaderen om een briefing in te plannen. We hadden alleen geen contactgegevens ontvangen, maar toevallig werkt Eva bij het AVL en kon Judi makkelijk via Teams bereiken.
Ze kon gelijk om 16.00 via Teams een briefing houden. We hebben vervolgens vragen voorbereid voor het gesprek.
Hier vind je onze briefing met alle benodigde informatie voor het project: [Briefing](https://icthva-my.sharepoint.com/:w:/r/personal/zoe_penner_hva_nl/_layouts/15/Doc.aspx?sourcedoc=%7B57B3B9A3-8061-46B2-A4FA-9BFEC8720364%7D&file=Debriefing%20Oncollaboration.docx&action=default&mobileredirect=true)

**Opzet project, afspraken en teamcanvas**

Ik heb de leertaak geforked en alle teamgenoten uitgenodigd, daarna heb ik Node.js en Sveltekit geïnstalleerd op de main branch.
We hebben afgesproken om vanuit hier op eigen branches te gaan werken. Om overzicht te krijgen binnen het team werken we met een [projectboard](https://github.com/users/Ryank2004/projects/5/views/1). 

Ook hebben we nog een [teamcanvas](https://miro.com/app/board/uXjVKjpQFeY=/) ingevuld om te achterhalen wat onze sterker/zwakke punten zijn, wat onze eigen doelen zijn en team doelen zijn. 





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