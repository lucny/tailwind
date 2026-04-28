# Lekce 1: Responzivní IT magazín (Tailwind CSS)

Tato lekce ukazuje, jak v Tailwindu postavit moderní magazínovou stránku: navigaci, hero sekci, článkové karty, sidebar a patičku.

## Co se v této lekci naučíte

- Jak pracovat s **mobile-first** přístupem.
- Jak vytvořit layout pomocí `grid` + `col-span`.
- Jak stylovat karty pomocí `rounded-*`, `shadow-*`, `hover:*`, `transition`.
- Jak používat barevnou paletu `slate` a `blue`.
- Jak přidat základní přístupnost (`aria-label`, focus styly, smysluplné nadpisy).

## Kde je kód

- Stránka: `index.html`
- CSS build: `../dist/output.css`

## Struktura stránky (rychlá mapa)

1. `header` + `nav` – horní navigace.
2. `main` – hero + hlavní obsah.
3. Hlavní část (`lg:col-span-2`) – seznam článků.
4. `aside` – kategorie a nejčtenější články.
5. `footer` – odkazy + newsletter.

## Nejčastější Tailwind třídy v této lekci

### 1) Šířka, zarovnání a odsazení

- `container` – centrovaný blok s rozumnou maximální šířkou. Tailwind automaticky přidá `max-width` podle velikosti displeje.
- `mx-auto` – horizontální vycentrování (margin-left a margin-right na auto).
- `px-4` – vnitřní odsazení vlevo a vpravo (1 rem = 16px). Na mobilech 4px stačí, aby text nebyl až na kraji.
- `py-8` – odsazení nahoře a dole (2 rem = 32px). Vytváří dýchání okolo obsahu.
- `max-w-6xl` – omezení maximální šířky hlavního obsahu na `64rem` (1024px). Bez toho by byl text na velkých monitorech nepříjemně dlouhý.

**Proč je to důležité:** 
- Stránka není "nalepená" na krajích mobilů ani se neroztahuje na ultraširokých monitorech.
- Text je čitelný, protože řádky nejsou příliš dlouhé.
- Obsah má vzduch okolo sebe, což zvyšuje vnímání kvality.

**Praktický příklad:**
```html
<main class="container mx-auto max-w-6xl px-4 py-8">
  <!-- Na mobilu: px-4 = 16px odsazení, vše pod sebou -->
  <!-- Na desktopu: max-w-6xl omezuje šířku, mx-auto centruje -->
</main>
```

### 2) Grid layout

- `grid` – zapne CSS Grid (prostě řekne prohlížeči: "Budeme používat grid").
- `gap-6` – mezera **mezi** všemi položkami (1.5rem = 24px). Je to jak odvzdušnění mezi kartami.
- `md:grid-cols-2` – od tabletu nastav 2 sloupce. Bez prefixu `md:` by to byl mozek (v jednom sloupci), s `md:` se změní na tablet.
- `lg:grid-cols-3` – od desktopu 3 sloupce. Teď máme místo na tři prvky vedle sebe.
- `lg:col-span-2` – prvek zabere 2 sloupce ze 3. Ostatní prvky zabírají 1 sloupec.

**Vizualizace:**
```
Mobil (vše pod sebou):
[    Obsah    ]
[    Sidebar  ]

Tablet (md:):
[ Obsah | Sidebar ]

Desktop (lg:grid-cols-3):
[     Obsah     |  Sidebar ]
[  (2 sloupce)  | (1 sloupec)]
```

**Použití v projektu:** 
- Hlavní obsah články (`lg:col-span-2`) a sidebar s kategoriemi (`1 sloupec`) jsou vedle sebe na desktopu.
- Na mobilu vše pod sebou pro snadné čtení.
- Na tabletu už dva sloupce, aby se lépe využilo místo.

### 3) Karty článků

- `rounded-2xl` – zaoblené rohy o poloměru 1rem (16px). Bez toho by karty vypadaly chladně.
- `shadow-md` – mírnější stín (např. `box-shadow: 0 4px 6px ...`). Odděluje kartu od pozadí.
- `shadow-xl` – větší stín. Používáme ho při hoveru, aby karta opticky "vyletěla".
- `overflow-hidden` – skryje obrázek, který by přesahal zaoblené rohy. Bez toho by obrázek "trčel" mimo kartu.
- `transition` – aktivuje plynulou změnu všech vlastností (trvá 150ms).
- `hover:-translate-y-1` – zvedneme kartu o 4 pixely (translateY = -1 = -0.25rem = -4px).
- `hover:shadow-xl` – zvětšíme stín při hoveru.

**Efekt:** 
Kdy se podíváte na kartu, vypada obyčejně. Ale když na ni najedete myší, jemně se zvedne a padá na ni větší stín. To vytváří dojem, že karta "reaguje" na vaši interakci.

**Kód na kartě:**
```html
<article class="overflow-hidden rounded-2xl bg-white shadow-md transition hover:-translate-y-1 hover:shadow-xl">
  <!-- obrázek a obsah -->
</article>
```

### 4) Barvy a typografie

- `bg-slate-*`, `text-slate-*` – neutrální základ.
- `bg-blue-*`, `text-blue-*` – akcentní barva.
- `text-3xl`, `font-extrabold`, `tracking-wide` – práce s hierarchií textu.

**Tip pro začátečníky:** nejdřív nastavte neutrální základ (`slate`) a až potom přidávejte akcent (`blue`).

### 5) Přístupnost

- `aria-label` na navigaci a sidebar.
- `alt` texty u obrázků.
- `focus-visible:ring-2` + `focus-visible:outline-none` pro klávesnicovou navigaci.

**Důvod:** stránka je použitelnější i bez myši.

## Jak funguje responzivita v této lekci

Tailwind používá **mobile-first** přístup: nejdřív napíšete styly pro mobil, pak je za breakpointy měníte.

**Breakpoint prefixy v Tailwindu:**

- **Bez prefixu** (např. `grid-cols-1`) = mobilní styl (tento styl se použije na všech velikostech, pokud ho nepřepíšete).
- **`sm:*`** (640px a výše) = menší tablety.
- **`md:*`** (768px a výše) = tablety.
- **`lg:*`** (1024px a výše) = laptopy a desktopy.
- **`xl:*`** (1280px a výše) = velké monitory.

**Příklad – jak se mění layout:**

```html
<section class="grid gap-8 lg:grid-cols-3">
  <div class="lg:col-span-2">Hlavní obsah</div>
  <aside>Sidebar</aside>
</section>
```

1. **Na mobilu (do 1024px):** `lg:grid-cols-3` se ignoruje, takže je to jeden sloupec pod sebou (default grid bez breakpointu).
2. **Na desktopu (1024px+):** `lg:grid-cols-3` se aktivuje, vytvoří se 3 sloupce.
   - Hlavní obsah zabere 2 sloupce (`lg:col-span-2`).
   - Sidebar nabere zbývající 1 sloupec.

**Praktické čísla:**
- Mobilní telefon: ~375–480px šířka.
- Tablet v leže: ~768px.
- Laptop: ~1024–1440px.
- Velkoobraz monitor: 1920px+.

## Mini slovník tříd z lekce

- `rounded-xl`, `rounded-2xl` – míra zaoblení.
- `text-sm`, `text-lg`, `text-2xl` – velikost textu.
- `font-medium`, `font-semibold`, `font-bold` – tloušťka písma.
- `space-y-4` – svislé rozestupy mezi prvky.
- `inline-flex` – flex chování v inline prvku (často tlačítka).

## Cvičení pro začátečníky

1. Změňte akcentní barvu z modré na emerald (`blue` → `emerald`).
2. U karet zvětšete hover efekt (`hover:-translate-y-2`).
3. Přidejte čtvrtou kartu článku a sledujte, jak se chová v `md:grid-cols-2`.

## Nejčastější chyby

- Chybějící `transition` při použití `hover:*` (efekt pak „skáče“).
- Použití `lg:grid-cols-3` bez `grid`.
- Slabý kontrast textu (např. světlý text na světlém pozadí).
