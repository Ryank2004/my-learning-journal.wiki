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