# Lekce 4: Pokročilá landing page (Tailwind CSS)

Tato lekce ukazuje pokročilejší vizuální techniky Tailwindu: dark styl, gradienty, glassmorphism, opakovatelné karty a responzivní layout.

## Co se v této lekci naučíte

- Jak navrhnout tmavý vzhled pomocí `bg-slate-950` a `text-white`.
- Jak vytvářet gradientní text (`bg-clip-text` + `text-transparent`).
- Jak použít efekt „skla“ (`bg-white/10`, `border-white/10`, `backdrop-blur`).
- Jak skládat opakovatelné komponenty v gridu.
- Jak používat `focus-visible:ring-2` pro přístupná tlačítka.
- Jak fungují `dark:*` varianty.

## Kde je kód

- Stránka: `index.html`

## Struktura stránky

1. Sticky navigace s dekorativním přepínačem režimu.
2. Hero sekce: badge, velký nadpis, CTA tlačítka.
3. Statistiky školy.
4. Feature karty.
5. Sekce projektů (4 karty).
6. CTA pruh.
7. Patička + ukázka `dark:*` varianty.

## Klíčové Tailwind koncepty pro začátečníky

### 1) Dark základ

**Idea:** tmavý design je moderní a příjemný pro oči, ale vyžaduje precizní přístup k barvám.

Použivané barvy:

- `bg-slate-950` – jedemý problém dne (slate-950 = #030712). Takřka čistě černé, není to ale úplná čeň (je lépe na oči).
- `text-white` – hlavní nadpisy a důležitý obsah. Bílá (`#ffffff`) je nejkontrasnější.
- `text-slate-300` – sekundární text (perex, popisy). Trochu se vrací (slate-300 = #cbd5e1), není to však matné.
- `text-slate-400` – terciární text (metadata, Copyright). Ještě více zase (slate-400 = #94a3b8).

**Hierarchie v praxi:**
```html
<h1 class="text-white">Inspirujeme budoucí IT profesionály</h1>
<p class="text-slate-300">Praktická výuka, reálné projekty...</p>
<p class="text-slate-400">© 2026 SŠPU Opava</p>
```

**Proč tato hierarchie?**
- Bílý text: co je nejdůležitější.
- Slate-300: sekundární obsah, ale stále čitelsberný.
- Slate-400: malá metadata, Copyright, které jsou víceméně "mimo".

**Časté chyby:** všechny texty bílé. To vytváří únavu očí a matnost. Vždy mít hierarchii!

### 2) Gradientní text v nadpisu

**Idea:** chceme barvitý text, ne jen jednotnou barvu. Gradient dělá dojem "živo" a moderně.

Jak gradient funguje:

1. **`bg-gradient-to-r`** – definuje směr: zleva doprava (`to-r` = to-right). 
   - Možnosti: `to-r` (vpravo), `to-b` (dolů), `to-br` (dolů-vpravo), atd.

2. **`from-violet-400 via-cyan-300 to-emerald-300`** – definuje barvy:
   - `from-violet-400` – začína fialově.
   - `via-cyan-300` – uprostřed je azurová.
   - `to-emerald-300` – končí zeleně.
   - Prohlížeč sám plynule interpoluje mezi barvami.

3. **`bg-clip-text`** – říká: "Ten gradient aplikuj jako pozadí na text."

4. **`text-transparent`** – text se stane neviditelným (leda aby se viděl gradient jako pozadí).

Příklad:

```html
<h1>
  Inspirujeme budoucí
  <span class="bg-gradient-to-r from-violet-400 via-cyan-300 to-emerald-300 bg-clip-text text-transparent">
    IT profesionály
  </span>
</h1>
```

**Výsledek:** "IT profesionály" má barevný gradient (fialová → azurová → zelená).

**Kdy to použít?** Na nejdůležitější slova/nadpisy, aby vykukly. Ale ne všude, jinak je to chaotické!

### 3) Glassmorphism (efekt skla)

**Idea:** chceme efekt "skla" – průhledné karty, přes které vidíme pozadí, ale matné a s jemným obryem. Vypadá to moderně.

Jak se to dělá:

- **`bg-white/10`** – pozadí je bílé s 10% neprůhledností (90% průhledné). Takže skrz vidíme do pozadí, ale je to jemně zbíleno.

- **`border border-white/10`** – rámeček je také lehce viditelný (bílá s 10% ne přóhledností). Odděluje kartu od zbytku.

- **`backdrop-blur`** – rozmazání všeho za kartou. Bez toho by to vypadalo chaoticky (vidíme ostrý obsah za kartou). S blurrem to vypadá chytré.

- **`shadow-xl`** – i když je karta průhledná, stín jí dává hloubku.

Příklad:

```html
<article class="rounded-2xl border border-white/10 bg-white/10 p-6 shadow-xl backdrop-blur">
  <h3 class="text-lg font-semibold text-white">Moderní technologie</h3>
  <p class="mt-2 text-sm text-slate-300">Výuka...  </p>
</article>
```

**Visual efekt:**
1. Vidíte to, co je za kartou (třeba gradient pozadí).
2. Ale je to rozmazané a zbílené.
3. Karta má jemný bílý obrys.
4. Text v kartě je ostřý a čitelný.
5. Rezultát: moderní, sofistikovaný design.

**Kompatibilita:** `backdrop-blur` funguje na všech moderních prohlížečích. Na starších (IE11) se bude ignorovat a bude tam jen bílé pozadí — což je pořád ok.

### 4) Mikrointerakce

- `transition` – plynulé změny.
- `hover:scale-105` – jemné zvětšení karty/tlačítka.
- `hover:bg-violet-500` – změna barvy CTA.

**Poznámka:** u interakcí vždy kombinujte `hover:*` + `transition`.

### 5) Přístupnost a focus

- `focus-visible:outline-none`
- `focus-visible:ring-2`

Díky tomu je klávesnicový focus jasně viditelný.

### 6) Responzivní layout

V lekci (a obecně Tailwindu) se používají breakpointy. Znalost jich je klíčová!

**Breakpointy v Tailwindu:**

- **sm** (640px+) – telefony na šířku, malé tablety.
- **md** (768px+) – tablety v leže (iPad).
- **lg** (1024px+) – laptopy, menší monitory.
- **xl** (1280px+) – velké desktopy.
- **2xl** (1536px+) – extra velké monitory.

**Příklady z lekce:**

```html
<!-- Hero sekce: 1 sloupec na mobilu, 2 na tabletu/desktopu -->
<section class="grid gap-10 md:grid-cols-2 md:items-center">
</section>

<!-- Feature karty: na mobilu pod sebou, lg čtyři vedle sebe -->
<section class="grid gap-5 md:grid-cols-2 lg:grid-cols-4">
</section>

<!-- Text se zvětšuje s obrazovkou -->
<h1 class="text-4xl font-extrabold sm:text-5xl xl:text-6xl">
</h1>
```

**Jaké to vypadá:**

| Breakpoint | Velikost | Příklad | Layout |
|-----------|----------|---------|--------|
| Bez prefixu | **mobil** | 375px | 1 sloupec, vše pod sebou |
| `sm:` | **malý tablet** | 640px | začína se míchat |
| `md:` | **tablet** | 768px | 2 sloupce, lepší využití |
| `lg:` | **laptop** | 1024px | 4 sloupce, full desktop |
| `xl:` | **big monitor** | 1280px | to samé, ale text větší |

**Praktické rozdíly v lekci:**
- **Do md:** všechno pod sebou.
- **md-lg:** 2 sloupce (hero), nebo 2x2 grid (feature karty).
- **lg+:** 4 sloupce najednou, text je větší.

### 7) `dark:*` varianta

V patičce je ukázka kombinace:

- `dark:bg-slate-800`
- `dark:text-white`

To znamená: pokud je aktivní dark režim (typicky přes třídu `dark` na `<html>`), použijí se tyto styly.

## Mini slovník tříd

- `shadow-lg`, `shadow-xl` – hloubka prvků.
- `rounded-xl`, `rounded-2xl` – zaoblení.
- `inline-flex` – CTA tlačítka se zarovnáním obsahu.
- `border-white/10` – jemné oddělení prvků na tmavém pozadí.

## Cvičení pro začátečníky

1. Změňte primární CTA z violet na cyan.
2. U projektových karet nahraďte `hover:scale-105` za `hover:-translate-y-1`.
3. Přidejte pátou feature kartu a sledujte chování v `lg:grid-cols-4`.

## Časté chyby

- Příliš nízký kontrast textu na gradientu.
- Použití mnoha silných barev najednou bez hierarchie.
- Zapomenuté focus styly u tlačítek a odkazů.
