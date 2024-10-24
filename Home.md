# [Justify TechStack](https://github.com/fdnd-task/justify-your-tech-stack/blob/main/docs/INSTRUCTIONS.md)

# Gekozen TechStack 🗼
Static Site Generator: Astro
Headless CMS: Directus
Hosting & Deployment platform: Vercel

## Astro 🧑‍🚀
### Wat is Astro ❔
Astro is een webframework voor het bouwen van contentgestuurde websites. Het is vooral bekend voor het introduceren van een nieuwe frontend-architectuur die de complexiteit van JavaScript vermindert in vergelijking met andere frameworks. Het biedt uitstekende performance en SEO-optimalisatie, wat het bijzonder geschikt maakt voor websites waar snelheid en zichtbaarheid belangrijk zijn.

## Voordelen ✅
Met Astro kun je websites bouwen die qua performance uitzonderlijk goed zijn door onder andere partial hydration. Dit betekent dat alleen de noodzakelijke JavaScript wordt geladen, waardoor pagina's sneller laden. Dit is vooral belangrijk voor SEO en gebruikerservaring.
Daarnaast is Astro schaalbaar en flexibel. Het ondersteunt componenten uit andere frameworks zoals React, Svelte, en Vue, wat betekent dat je voor specifieke delen van je website kunt kiezen voor het framework dat het beste past bij de taak. Dit maakt je project flexibel en toekomstbestendig.

Waarom is dit nuttig? Sommige frameworks zijn beter geschikt voor specifieke componenten. Bijvoorbeeld, React heeft een grote hoeveelheid volwassen libraries die nuttig kunnen zijn bij het maken van filter- of zoekfunctionaliteiten. Dankzij de compatibiliteit van Astro kun je deze voordelen benutten zonder de hele applicatie in React te bouwen.

Astro optimaliseert ook automatisch je JavaScript door alleen noodzakelijke code te laden. Dit vermindert onnodige belasting en verhoogt de performance. Je kunt zelfs prioriteit geven aan componenten, zodat ze later laden als dat nodig is, bijvoorbeeld alleen als ze in beeld komen (Progressive Enhancement).

## Key Features 🗝️

- Static Site Generation: Astro genereert statische sites die extreem snel laden, zelfs met veel content zoals vacatures. Dit is essentieel voor een goede gebruikerservaring en SEO.
- Partial Hydration: Alleen de JavaScript die nodig is voor interactieve elementen wordt geladen. Dit betekent snellere laadtijden voor pagina's zonder veel interactie.
- Dynamic and Static Content: Het biedt een goede balans tussen statische pagina's en dynamische secties die via server-side APIs worden geladen.

## Nadelen ❌
Hoewel Astro veel voordelen biedt, is het nog relatief nieuw en minder volwassen dan bijvoorbeeld React of Next.js. Dit betekent dat er minder kant-en-klare oplossingen, libraries, en tutorials beschikbaar zijn.

Het gebruik van meerdere frameworks kan voordelig zijn voor performance, maar kan ook complexiteit toevoegen aan je project. Verkeerde combinaties kunnen leiden tot inconsistentie en onderhoudsproblemen. Het is belangrijk om een duidelijke strategie en consistentie te waarborgen bij het mixen van frameworks. Met voldoende aandacht en planning kan dit echter een krachtig voordeel bieden.

Voor grote, interactieve applicaties (zoals chat-apps of real-time samenwerkingsplatforms) kan Astro meer planning vereisen. In sommige gevallen presteren frameworks zoals Next.js of SvelteKit beter door hun uitgebreide ondersteuning voor state-management en real-time functionaliteiten.

## Directus 🐇
Directus is een Open Source Headless CMS dat helpt om data toegankelijk en beheersbaar te maken. Een groot voordeel is dat het Open Source is, waardoor je volledige controle hebt over de broncode. Dit biedt flexibiliteit en aanpasbaarheid, wat vooral belangrijk is bij projecten met specifieke datamodellen.
Een ander voordeel is dat Directus uitgebreide documentatie biedt, wat de leercurve verlaagt voor developers. Het nadeel van een kleinere community betekent echter dat er minder kant-en-klare integraties beschikbaar zijn vergeleken met grotere platforms zoals Contentful.

## Vercel 🚀
Vercel is een populaire hosting- en deploymentoplossing die geoptimaliseerd is voor frameworks zoals Astro. Het biedt naadloze integratie met Git en eenvoudige automatische deployments, waardoor het een uitstekende keuze is voor moderne webprojecten die snelle iteratie en schaalbaarheid vereisen.

## Research eXperience 🔍

### UX 

Astro focust zich erg op de performance en SEO bij het genereren van content-rijke websites denk aan blogs, portfolio's en dus niet complex interactieve websites zoals chat applicaties enzovoorts hiervoor zou je beter een ander framework voor kunnen kiezen maar het is niet onmogelijk met Astro, wel complexer. 

De snelle performance die Astro biedt komt mede door het principe Astro Islands, dit principe zorgt ervoor dat standaard eerst alleen HTML & CSS word geladen en client side javascript niet, alleen pas als je aangeeft dat het client-side is word het gezien als JS en de rest van de website blijft dan volledig statisch HTML. 

Dus samengevat, Astro probeert onnodige javascript te vermijden door onder andere SSG en dit is natuurlijk direct altijd goed voor de performance want JS is meestal het sloomst ladende deel van een website. 

### DX 

Voor developers kan Astro een super fijn framework zijn omdat het veel flexibiliteit biedt, zoals ik voorheen heb besproken maak je met Astro altijd gebruik van Astro Islands en kun je daarbij ook components bouwen in verschillende frameworks zoals : Svelte.kit, React, Vue of Next en nog meer. Waarom dit handig is ? Voor het maken van bepaalde delen / components zijn andere frameworks nou eenmaal iets beter bijvoorbeeld kwa performance of documentatie. Neem als voorbeeld een zoekbar of filterfunctie deze zou je misschien beter kunnen bouwen in React omdat dit ecosysteem veel volwassener is en beter omgaat met interactieve elementen. 

Astro heeft een vrij hoge learning curve vindt ik, ten eerste is het nog vrij nieuw, de documentatie is erg goed maar de community nog groeiende dit betekent dat er veel minder te vinden over is op het internet als volwassenere frameworks zoals : React of Next. Daarnaast brengt het wel de flexibiliteit om delen te maken in andere frameworks wat weer automatisch leidt tot complexiteit want dit moet je maar eenmaal begrijpen. Daarnaast is het nadenken over bepaalde combinaties van frameworks ook erg belangrijk voor de toekomstbestendigheid van je project dus dit maak het nog iets complexer. 

Al met al denk ik dat Astro een super krachtig framework kan zijn en zeker als je snel andere frameworks begrijpt of al kent zodat je ze kan combineren tijdens een project. 

### CMX 

Ik heb gekozen voor Directus omdat dit de afgelopen projecten fijn mee was om te werken in vergelijking tot Contentful vindt ik het eenvoudig te gebruiken en heeft het duidelijke documentatie, daarnaast is de interface simpel en zelfs voor non technische personen eenvoudig te gebruiken. 

Omdat het open-source is zijn er regelmatig updates en mede door de actieve community die Directus heeft opgebouwd in de afgelopen jaren. 

### DDA

Voor de DDA vacaturesite is astro denk ik de juiste keuze omdat het geen zeer interactief complexe website is, de meeste pagina's bevatten gewoon dynamische content en geen complexe interacties waardoor je dus goed kunt focussen op de performance en SEO. Er zijn wel bepaalde filters waarbij state management evt nodig is maar hiervoor zou je bijvoorbeeld het component kunnen bouwen in svelte.kit of een ander framework die hier beter mee om gaat als Astro.

***

# [Figma slides 👨‍🏫](https://www.figma.com/slides/yPNh1kXq43iytQIbeiU9VW/TechStack?node-id=1-165&t=7nBdQMOGKqodmbxF-1)

***

# Definition of Done ✅ 

- [x] Je hebt een tech-stack onderzocht op basis van User experience, Developer experience en Content management experience.
- [ ] Je onderbouwt in welke omgeving deze tech-stack het beste tot haar recht komt. IOW, welke voorwaarden stelt deze tech-stack aan gebruikers, developers en content managers.
- [ ] Je presenteert jouw bevindingen aan een specialistisch publiek. Je gebruikt daarbij gepaste presentatiemiddelen.


  
