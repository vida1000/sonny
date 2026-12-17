# Teknisk dokumentation – [Sonny]

## Om projektet

Formålet med dette eksamensprojekt var at udvikle et redesign af Sonnys eksisterende hjemmeside med fokus på at forbedre den digitale brugeroplevelse. Projektet blev udviklet i Astro, som vi valgte som framework til opbygningen af vores løsning.

Vi anvendte Supabase som backend til at opbevare og håndtere dynamisk indhold. Her oprettede vi en database med en tabel, der indeholder informationer om Sonnys tre lokationer: København K, Frederiksberg C og Østerbro. Tabellen indeholder blandt andet oplysninger om åbningstider, allergener og menukort.

Derudover oprettede vi en storage-bucket til opbevaring af billeder til lokationernes individudelle menukort.

Gennem Supabase REST API henter vi data fra databasen og anvender dem på hjemmesiden. På menusiden kan brugeren vælge mellem de tre lokationer, hvorefter det tilhørende menukort vises. Dermed bliver indholdet hentet dynamisk frem for at være skrevet direkte ind i sidens HTML.

Vi udviklede projektet i Visual Studio Code og anvendte Git og Github til versionsstyring, deling af projektets kode og samarbejde om udviklingsprocessen.

## Teknologier:

I udviklingen af hjemmesiden har vi anvendt følgende teknologier:

- Astro
- HTML
- CSS
- JavaScript
- Supabase
- Git og Github
- VS Code

## Hjemmesidens opbygning

Hjemmesiden består af seks primære sider, som tilsammen har til formål at præsentere Sonnys brand, lokationer og produkter.
Opbygget med fokus på at skabe en sammenhængende brugeroplevelse og navigation mellem hjemmesidens funktioner.

### Index:

Forsiden præsenterer Sonny gennem visuelt indhold, og fungerer som hjemmesidens primære indgang.
Indeholder blandet andet en bookingknap og navigation der fører brugere videre til de øvrige sider.

### Locations:

Siden præsenterer Sonnys tre forskellige lokationer med praktiske oplysninger.
Man kan finde information om de enkelte lokationer, samt navigere videre til booking og de respektive menukort.

### Menu:

Brugeren kan udforske Sonnys forskellige menukort.
Indeholder en filtereringsfunktion, hvor brugeren kan sortere menukortene efter ønskede lokation.

### Sonny Merch:

Siden præsenterer udvalget af produkter, som kan købes på Sonnys tre lokationer. Produkterne vises med tilhørende billeder og priser, så brugeren får et samlet overblik over udvalget.

### Meet Sonny:

Siden præsenterer Sonnys brand gennem en kombination af tekst og billeder. Formålet er at give brugeren et indblik i Sonnys værdier og visuelle identitet.

### Booking:

Bookingsiden er designet til at give brugeren adgang til bordbooking på Sonnys tre lokationer. Selve bookingfunktionen er dog ikke implementeret i projektet.

## Links /** LINKS MANGLER !!! **/

- GitHub repository: [https://github.com/vida1000/sonny.git]
- GitHub Pages: [indsæt link]
- Figma: [https://www.figma.com/design/QCre0X4rhtEs6cVUiGvcQn/2.sem-eksamen?node-id=66-272&t=VeF2zzPbsAnBGgdn-1]
- Trello: [https://www.figma.com/design/QCre0X4rhtEs6cVUiGvcQn/2.sem-eksamen?node-id=19-5&t=VeF2zzPbsAnBGgdn-1]

---

## Projektstruktur

Projektets filer er organiseret i forskellige mapper efter deres funktion. Nedenfor beskrives de vigtigste mapper og konfigurationsfiler i projektet.

```
SONNY/
├── public/
│   ├── favicon.ico
│   ├── favicon.svg
│   └── faviconsonny.webp
├── src/
│   ├── assets/
│   │   └── sonny_img/
│   ├── components/
│   │   ├── Footer.astro
│   │   ├── Giftcard.astro
│   │   ├── Header.astro
│   │   ├── Location_card.astro
│   │   ├── Location_site.astro
│   │   ├── Meet_sonny.astro
│   │   ├── Menu.astro
│   │   └── Merchcard.astro
│   ├── layout/
│   │   └── Layout.astro
│   ├── pages/
│   │   ├── booking.astro
│   │   ├── index.astro
│   │   ├── locations.astro
│   │   ├── meet_sonny.astro
│   │   ├── menu.astro
│   │   └── sonny_merch.astro
│   └── styles/
│       ├── global.css
│       └── index.css
├── .gitignore
├── AGENTS.md
├── astro.config.mjs
├── package-lock.json
├── package.json
├── README.md
└── tsconfig.json
```

### Filbeskrivelser

-**public/** – Indeholder hjemmesidens favicon-filer.

-**src/assets/sonny_img/** – Indeholder projektets billeder.

-**src/components/** – Indeholder projektets genanvendelige Astro-komponenter.

-**src/layout/Layout.astro** – Definerer hjemmesidens overordnede layout.

-**src/pages/** – Indeholder Astro-filerne for hjemmesidens forskellige sider.

-**src/styles/global.css** – Indeholder hjemmesidens generelle styling.

-**astro.config.mjs** – Indeholder konfigurationen af Astro-projektet.

-**package.json** – Indeholder projektets scripts og afhængigheder.

-**README.md** – Indeholder projektets dokumentation.

---

## Hvordan koden fungerer

Vi har opdelt vores kode i sider, layouts og komponenter ved hjælp af Astro. Det gør det muligt at genbruge kode og holde hjemmesidens opbygning overskuelig.

### Pages og Layout

Filerne i src/pages bliver automatisk til hjemmesidens individuelle sider.

- index.astro: Forsiden.
- locations.astro: Viser de tre lokationer.
- menu.astro: Viser menukort for hver lokation. Data hentes fra Supabase.
- merch.astro: Viser Sonnys udvalg af merch.
- about.astro: Præsenterer Sonny og brandets værdier.
- booking.astro: Viser bookingsiden.

Layout.astro inderholder hjemmesidens fælles HTML-struktur og bruges på alle sider.
Her importeres blandt andet global.css, Header.astro og Footer.astro.
Det omfatter blandt andet <head>, fonte, header og footer.Header og footer placeres omkring sidens indhold, mens <slot /> gør det muligt at indsætte den enkelte sides indhold. Layoutet sikrer dermed, at hjemmesidens fælles opbygning genbruges, så vi undgår at gentage den samme kode.

### Components

Vi har opdelt flere af hjemmesidens elementer i genanvendelige Astro-komponenter. Det gør det muligt at bruge samme komponent flere steder med forskelligt indhold.

Vores komponenter får deres indhold sendt gennem props. Eksempel:

```astro
---
const {image, title, text, address} = Astro.props;
---

```

### Supabase og datahentning

På menusiden bruger vi fetch() til at hente menudata fra Supabase REST API. Dataene hentes fra tabellen Locationmenus og bruges til at oprette menukort for de tre lokationer.

Alle tre lokationers data hentes på én gang. Når brugeren skifter lokation, hentes der derfor ikke nye data fra databasen. I stedet bruger JavaScript lokationens ID til at vise det tilhørende menukort og skjule de øvrige.

**Flow:**

1. Astro indlæser menu.astro
2. Koden øverst i filen bliver kørt
3. fetch() sender en forespørgsel til Supabase REST API for at hente menudata.
4. Array.isArray() kontrollerer, at dataene er en liste. Hvis ikke, bruges en tom liste.
5. .map() gennemgår dataene og opretter en knap for hver lokation samt det tilhørende menukort.
6. Det første menukort vises som standard, mens de øvrige er skjult.
7. Når brugeren klikker på en lokationsknap, bruger JavaScript lokationens ID til at finde og vise det tilhørende menukort. De andre menukort skjules.
8. Den valgte knap får en aktiv markering, så brugeren kan se, hvilken lokation der er valgt.

```astro
---
const response = await fetch(
  apiurl + menustableName + "?select=*&order=id",
  options
);
---
```

### Data fra Supabase

Menu-info er gemt i tabellen _Locationmenus_ i Supabase. Tabellen indeholder en række for hver lokation med tilhørende informationer, som bruges til at vise de rigtige menukort på hjemmesiden.

Tabellen indeholder følgende:

"id": nummer
"location": Frederiksberg C
"menulocation": Menu at Frederiksberg C
"opening": Åbningstider
"allergies": Tekst om allergier
"image_breakfast": Billede af morgenmenu
"image_breakfast": Billede af frokostmenu
"image_drinks": Billede af drikkemenu

---

## Navngivning

Vi har lagt vægt på en struktureret navngivning af projektets filer og mapper for overskueligheden. Det har gjort det lettere at identificere filernes funktioner og navigere mellem projektets dele.

### Eksempler på variabler

Vi bruger beskrivende navne til variabler, så deres funktion er tydelig.

```javascript
const menustableName = "Locationmenus";
```

Komponenter modtager data gennem props:

```astro
const { image, title, address } = Astro.props;
```

I CSS bruges variabler til farver.

```css
:root {
  --primary: #f6f5df;
  --blue: #b8cdd1;
}
```

### Eksempler på funktioner

Vi bruger forskellige JavaScript-funktioner til at hente, kontrollere og behandle data fra Supabase.

```javascript
fetch();
response.json();
Array.isArray();
menuData.map();
```

---

## Kommentarer i koden

Da vi er tre, der arbejder på projektet, bruger vi kommentarer i koden som vejledning, så vi lettere kan forstå hinandens kode og se, hvad de forskellige dele bruges til.

**Eksempler:**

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

## Data og JSON-struktur

Vi henter data fra Supabase REST API i JSON-format.

**Et objekt kan fx se sådan ud:**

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

---

## Git og branches

Vi har brugt GitHub til at arbejde sammen om projektet.

Vi arbejder i separate branches, ALDRIG direkte i main. Det gør det muligt for os at udvikle forskellige funktioner uden der opstår konflikter.

### Eksempler på branches

- `bookingsite`
- `favicon`
- `changing-images`
- `menulocationbuttons`

### Workflow

1. _Oprettelse af branch_: Der oprettes en ny branch for hver feature.

2. _Udviklingen_; Featuren udvikles i den enkelte branch.

3. _Commit_: Ændringerne gennems løbende via beskrivende commit-beskeder.

4. _Push_: Branch oploades til GitHub, så arbejdet er tilgængeligt for hele gruppen.

5. _Merge_: Når feature fungerer, merches den ind i `main`.

---

## Bæredygtighed

I udviklingen af vores hjemmeside har vi haft fokus på digital bæredygtighed gennem en struktureret kodeopbygning.

- Genbrug af komponenter i Astro
- Optimering af billeder
- dynamisk data fra Supabase
- Struktureret filopbygning:
- Astro Image

---

## Udfordringer undervejs

En af vores største udfordringer var at hente vores data fra Supabase REST API, og få den vist korrekt på menusiden. Fejlene var ofte svære at spore, da fejlen først blev vist, da koden forsøgte at gennemgå vores API med `.map()`.

Vi oplevede også udfordringer med billederne. Flere billeder havde for store filstørrelser, hvilket påvirkede hjemmesidens indlæsningstid. Samtidig oplevede vi, at billedkvaliteten blev forringet, når billederne blev tilpasset.

**Problemerne og løsningen**;

- Tabel og kolonner: Tabelnavnet (`Locationmenus`) skal skrives præcist i vores database

- Adgang til data: Tabellen skulle være tilgængelig for læsning via vores API, før dataen kunne vises.

- Vi brugte console.log() til at undersøge API'ets svar direkte i konsollen. Det gjorde det lettere at finde fejl og se, hvilke data Supabase returnerede.

- Billeder: Vi brugte VS Codes Timeline til at finde de oprindelige billedversioner fra tidligere iterationer. Dem samlede vi i en ny mappe og brugte til at udskifte billederne på hjemmesiden.

---

## Mulige forbedringer

Hvis vi skulle videreudvikle hjemmesiden, ville vi blandt andet fokusere på:

- gavekortfunktion: Implementere en pop-over til gavekort funktionen.

- Billedoptimering: Arbejde mere med billedstørrelser og komprimering for at forbedre indlæsningstiden.

- Bookingfunktion: Implementere en fungerende bordbooking, så brugerne kan reservere direkte på hjemmesiden.

- Menukort cta knap: Gøre så menuknapperne på locationsiden fører til meukortet der hører til lokationen.

- linke billeder til insta: billederne i galleriet kunne være billeder fra deres instagram. Hvis man trykker på dem kunne de føre til instaens opslag.

---

## Gruppemedlemmer

- Vilma Baltzer Danielsen
- Emma Lejel
- Karla Nodin Friis Jensen
