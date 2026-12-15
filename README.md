# Teknisk dokumentation – [Sonny]

## Om projektet

Dette eksamensprojekt har vi til formål, at udvikle et redesign af Sonnys eksisterende hjemmeside med fokus på at forbedre den digitale brugeroplevelse. Projektet er foretaget i Astro, hvor vi har arbejdet med Supabase som datakilde, hvor vi har hentet og håndteret dynamisk indhold via et API.

## Teknologi:

- Astro
- CSS (global.css og index.css)
- Supabase (REST API til data af menu)
- Git og GitHub

## Hjemmesidens opbygning

Hjemmesiden er opbygget af seks primære sider, som tilsammen har formål at præsentere Sonnys brand hvor brugeren kan nemt kan navigere rundt mellem de forskellige sider og funktioner.

## Index:

Præsenterer Sonny gennem visuelt indhold. Indeholder en bookingknap, som leder brugeren videre til booking. Fungerer som hjemmesidens primære navigationspunkt via links til de øvrige sider.

## Locations:

Præsenterer Sonnys 3 forskellige lokationer med praktiske oplysninger.
Indeholder bookingmulighed for hver af de 3 lokationer. Giver dermed adgang til de respektive menukort via hver deres links.

## Menu:

Brugeren kan udforske de forskellige menukort. Indeholder en filtereringsfunktion, hvor brugeren kan sortere menukortene efter deres ønskede lokation. Vores menuindhold hentes dynamisk ned fra Supabase via et API.

## Sonny Merch:

Præsenterer udvalget af produkter, som kan købes på Sonnys 3 lokationer. Der ses produkttbilleder og tilhørende priser. Er med til at give brugeren et samlet overblik hvilket udvalg der er mulighed for at købe.

## Meet Sonny:

Præsenterer Sonnys brand af en kombination af tekst og billeder. Det er med til at give brugeren et indblik i Sonnys værdier og deres visuelle identitet.

# Booking:

Den direkte adgang til Sonnys bookingsystem af deres 3 lokationer.

## Links /** LINKS MANGLER !!! **/

- GitHub repository: [indsæt link]
- GitHub Pages: [indsæt link]
- Figma: [indsæt link]
- Trello: [indsæt link]

---

## Projektstruktur

Vores projekt er udviklet i Astro, hvor vores hjemmeside er struktur er inddelt i forskellige mapper og komponenter. Det gøres for at skabe en overskuelig og vedligeholdelsesvenlig kodebase.

## Pages:

Indeholder de individuelle sider, samtidig med den håndterer navigationen mellem dem.

## Components:

Indeholder vores genanvendelige komponenter, som vi bruger i for eksempel footer, header, knapper osv.

## Layouts:

Indeholder den overordnede sidestruktur, som genbruges på tværs af vores sider.

## Styles:

Indeholder vores CSS-filer, som håndterer det visuelle udtryk på hjemmeside, samt det responsive design.

### Filbeskrivelser

Vores projekt er struktueret i forskellige mapper og filer gennem Astro, for at skabe organisering af indhold og funktionalitet.

- src/pages/: Indeholder de forskellige sider, herunder vores forside, lokationer, menu, merch, meet og booking.

- src/components/: Indeholder de genanvendelige komponenter, som bruges på tværs af siderne

- src/layout/: Indeholder vores overordnede layout, som definerer den fælles struktur.

- src/styles/: Indeholder vores CSS-filer, der styrer hjemmesidens styling

- public/: Indeholder de statiske filer som vores billeder og ikoner

- astro.config.mjs: Indeholder konfigurationen af vores Astro-projekt.

- package.json: Indeholder projektets dependencies og scripts til blandt andet opstarten af udviklingsserveren.

---

## Hvordan koden fungerer

Projektet er bygget i Astro, hvor hver side og hvert komponent er en astro-fil. Øverst i vores fil står JavaScript, som kører når siden bliver vist. Dernæst står hvor HTML. De fælles dele som header og footer ligger i komponenter, som bliver genbrugt på tværs af siderne.

## Pages

Filerne i src/pages bliver hver til en side.

- index.astro: Forsiden
- locations.astro: Viser de tre lokationer
- menu.astro: Viser menukort for hver lokation. Data hentes fra en database i Supabase
- merch.astro: Viser Sonny merch
- about.astro: Viser information om Sonny
- booking.astro: Viser booking af borde

### Layout

Layout.astro inderholder vores fælles opbygning, som alle vores sider bruger. `<head>`, fonte, header, footer og den angivende margin.
`<Layout>...</Layout>`bliver lagt ind på siderne, så vi ikke gentager den samme kode

## Components

- Header.astro / Footer.astro: Vores header og footer navigation, vises på alle sider.

- Location.astro / Cardside.astro: Et card med lokationerns billede, navn og adresse. Benyttes på forsiden, lokationsiden og bookingsiden. Props bestemmer billede og tekst.

- Menu.astro: Komponent til de forskellige menukort

- About_card.astro: Card opstilling af tekst og billeder

- Merch.astro: Card over vores opstillede merch produkter

- Giftcard.astro: Den stylede knap til gavekort, som er lagt som sticky på siden. Ikonet sendes ind via en prop.

Vores komponenter får deres indhold sendt gennem props:

```astro
---
const {image, title, text, address} = Astro.props;
---

```

## menu.astro

Siden henter menudata fra Supabase, og viser det rigtige menukort som hører til hver af de tre lokationer.

**Flowet:**

1. Siden bliver bygget af Astro
2. Koden øverst i filen bliver kørt
3. Dataen hentes fra Supabase REST API (`fetch`)
4. Dataen bliver gennemgået med `.map()``
5. En HTML bliver oprettet for lokationerne
6. Brugeren kan se menukortene og filtrer mellem dem

```astro
---
const response = await fetch(
  apiurl + menustableName + "?select=*&order=id",
  options
);
---
```

## Data fra Supabase /** SKAL MÅSKE RETTES? **/

Menuerne ligger i tabellen _Locationmenus_. Hver række er én lokation med hver deres information.

Et eksempel på vores API objekt:

"id": nummer

"location": Frederiksberg C

"menulocation": Menu at Frederiksberg C

"opening": Åbningstider

"allergies": Tekst om allergier

"image_breakfast": Billede af morgenmenu

"image_breakfast": Billede af frokostmenu

"image_drinks": Billede af drikkemenu

API'et bliver kaldt gennem en _publishable key_.

---

## Navngivning

Vi har lagt vægt på en struktureret navngivning af projektets filer og mapper for overskueligheden. Det har gjort det lettere at identificere filernes funktioner og navigere mellem projektets dele.

### Eksempler på variabler

Variablerne er med til at gennem oplysningerne, der skal bruges når data hentes fra Supabase og vises på siderne.

```javascript
- const apiurl: "https://zcxgtpjqvlckbgfjvzri.supabase.co/rest/v1/";
- const menustableName: "Locationmenus";
- const data: = await response.json();
```

Vores komponenter får deres variabler gennem props.

```astro
const { image, title, address } = Astro.props;
```

I CSS bruges variabler til farver.

```css
/*farver*/
:root {
  --primary: #f6f5df;
  --blue: #b8cdd1;
  --darknavy: #010241;
  --white: #fafaf9;
  --beige: #d4ccbf;
}
```

### Eksempler på funktioner

Funktionerne hentes og kontrollerer samt viser dataen.

```javascript
const data = await response.json();
```

`response.json()` omdanner svaret for vores API til JavaScript data

```javascript
const response = await fetch(apiurl + menustableName + "?select=*&order=id", options);
```

`fetch` sender en forespørgsel til Supabase og henter vores data

```javascript
const menuData = Array.isArray(data) ? data : [];
```

`Array.isArray` kontrollerer at vores svar er en liste. Hvis ikke, kommer der fejkbesked, som fortæller hvad Supabase har returneret.

```astro
        {menuData.map((menu: any) => (

        <button
            class="location-button"
            data-location-id={menu.id}>
            {menu.location}
        </button>
      ))}
```

`.map` går vores data igennem og danner et afsnit for hver vores 3 lokationer, så menukortene bliver vist.

---

## Kommentarer i koden

Vi har gjort brug af kommentarar i koden, som en form for vejledning og hjælp til hinanden.

**Eksempel:**

```javascript
// Gemmer vores Supabase publishable key, som bruges til at få adgang til API'et.
const key = "sb_publishable_ApErz6KNV2fnAn_umgxm4g_eFfiVuf4";

// Opretter options til vores fetch-request.
const options = {
  headers: {
    // Sender vores API-nøgle med, så Supabase kan identificere projektet.
    apikey: key,
  },
};
```

---

## Data og JSON-struktur + felter

Vi henter data fra et API i JSON-format gennem Supabase. Menuerne ligger i tabellen _Locationmenus_. Hver række er én lokation med hver deres information.

Her har vi et eksempel på vores objekt:

```json
{

"id": nummer

"location": frederiksberg C

"menulocation": menu at Frederiksberg C

"opening": åbningstider

"allergies": tekst om allergier

"image_breakfast": billede af morgenmenu

"image_breakfast": billede af frokostmenu

"image_drinks": billede af drikkemenu
}

```

API'et bliver kaldt gennem en _publishable key_.

---

## Git og branches

Vi arbejder i forskellige branches og ikke direkte i main.

### Eksempler på branches

1. Opret:

- git pull
- git gå til main
- git create new branch
- git navn på branch

### Workflow

1. _Oprettelse af branch_: Der oprettes en ny branch for hver feature.

2. _Udviklingen_; Featuren udvikles i den enkelte branch.

3. _Commit_: Ændringerne gennems løbende via beskrivende commit-beskeder.

4. _Push_: Branch oploades til GitHub, så arbejdet er tilgængeligt for hele gruppen.

5. _Merge_: Når feature fungerer, merches den ind i `main`.

Workflowet gjorde det muligt at arbejde på tværs af de forskellige dele af projektet, uden at overskrive hinandens kode. Branchnavnene gjorde det nemmere at se hvem der udviklede hvad i projektet.

---

## Bæredygtighed

I udviklingen af vores hjemmeside har vi haft fokus på digital bæredygtighed gennem en struktureret kodeopbygning.

- Genbrug af komponenter i Astro
- Optimering af billeder
- En overskuelig kodebase

---

## Udfordringer undervejs

En af vores største udfordringer var at hente vores data fra Supabase REST API, og få den vist korrekt på menusiden. Fejlene var ofte svære at spore, da fejlen først blev vist, da koden forsøgte at gennemgå vores API med `.map()`.

**Problemerne og løsningen**;

- Tabel og kolonner: Tabelnavnet (`Locationmenus`) skal skrives præcist i vores database

- Adgang til data: Tabellen skulle være tilgængelig for læsning via vores API, før dataen kunne vises.

Vores fejl blev løst, gennem console.log, samt da vi undersøgte API'ets svar direkte i konsolen, som viser hvad Supabase returnerer

---

## Mulige forbedringer ???

---

## Gruppemedlemmer

- Vilma Baltzer Danielsen
- Emma Lejel
- Karla Nodin Friis Jensen
