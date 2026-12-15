# Teknisk dokumentation – [Sonny]

## Om projektet

Dette eksamensprojekt har vi til formål, at udvikle et redesign af Sonnys eksisterende hjemmeside med fokus på at forbedre den digitale brugeroplevelse. Projektet er foretaget i Astro, hvor vi har arbejdet med Supabase som datakilde, hvor vi har hentet og håndteret dynamisk indhold via et API.

## Hjemmesidens opbygning

Hjemmesiden er opbygget af seks primære sider, som tilsammen har formål at præsentere Sonnys brand hvor brugeren kan nemt kan navigere rundt mellem de forskellige sider og funktioner.

## Forside:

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

## Links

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

Vi har opdelt JavaScript, så hver side har sin egen fil.

### index.js

Bruges på forsiden.
Her bliver indhold vist dynamisk, fx links eller kategorier.

### recipelist.js

Henter data fra Rest API'et og viser en liste med opskrifter på siden.

**Flow:**

1. Siden loader
2. JavaScript kører
3. Data hentes fra Rest API
4. Data bliver gennemgået med loop
5. HTML bliver indsat i DOM'en
6. Brugeren kan klikke på en opskrift

### recipedetails.js

Bruges til detaljesiden. Den læser et id fra URL'en og henter derefter den rigtige opskrift fra Rest API'et.

Det gør det muligt at genbruge den samme HTML-side til mange opskrifter. I stedet for at lave én side per opskrift, bruger vi ét id i URL'en til at vise det rigtige indhold.

### form.js

Styrer formularen og validering af inputfelter.

Denne fil bruges til at sikre, at brugeren udfylder formularen korrekt. Det gør formularen mere brugervenlig og mindsker fejl.

---

## Navngivning

Vi har lagt vægt på en struktureret navngivning af projektets filer og mapper for overskueligheden. Det har gjort det lettere at identificere filernes funktioner og navigere mellem projektets dele.

### Eksempler på variabler

```javascript
const recipeContainer;
const recipeId;
const selectedCategory;
```

### Eksempler på funktioner

```javascript
fetchRecipes();
showRecipes();
showRecipeDetails();
validateForm();
```

Vi har brugt camelCase i JavaScript, fordi det gør koden mere ensartet og lettere at læse.

---

## Kommentarer i koden

Vi har anvendt kommentarer i koden som en form for vejledning, der gør det lettere at forstå kodens opbygning.

**Eksempel:**

```javascript
// Henter opskrifter fra Rest API'et
async function fetchRecipes() {
  const res = await fetch(apiURL);
  const data = await res.json();
  return data.recipes;
}
```

Vi har prøvet ikke at skrive kommentarer til helt åbenlyse ting, men kun dér hvor det hjælper forståelsen.

---

## Data og JSON-struktur

Vi henter data fra et API i JSON-format gennem Supabase.

Her har vi et eksempel på vores objekt:

```json
{}
```

### Felter vi bruger

- **id** – bruges til at sende brugeren videre til detaljesiden
- **title** – opskriftsnavn
- **description** – beskrivelse af opskriften
- **category** – opskriftkategori (fx dessert, hovedret, forret)
- **cookTime** – tilberedningstid i minutter
- **servings** – antal portioner
- **thumbnail** – opskriftsbillede

---

## Formular og validering

Vi har lavet en formular, hvor brugeren kan indtaste oplysninger.

**HTML-validering:**

- `required` – feltet skal udfyldes
- `type="email"` – validerer email-format
- `type="number"` – accepterer kun tal

Det sikrer, at brugeren ikke kan sende formularen, hvis felterne ikke er udfyldt korrekt.

---

## Git og branches

Vi har brugt GitHub til at samarbejde om projektet.

Vi har arbejdet med branches, så vi ikke sad og ændrede i det samme på samme tid.

Vi navngav branchene med feature først og navnet på den, der lavede branchen til sidst.

### Eksempler på branches

- `feature-forside-steen`
- `feature-opskriftsliste-peter`
- `feature-detaljeside-karsten`
- `feature-formular-pia`

### Workflow

1. Lave en branch med feature-navn og eget navn til sidst
2. Kode en feature
3. Committe ændringer
4. Pushe til GitHub
5. Merge til main når det virkede

Det gjorde det nemmere at holde styr på, hvem der lavede hvad.

---

## Bæredygtighed

Vi har tænkt bæredygtighed ind i projektet ved at holde page weight under 250 kb samt en enkel informationasarkitektur.

**Tiltag:**

- Ingen videoer
- Ingen tunge frameworks
- Genbruge af kode
- Optimerede billeder

---

## Udfordringer undervejs

En af vores udfordringer var at få data fra Rest API’et vist korrekt på siderne.
Det var også lidt svært at få id med videre i URL’en til detaljesiden.

**Løsninger:**

- Console.logge data undervejs
- Teste fetch-kald separat
- Bruge URLSearchParams
- Dele opgaverne mere tydeligt i gruppen

---

## Mulige forbedringer

Hvis vi skulle arbejde videre med projektet, kunne vi forbedre det ved at tilføje:

- Søgefunktion
- Error handling
- Loading state

---

## Gruppemedlemmer

- Steen I. Sko
- Peter Pedal
- Karsten Lange Løgstrup
- Pia Planlægger
