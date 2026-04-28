# Zadání pro GitHub Copilot: Tailwind CSS – 4 vzorové stránky podle grafických předloh

## Kontext projektu

Vytvoř výukový projekt pro studenty, kteří už znají základy HTML a CSS a mají se naučit prakticky používat Tailwind CSS. Projekt bude obsahovat čtyři samostatné vzorové HTML stránky, každá ve vlastní složce.

Každá stránka má vycházet z grafické předlohy uložené jako obrázek:

- `lekce1.png` – responzivní IT magazín
- `lekce2.png` – responzivní školní fotogalerie
- `lekce3.png` – registrační formulář studenta
- `lekce4.png` – pokročilá landing page

Cílem není vytvořit pixel-perfect kopii, ale co nejvěrnější výukovou HTML implementaci: podobná kompozice, barevnost, layout, komponenty, responzivní chování a komentáře vysvětlující použité Tailwind utility.

Projekt vytvoř jako statické stránky pomocí HTML a Tailwind CSS. Nepoužívej žádný frontendový framework typu React, Vue ani Angular.

---

## Požadovaná struktura projektu

Vytvoř tuto strukturu:

```text
tailwind-4-lekce/
├── README.md
├── package.json
├── input.css
├── tailwind.config.js
├── assets/
│   ├── images/
│   │   ├── skola-small01.jpg
│   │   ├── skola-small02.jpg
│   │   ├── skola-small03.jpg
│   │   ├── skola-small04.jpg
│   │   ├── skola-small05.jpg
│   │   ├── skola-small06.jpg
│   │   ├── skola-small07.jpg
│   │   └── skola-small08.jpg
│   └── icons/
├── dist/
│   └── output.css
├── lekce-1-it-magazin/
│   └── index.html
├── lekce-2-fotogalerie/
│   └── index.html
├── lekce-3-formular/
│   └── index.html
└── lekce-4-pokrocile/
    └── index.html
```

Pokud obrázky nejsou fyzicky dostupné, ponech v HTML odkazy na uvedené cesty v `assets/images/` a použij vhodné `alt` texty.

---

## Technické požadavky

Použij Tailwind CSS přes lokální build, ne pouze přes CDN.

Vytvoř `package.json` se skripty:

```json
{
  "scripts": {
    "dev": "tailwindcss -i ./input.css -o ./dist/output.css --watch",
    "build": "tailwindcss -i ./input.css -o ./dist/output.css --minify"
  },
  "devDependencies": {
    "tailwindcss": "latest"
  }
}
```

Vytvoř `input.css`:

```css
@import "tailwindcss";
```

Vytvoř `tailwind.config.js`, pokud je pro použitou verzi Tailwindu potřeba. Obsah má sledovat všechny HTML soubory:

```js
export default {
  content: [
    "./*.html",
    "./lekce-*/*.html"
  ],
  theme: {
    extend: {}
  }
}
```

Každý HTML soubor musí obsahovat:

```html
<link rel="stylesheet" href="../dist/output.css">
```

Stránky piš v češtině. Používej sémantické HTML značky: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `form`.

Dbej na přístupnost:
- smysluplné nadpisy,
- `alt` u obrázků,
- `label` u formulářových prvků,
- viditelný focus stav,
- dostatečný kontrast,
- nepoužívej prázdné odkazy bez popisu.

Kód piš přehledně a výukově. Přidej komentáře v HTML, ale pouze tam, kde pomáhají studentům pochopit strukturu nebo použití Tailwindu.

---

# Lekce 1: Responzivní IT magazín

## Soubor

`lekce-1-it-magazin/index.html`

## Cíl stránky

Vytvoř responzivní web technologického magazínu s články o informačních technologiích. Stránka má odpovídat duchu předlohy `lekce1.png`.

## Vizuální charakter

Moderní čistý magazínový layout:
- světlé pozadí,
- tmavá horní navigace,
- modré akcenty,
- výrazná hero sekce,
- karty článků,
- postranní panel,
- patička.

## Struktura stránky

Stránka bude obsahovat:

1. Horní navigaci
   - logo/název „IT Magazín“
   - položky: Domů, Články, Kategorie, O nás, Kontakt
   - ikona nebo textové tlačítko pro vyhledávání

2. Hero sekci
   - štítek „Hlavní článek“
   - nadpis: „Budoucnost umělé inteligence v roce 2025“
   - krátký perex
   - tlačítko „Číst dál“
   - vizuální box nebo obrázek s motivem AI

3. Sekci „Nejnovější články“
   - tři karty článků v gridu
   - každá karta: obrázek/placeholder, kategorie, nadpis, perex, datum, délka čtení

4. Postranní panel
   - kategorie s počty článků
   - seznam „Nejčtenější“

5. Sekci „Další zajímavé články“
   - jednoduchý seznam článků s menšími náhledy

6. Patičku
   - stručný popis magazínu
   - odkazy
   - newsletter formulář

## Responzivita

Implementuj mobile-first layout:

- mobil: vše v jednom sloupci,
- tablet: karty ve dvou sloupcích,
- desktop: hlavní obsah + sidebar pomocí `lg:grid-cols-3`, hlavní obsah `lg:col-span-2`.

## Povinně použij tyto Tailwind principy

Použij a ve vhodných místech okomentuj:

- `container`
- `mx-auto`
- `px-4`
- `grid`
- `gap-*`
- `md:grid-cols-2`
- `lg:grid-cols-3`
- `lg:col-span-2`
- `rounded-*`
- `shadow-*`
- `hover:*`
- `transition`
- `text-slate-*`
- `bg-slate-*`
- `bg-blue-*`

## Orientační třídy

Používej podobné kombinace:

```html
<main class="mx-auto max-w-6xl px-4 py-8">
<section class="grid gap-8 lg:grid-cols-3">
<article class="overflow-hidden rounded-2xl bg-white shadow-md transition hover:-translate-y-1 hover:shadow-xl">
```

---

# Lekce 2: Responzivní školní fotogalerie

## Soubor

`lekce-2-fotogalerie/index.html`

## Cíl stránky

Vytvoř responzivní stránku školní fotogalerie obsahující 8 fotografií školy. Stránka má odpovídat duchu předlohy `lekce2.png`.

Použij fotografie:

```text
../assets/images/skola-small01.jpg
../assets/images/skola-small02.jpg
../assets/images/skola-small03.jpg
../assets/images/skola-small04.jpg
../assets/images/skola-small05.jpg
../assets/images/skola-small06.jpg
../assets/images/skola-small07.jpg
../assets/images/skola-small08.jpg
```

## Vizuální charakter

Moderní školní galerie:
- fialová nebo indigo navigace,
- velká hero sekce s fotografií školy jako pozadím,
- filtrovací tlačítka,
- mřížka fotografií,
- karty s překryvným popiskem při najetí,
- čistá patička.

## Struktura stránky

Stránka bude obsahovat:

1. Navigaci
   - název školy „SŠPU Opava“
   - odkazy: Domů, O škole, Galerie, Novinky, Kontakt

2. Hero sekci
   - pozadí tvořené jednou školní fotografií
   - tmavý overlay
   - nadpis „Fotogalerie školy“
   - podnadpis „Prohlédněte si naši školu a její okolí objektivem fotoaparátu.“

3. Filtrovací tlačítka
   - Všechny fotografie
   - Budovy
   - Interiéry
   - Okolí
   - Detail

Tlačítka nemusí skutečně filtrovat pomocí JavaScriptu. Mají být vizuální součástí UI.

4. Galerie
   - přesně 8 fotografií
   - každá fotografie v kartě
   - použij `object-cover`
   - zachovej jednotný poměr stran
   - při hover efektu se fotografie mírně zvětší
   - objeví se tmavý gradient overlay s popiskem

Doporučené popisky:
- „Hlavní budova školy“
- „Pohled přes park“
- „Historická fasáda“
- „Areál školy“
- „Školní dvůr“
- „Vstupní označení školy“
- „Budova a okolí“
- „Školní zahrada“

5. Patička
   - název školy
   - rychlé odkazy
   - kontakt
   - copyright

## Responzivita

- mobil: 1 sloupec,
- tablet: 2 sloupce,
- desktop: 4 sloupce.

Použij:

```html
<section class="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
```

## Povinně použij tyto Tailwind principy

- `relative`
- `absolute`
- `inset-0`
- `bg-black/50`
- `object-cover`
- `aspect-[4/3]` nebo `aspect-video`
- `group`
- `group-hover:*`
- `transition`
- `duration-300`
- `hover:scale-105`
- `rounded-2xl`
- `shadow-lg`
- `overflow-hidden`

## Vzorový základ karty fotografie

```html
<article class="group relative overflow-hidden rounded-2xl bg-slate-200 shadow-md">
  <img
    src="../assets/images/skola-small01.jpg"
    alt="Hlavní budova školy"
    class="aspect-[4/3] w-full object-cover transition duration-300 group-hover:scale-105"
  >
  <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/70 to-transparent p-4 text-white">
    <h3 class="font-semibold">Hlavní budova školy</h3>
    <p class="text-sm text-white/80">Školní fotogalerie</p>
  </div>
</article>
```

---

# Lekce 3: Registrační formulář studenta

## Soubor

`lekce-3-formular/index.html`

## Cíl stránky

Vytvoř kompletní registrační formulář studenta. Stránka má odpovídat duchu předlohy `lekce3.png`.

## Vizuální charakter

Moderní formulářová stránka:
- bílé pozadí,
- zelené/emerald akcenty,
- velká karta formuláře,
- dvousloupcový layout na desktopu,
- validní a chybové stavy,
- přehledné popisky.

## Struktura stránky

Stránka bude obsahovat:

1. Nadpisovou část
   - „Registrace studenta“
   - „Vyplňte své údaje pro vytvoření studentského účtu.“

2. Velkou kartu formuláře
   - jméno
   - příjmení
   - e-mail
   - telefon
   - heslo
   - potvrzení hesla
   - datum narození
   - adresa bydliště
   - město
   - obor zájmu
   - pohlaví jako radio skupina
   - zájmy jako checkboxy
   - textarea „O mně“
   - upload profilové fotografie
   - souhlas se zpracováním údajů
   - tlačítko „Vytvořit účet“
   - tlačítko „Zpět“

Formulář nemusí odesílat data. Může mít `action="#"`.

3. Stavové ukázky
   - e-mail jako validní pole se zeleným okrajem
   - potvrzení hesla jako chybové pole s červeným okrajem a hláškou „Hesla se neshodují“
   - běžná pole s focus stavem

## Responzivita

- mobil: jeden sloupec,
- desktop: dva sloupce od `md`.

Použij:

```html
<div class="grid gap-6 md:grid-cols-2">
```

## Přístupnost

Každé pole musí mít `label`. Skupiny radio a checkbox prvků vlož do `fieldset` a použij `legend`.

Použij vhodné typy inputů:
- `type="email"`
- `type="tel"`
- `type="password"`
- `type="date"`
- `type="file"`

## Povinně použij tyto Tailwind principy

- `focus:ring-2`
- `focus:border-emerald-500`
- `border-slate-300`
- `border-red-500`
- `text-red-600`
- `bg-red-50`
- `rounded-lg`
- `shadow-xl`
- `md:grid-cols-2`
- `col-span-1`
- `md:col-span-2`
- `accent-emerald-600`
- `disabled:opacity-50`

## Vzorový styl inputu

```html
<input
  class="mt-1 w-full rounded-lg border border-slate-300 px-4 py-2 text-slate-800 shadow-sm outline-none transition focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200"
>
```

## Vzorový chybový input

```html
<input
  class="mt-1 w-full rounded-lg border border-red-500 bg-red-50 px-4 py-2 text-slate-800 outline-none focus:ring-2 focus:ring-red-200"
>
<p class="mt-1 text-sm text-red-600">Hesla se neshodují.</p>
```

---

# Lekce 4: Pokročilá Tailwind landing page

## Soubor

`lekce-4-pokrocile/index.html`

## Cíl stránky

Vytvoř pokročilejší landing page pro školní IT projekt. Stránka má odpovídat duchu předlohy `lekce4.png`.

Má ukázat pokročilé možnosti Tailwindu:
- dark mode vzhled,
- gradienty,
- glassmorphism,
- opakované komponenty,
- stavové varianty,
- responzivní layout,
- dekorativní efekty,
- pokročilejší vizuální hierarchii.

## Vizuální charakter

Tmavá moderní landing page:
- tmavé slate/indigo pozadí,
- fialové, tyrkysové a zelené akcenty,
- gradientní hero sekce,
- skleněné karty s průhledností,
- výrazné CTA,
- karty projektů,
- statistiky,
- patička.

## Struktura stránky

1. Navigace
   - název „SŠPU Opava“
   - odkazy: Domů, O škole, Obory, Projekty, Novinky, Kontakt
   - vizuální přepínač light/dark mode jako dekorace, nemusí fungovat pomocí JavaScriptu

2. Hero sekce
   - štítek „Moderní vzdělávání“
   - nadpis „Inspirujeme budoucí IT profesionály“
   - část textu zvýrazni gradientem
   - krátký popis
   - dvě tlačítka: „Prozkoumejte obory“, „Prohlédnout projekty“
   - vedle hero textu obrázek nebo vizuální karta

3. Statistiky
   - „600+ studentů“
   - „25+ učitelů“
   - „30+ oborů“

4. Feature karty
   - Moderní technologie
   - Praxe a projekty
   - Komunita a podpora
   - Budoucnost

5. Sekce „Vybrané studentské projekty“
   - čtyři projektové karty:
     - AI Chat Assistant
     - Webová aplikace
     - Mobilní aplikace
     - Network Monitor
   - každá karta: obrázek/gradient, technologie jako badge, krátký popis

6. CTA pruh
   - „Chcete se stát součástí naší školy?“
   - tlačítko „Přihlášení ke studiu“

7. Patička
   - odkazy, obory, newsletter, sociální sítě

## Responzivita

- mobil: jeden sloupec,
- tablet: dvousloupcové sekce,
- desktop: široký layout s větší hero sekcí.

Použij:
- `sm:`
- `md:`
- `lg:`
- `xl:`

## Povinně použij tyto Tailwind principy

- `bg-slate-950`
- `text-white`
- `bg-gradient-to-r`
- `from-*`
- `via-*`
- `to-*`
- `text-transparent`
- `bg-clip-text`
- `backdrop-blur`
- `bg-white/10`
- `border-white/10`
- `hover:scale-105`
- `transition`
- `focus-visible:ring-2`
- `dark:*` alespoň v jedné ukázkové komponentě
- `grid`
- `md:grid-cols-2`
- `lg:grid-cols-4`

## Vzorové části

Gradientní nadpis:

```html
<h1 class="text-4xl font-extrabold tracking-tight text-white md:text-6xl">
  Inspirujeme budoucí
  <span class="bg-gradient-to-r from-violet-400 to-cyan-300 bg-clip-text text-transparent">
    IT profesionály
  </span>
</h1>
```

Glass karta:

```html
<article class="rounded-2xl border border-white/10 bg-white/10 p-6 shadow-xl backdrop-blur transition hover:-translate-y-1 hover:bg-white/15">
  <h3 class="text-lg font-semibold text-white">Moderní technologie</h3>
  <p class="mt-2 text-sm text-slate-300">Výuka programování, sítí, databází a webových aplikací.</p>
</article>
```

CTA tlačítko:

```html
<a
  href="#"
  class="inline-flex items-center rounded-xl bg-violet-600 px-5 py-3 font-semibold text-white shadow-lg shadow-violet-900/30 transition hover:scale-105 hover:bg-violet-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-violet-300"
>
  Prozkoumejte obory
</a>
```

---

# README.md

Vytvoř stručný `README.md`, který vysvětlí:

1. účel projektu,
2. jak nainstalovat závislosti,
3. jak spustit Tailwind build,
4. jak otevřít jednotlivé stránky,
5. co se studenti v každé lekci naučí.

## README má obsahovat například

```md
# Tailwind CSS – 4 projektové lekce

Tento projekt obsahuje čtyři samostatné HTML stránky pro výuku Tailwind CSS.

## Instalace

```bash
npm install
```

## Vývojový režim

```bash
npm run dev
```

## Produkční build

```bash
npm run build
```

## Lekce

1. Responzivní IT magazín
2. Školní fotogalerie
3. Registrační formulář studenta
4. Pokročilá landing page
```

---

# Důležité zásady pro generování kódu

- Vytvoř validní a čitelný HTML kód.
- Nepoužívej JavaScript, pokud není nezbytný.
- Nepoužívej externí obrázky z internetu.
- Používej lokální cesty k obrázkům.
- Všechny texty piš česky.
- Vzhled má být moderní, čistý a podobný grafickým předlohám.
- V každé stránce doplň krátké komentáře vysvětlující důležité Tailwind části.
- Nezahlcuj HTML zbytečnými komentáři.
- Vytvoř stránky tak, aby šly otevřít přímo v prohlížeči po sestavení CSS.
- Dbej na responzivitu a přístupnost.
- Používej konzistentní vizuální styl uvnitř každé lekce.
