# Lekce 3: Registrační formulář studenta (Tailwind CSS)

Tato lekce ukazuje, jak navrhnout přehledný a přístupný formulář v Tailwindu včetně focus, validního a chybového stavu.

## Co se v této lekci naučíte

- Jak vytvořit formulář ve 2 sloupcích (`md:grid-cols-2`).
- Jak stylovat `input`, `select`, `textarea`, `file`.
- Jak řešit focus stav (`focus:ring-2`, `focus:border-emerald-500`).
- Jak ukázat validní pole (zelený stav) a chybové pole (červený stav).
- Jak správně použít `label`, `fieldset`, `legend`.

## Kde je kód

- Stránka: `index.html`

## Jak je formulář složený

1. Nadpis + krátký popis.
2. Velká karta (`rounded-2xl`, `shadow-xl`).
3. Form grid pro jednotlivá pole.
4. Radio skupina (pohlaví) a checkbox skupina (zájmy).
5. Akční tlačítka „Vytvořit účet“ a „Zpět“.

## Důležité Tailwind utility (vysvětlení)

### 1) Rozvržení formuláře

**Idea:** na mobilu je formulář jasně v jednom sloupci. Na tabletu/desktopu lze jména a příjmení vedle sebe, ale textarea či tlačítka přes všechny sloupce.

Použivané třídy:

- `grid gap-6` – základní grid s odstupem 1.5rem mezi prvky.
- `md:grid-cols-2` – od `md` (768px) jsou 2 sloupce. Tedy bez `md:` je to 1 sloupec (mobilní default).
- `col-span-1` – prvek zabere 1 sloupec. Na mobilu nemá efekt (je tam jen 1 sloupec). Na tabletu/desktopu zabere polovinu.
- `md:col-span-2` – prvek zabere **2 sloupce** (tedy plnou šířku formuláře od `md` breakpointu).

Příklad:

```html
<form class="grid gap-6 md:grid-cols-2">
  <!-- Jméno a příjmení se budou na tabletu vedle sebe -->
  <div class="col-span-1">
    <label for="jmeno">Jméno</label>
    <input id="jmeno" ...>
  </div>
  <div class="col-span-1">
    <label for="prijmeni">Příjmení</label>
    <input id="prijmeni" ...>
  </div>
  
  <!-- Textarea přes celou šířku -->
  <div class="md:col-span-2">
    <label for="omne">O mně</label>
    <textarea id="omne" ...></textarea>
  </div>
  
  <!-- Tlačítka také přes všechny sloupce -->
  <div class="md:col-span-2 flex gap-3">
    <button>Vytvořit</button>
    <button>Zpět</button>
  </div>
</form>
```

**Jak to vypadá:**
- **Mobil:** Vše pod sebou v jednom sloupci.
- **Tablet:** Jméno a příjmení vedle sebe, textarea a tlačítka pod nimi (přes oba sloupce).

### 2) Základní styl vstupních polí

- `border border-slate-300` – neutrální rámeček o tloušťce 1px se šedivou barvou (slate-300).
- `rounded-lg` – zaoblené rohy o poloměru 0.5rem (8px). Moderní design bez ostrých rohů.
- `w-full` – pole vyplní šířku rodiče (kontejneru), co dostane.
- `px-4 py-2` – odsazení vnitř pole (jak daleko je text od kraje).
- `shadow-sm` – velmi jemný stín, který opticky odděluje pole od bílého pozadí karty.
- `outline-none` – odstranění default prohlížečového outline (modrý/oranžový rámeček).
  - Bez toho bychom měli standardní Chrome outline. S tím o tom řídíme my.
- `transition` – změny barvy (focus) budou plynulé, ne skokové.

### 3) Focus stav

**Problem:** když se uživatel klikne do pole (focus), nevidí v DEFAULT stylech, že se pole aktivovalo.

**Řešení:**

- `focus:border-emerald-500` – když se focusuje pole, rámeček změní z slate-300 na emerald-500 (zelená). Ihned vidíme, aby pole je aktivní.
- `focus:ring-2` – přidáme malý "ring" (kroužek) kolem pole. 
- `focus:ring-emerald-200` – ring je jemně zelený (emerald-200), aby netlačil.

Bez `-ring-2` by to vypadalo takto:
```html
<input class="border border-slate-300 focus:border-emerald-500">
```
Ale s ringem:
```html
<input class="border border-slate-300 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200">
```

**Výsledek:** Když kliknu do pole:
1. Rámeček zmodrá (border-emerald-500).
2. Okolo se objeví jemný zelený kroužek.
3. Je to mnohem jasnější signál, že pole je aktivní.

**Proč to dělat?** Přístupnost. Uživatelé, zejména ti co jezdí klávesnicí, potřebují vidět, kde se nacházejí.

### 4) Validní a chybový stav

Validní pole e-mailu:

- `border-emerald-500`
- `bg-emerald-50`

Chybový stav hesla:

- `border-red-500`
- `bg-red-50`
- `text-red-600` u chybové zprávy

### 5) Radio a checkbox

**Problém:** standardní radio buttonů a checkboxy vypadají nudně a těžko se stylují.

**Řešení:**

- `accent-emerald-600` – mění barvu zaškrtávacích prvků (to zeleného "ptáčka" nebo kolečka) na emerald.
  - Bez toho by byl modré (browser default).
  - Kombinujte s barvou ostatního formuláře.

Příklad:
```html
<input type="radio" name="pohlavi" class="accent-emerald-600">
```

**Pro skupiny (radio/checkbox):**

- `fieldset` – HTML element, který skupinu semantic seskupuje.
- `legend` – nadpis pro skupinu ("Pohlaví", "Zájmy").

Semantic struktura:
```html
<fieldset class="col-span-1 rounded-lg border border-slate-300 p-4">
  <legend class="px-1 text-sm font-medium text-slate-700">Pohlaví</legend>
  <div class="mt-2 space-y-2 text-sm">
    <label><input type="radio" name="pohlavi" class="accent-emerald-600"> Muž</label>
    <label><input type="radio" name="pohlavi" class="accent-emerald-600"> Žena</label>
  </div>
</fieldset>
```

**Přístupnost:** 
- Čtečka obrazovky řekne: "Skupiny formuláře: Pohlaví".
- Pak vypíše jednotlivé volby.
- Bez `<fieldset>` a `<legend>` by byly jen rozprostřené checkboxy bez kontextu.

### 6) Stav tlačítek

- `hover:bg-emerald-500` – vizuální odezva.
- `focus-visible:ring-2` – klávesnicový focus.
- `disabled:opacity-50` – připravený vizuální stav pro disabled tlačítko.

## Mini slovník tříd

- `text-sm` – menší text (labely, nápovědy).
- `font-medium` / `font-semibold` – zvýraznění důležitých popisků.
- `mt-1`, `mt-3` – vertikální odstupy.
- `w-full` – pole vyplní šířku kontejneru.

## Cvičení pro začátečníky

1. Přidejte nové pole „PSČ“ vedle města.
2. U tlačítka „Vytvořit účet“ vyzkoušejte barvu `bg-teal-600`.
3. Přidejte helper text pod telefon (např. „Formát: +420 ...“).

## Časté chyby

- Input bez odpovídajícího `label`.
- Radio buttony mimo `fieldset`.
- Chybí `type` u speciálních polí (`email`, `tel`, `date`, `file`).
- Focus styl je slabý nebo neviditelný.
