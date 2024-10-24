# SSG 🤖 
Bij Static Site Generation worden de pagina's van een website van tevoren klaargemaakt en opgeslagen. Dit maakt de website sneller, stabieler, en vaak goedkoper, maar het is vooral geschikt voor websites die niet voortdurend veranderen.

### Voordelen ✅ 
- Supersnel, mdat de pagina's al kant-en-klaar zijn, kan de server ze meteen tonen aan bezoekers zonder iets opnieuw te hoeven genereren. Dit zorgt ervoor dat de website heel snel laadt.
- Betrouwbaar, er is minder kans dat er iets fout gaat, omdat er geen ingewikkelde processen op de server draaien wanneer iemand de website bezoekt.
- Goedkoper, het hosten van een statische website is vaak goedkoper, omdat je geen krachtige server nodig hebt om de website te genereren voor elke gebruiker.

### Nadeel ❌ 
Als je een website hebt die vaak verandert of veel afhankelijk is van real-time gegevens, zoals een sociale media-site of een webshop waar prijzen en voorraden constant wisselen, dan kan SSG minder handig zijn. In zulke gevallen zijn dynamische websites geschikter omdat ze direct kunnen reageren op veranderende gegevens.

Astro ondersteunt ook SSR, wat betekent dat dynamische inhoud (zoals de vacaturedata die uit je Directus API komt) op de server wordt verwerkt en als statische HTML naar de client wordt gestuurd. Hierdoor hoeft er geen JavaScript in de browser te draaien om de pagina-inhoud te genereren. Dit betekent dat zelfs dynamische inhoud statisch wordt weergegeven zonder de overhead van extra JavaScript.

***

# Partial hydration 💧 

Partial hydration is een efficiëntere versie van hydratie, waarbij alleen bepaalde delen van de pagina (de "eilanden" of "islands") interactief worden gemaakt met JavaScript, terwijl de rest van de pagina statisch blijft.

### Voordelen ✅ 

- Snellere laadtijden, omdat niet de hele pagina hoeft te worden gehydrateerd, wordt minder JavaScript geladen.
- Beter voor prestaties, minder JavaScript betekent dat de website soepeler loopt, vooral op apparaten met minder rekenkracht.
- Controle, ontwikkelaars kunnen precies bepalen welke onderdelen interactief moeten zijn, waardoor de website efficiënter wordt.
