# Lekce 2: Responzivní školní fotogalerie (Tailwind CSS)

Tato lekce se zaměřuje na práci s obrázky, overlay vrstvami a hover efekty pomocí Tailwind utility tříd.

## Co se v této lekci naučíte

- Jak postavit hero sekci s obrázkem přes celou šířku.
- Jak používat `relative` / `absolute` / `inset-0` pro vrstvení.
- Jak vytvořit galerii pomocí `grid` s breakpointy.
- Jak použít `group` a `group-hover:*` pro efekt na kartě.
- Jak kontrolovat poměr stran obrázku (`aspect-[4/3]`) a ořez (`object-cover`).

## Kde je kód

- Stránka: `index.html`
- Obrázky: `../assets/images/skola-small01.jpg` až `skola-small08.jpg`

## Struktura stránky

1. `header` + navigace školy.
2. Hero sekce s tmavým overlay.
3. Vizuální filtrovací tlačítka.
4. Galerie 8 fotografií.
5. Patička s kontaktem.

## Klíčové Tailwind principy vysvětlené jednoduše

### 1) Overlay vrstva nad obrázkem

**Jak to funguje v praxi:**

Chceme mít text čitelný přes fotku. Bez overlay by na jasných částech fotky nebyly vidět bílé texty. Proto vrstvíme a tmavíme.

Použivané třídy:

- `relative` na rodiči (sekce) – vytvoří "kotvovací bod" pro absolutně pozicované prvky.
- `absolute inset-0` na overlay prvku – umístí div přesně na pozici rodiče (`inset-0` = top+bottom+left+right = 0).
- `bg-black/50` – čerň s 50% průhledností (to `/50` znamená).
- `overflow-hidden` – zabrání, aby obsah přesahal původní rámec.

Příklad:

```html
<section class="relative overflow-hidden">
  <!-- Obrázek na pozadí -->
  <img class="h-72 w-full object-cover" src="..." alt="...">
  
  <!-- Tmavá vrstva přes fotku -->
  <div class="absolute inset-0 bg-black/50"></div>
  
  <!-- Text na vrchu (přes overlay) -->
  <div class="absolute inset-0 flex items-center">
    <h1 class="text-white">Fotogalerie</h1>
  </div>
</section>
```

**Výsledek:** obrázek je vidět, ale je ztmavený, takže bílý text je perfektně čitelný.

### 2) Galerie jako responsivní mřížka

- `grid gap-4` – základní mřížka.
- `sm:grid-cols-2` – na tabletu 2 sloupce.
- `lg:grid-cols-4` – na desktopu 4 sloupce.

Příklad:

```html
<section class="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">...</section>
```

### 3) Efekt zvětšení obrázku při hover

Chceme, aby se obrázek zvětšil, když najedeme na kartu. Ale jen obrázek, ne celá karta.

**Jak na to:**

- `group` – je to Tailwind trik. Umístíme `group` na rodiče (kartu) a pak řekneme: "Všechno, co má `group-hover:*`, se změní, když je rodiče najetý."
- `group-hover:scale-105` – když najedeme na group (kartu), obrázek se zvětší na 105% původní velikosti (5% zvětšení).
- `transition` – bez tohoto by se obrázek skokem zvětšil. S transitions je to plynulé.
- `duration-300` – animace trvá 300 milisekund.

Příklad:

```html
<article class="group overflow-hidden rounded-2xl">
  <img class="transition duration-300 group-hover:scale-105" src="..." alt="...">
</article>
```

**Co se stane:**
1. Otevřete stránku → obrázek je normální.
2. Najedete myší na kartu → `group-hover:` se aktivuje.
3. Obrázek se plynule zvětší na 105% (trvá 300ms).
4. Odjedete myší → zvětšení se vrátí plynule zpět.

**Proč `overflow-hidden`?** Bez toho by se zvětšený obrázek

 přesunul mimo kartu. S ním zůstáva karta čistá.

### 4) Poměr stran a ořez

**Problem:** dáte do galérie fotky různých velikostí (někdy je má 16:9, někdy 4:3). Bez opatření by vypadala chaoticky.

**Řešení:**

- `aspect-[4/3]` – řekne HTML: "Každá karta musí mít poměr stran 4:3." Tailwind automaticky vypočítá výšku na základě šířky.
- `object-cover` – pokud je fotka jiné velikosti, nedeformujeme ji. Místo toho ji "ořízneme" (crop), aby vyplnila kartu.
  - Alternativa `object-contain` by fotku celou vložila, ale pak by byly bílé pruhy.
  - `object-fill` by fotku natáhl (deformace).

Příklad:

```html
<img src="fotka.jpg" alt="..." class="aspect-[4/3] w-full object-cover">
```

**Výsledek:**
- Všechny karty mají přesně stejnou velikost (4:3 poměr).
- Fotky se nezkreslují, jen se ořezávají na potřebný obsah.
- Galerie vypadá extrémně čistě a profesionálně.

**Praktické velikosti:**
- `aspect-[16/9]` – widescreen (video formát).
- `aspect-[4/3]` – starší fotografie.
- `aspect-square` – čtvercové fotky.

### 5) Překryvný popisek

- `absolute inset-x-0 bottom-0` – popisek je dole přes celou šířku.
- `bg-gradient-to-t from-black/70 to-transparent` – čitelný přechod.

## Mini slovník tříd

- `rounded-2xl` – zaoblené rohy karty.
- `shadow-lg` – výraznější stín.
- `overflow-hidden` – obsah nepřetéká mimo kartu.
- `text-white/80` – bílý text s průhledností.

## Cvičení pro začátečníky

1. Změňte poměr stran karet na `aspect-video`.
2. Zkraťte animaci na `duration-150` a porovnejte dojem.
3. Změňte overlay v hero z `bg-black/50` na `bg-black/60`.

## Časté chyby

- Chybí `relative` na rodiči, takže `absolute` overlay je špatně umístěný.
- Použití `scale-105` bez `overflow-hidden` (obrázek přetéká přes kartu).
- Nedostatečný kontrast textu na obrázku bez gradientu.
