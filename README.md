# Tailwind CSS – 4 projektové lekce

Tento projekt obsahuje čtyři samostatné HTML stránky pro výuku Tailwind CSS na praktických příkladech.

## Co je Tailwind CSS?

**Tailwind CSS** je moderní CSS framework, který pracuje na principu **utility-first CSS**. Místo psaní vlastních CSS tříd píšete kombinace gotových utility tříd přímo do HTML.

### Porovnání přístupů

**Tradiční CSS:**
```css
/* styles.css */
.button {
  padding: 10px 20px;
  background-color: blue;
  color: white;
  border-radius: 8px;
}
```

```html
<!-- index.html -->
<button class="button">Klikni sem</button>
```

**Tailwind CSS:**
```html
<!-- Žádný separátní CSS soubor, vše je v HTML -->
<button class="px-5 py-2 bg-blue-600 text-white rounded-lg">Klikni sem</button>
```

### Proč Tailwind CSS?

1. **Rychlost vývoje** – nepíšete CSS, kombinujete utility třídy.
2. **Konzistence** – všechny marginální, paddingy, barvy jsou z předem definované palety.
3. **Menší CSS** – build process vygeneruje jen CSS pro třídy, které jste skutečně použili.
4. **Responzivita** – breakpointy (`md:`, `lg:`, atd.) jsou vestavěné.
5. **Moderní design** – zaoblení, stíny, opacity, gradienty – vše je připravené.

### Praktický příklad z projektu

Vezměte si kartu z lekce 1:

```html
<article class="overflow-hidden rounded-2xl bg-white shadow-md transition hover:-translate-y-1 hover:shadow-xl">
  <img src="..." alt="..." class="h-44 w-full object-cover">
  <div class="p-5">
    <p class="text-xs font-semibold uppercase text-blue-600">Bezpečnost</p>
    <h3 class="mt-2 text-lg font-semibold text-slate-900">Zero Trust</h3>
    <p class="mt-2 text-sm text-slate-600">Proč tradiční bezpečnost nestačí...</p>
  </div>
</article>
```

Což se bez Tailwindu vytvářelo by zbytečně dlouhým CSS kódem.

---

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

## Jak připojit Tailwind CSS k vlastnímu HTML

Jsou tři hlavní způsoby, jak používat Tailwind CSS:

### 1) CDN (rychlé testování, NE pro produkci!)

```html
<!DOCTYPE html>
<html>
<head>
  <!-- Tailwind přes CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-slate-100">
  <div class="container mx-auto px-4 py-8">
    <h1 class="text-3xl font-bold text-blue-600">Ahoj Tailwind!</h1>
  </div>
</body>
</html>
```

**Výhody:** žádná instalace, okamžitě funguje.  
**Nevýhody:** CSS není optimalizovaný, všechny třídy jsou zahrnuty, pomalé načítání.

**Kdy použít?** Prototypy, CodePen, rychlé testování.

### 2) Build process s npm (TENTO PROJEKT)

Jak děláme my – spustíte npm skripty, které generují optimalizovaný CSS.

```bash
# Instalace
npm install

# Vývoj – sleduje soubory a regeneruje CSS
npm run dev

# Build – produkční minifikovaný CSS
npm run build
```

HTML pak odkazuje na build:
```html
<link rel="stylesheet" href="dist/output.css">
```

**Výhody:** optimalizovaný CSS (jen to co používáte), nejlepší práce s projektem.
**Nevýhody:** složitější setup, ale stojí to za to.

**Kdy použít?** Profesionální projekty, týmová práce, produkce.

### 3) Tailwind CLI (bez npm)

Stahněte si Tailwind CLI přímo:

```bash
# Na Windows (PowerShell)
Invoke-WebRequest -Uri "https://github.com/tailwindlabs/tailwindcss/releases/download/v3.x.x/tailwindcss-windows-x64.exe" -OutFile tailwindcss.exe

# Pak spusťte
.\tailwindcss -i input.css -o output.css --watch
```

**Kdy použít?** Když nechcete npm/Node.js.

---

## Jak otevřít stránky

Po spuštění buildu otevřete v prohlížeči některý z těchto souborů:

- `lekce-1-magazin/index.html`
- `lekce-2-fotogalerie/index.html`
- `lekce-3-formular/index.html`
- `lekce-4-pokrocile/index.html`

## Co se studenti naučí

1. **Responzivní IT magazín** – práce s layoutem (`grid`, `container`, `col-span`), kartami a sidebar strukturou.
2. **Školní fotogalerie** – hero s overlay, responsivní galerie, `group-hover` efekty a práce s poměrem stran.
3. **Registrační formulář** – přístupné formuláře, `label`, `fieldset`, fokus a ukázky validního/chybového stavu.
4. **Pokročilá landing page** – dark vizuál, gradienty, glassmorphism, CTA prvky a opakovatelné komponenty.

---

## Detailní README ke každé lekci

Každá lekce má vlastní **README.md** s vysvětlením Tailwind tříd, příklady a cvičeními:

- [Lekce 1 – IT magazín](lekce-1-magazin/README.md) – grid, container, shadow, hover efekty
- [Lekce 2 – Fotogalerie](lekce-2-fotogalerie/README.md) – overlay, group-hover, aspect ratio
- [Lekce 3 – Formulář](lekce-3-formular/README.md) – form layout, focus stav, accessibility
- [Lekce 4 – Landing page](lekce-4-pokrocile/README.md) – dark mode, gradienty, glassmorphism

**Doporučuji:** otevřít si HTML v prohlížeči a čtením README pochopit, jak se CSS třídy používají.

---

## Užitečné odkazy a zdroje

### Oficiální dokumentace

- **[Tailwind CSS Dokumentace](https://tailwindcss.com/docs)** – kompletní reference všech tříd
- **[Tailwind CSS Playground](https://play.tailwindcss.com)** – testujte kód přímo v prohlížeči
- **[Tailwind UI](https://tailwindui.com)** – připravené komponenty (placené, ale osvědčené)

### Editory a rozšíření

- **[Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)** – autocomplete v VS Code
- **[Prettier plugin](https://github.com/tailwindlabs/prettier-plugin-tailwindcss)** – automatické formátování tříd

### Nástroje

- **[Tailwind CSS Cheatsheet](https://nerdcave.com/tailwind-cheat-sheet)** – rychlá reference
- **[uicolors.app](https://uicolors.app)** – konvertor barev do Tailwind palety
- **[Tailwind Shape Generator](https://www.tailwindshapes.com)** – generátor tvarů a gradientů

### Komunita a inspirace

- **[Tailwind CSS GitHub](https://github.com/tailwindlabs/tailwindcss)** – zdrojový kód, issues
- **[Tailwind CSS Discord](https://discord.gg/7NF8agS)** – chat komunity pro otázky
- **[Dribbble – Tailwind CSS](https://dribbble.com/tags/tailwind_css)** – designy inspirované Tailwindem

### Teoretické zdroje

- **[MDN – CSS specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity)** – pochopení CSS pořadí
- **[CSS-Tricks – Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)** – flexbox tutoriál
- **[CSS-Tricks – CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)** – grid tutoriál

### Začátečníci – začněte tady

1. Projděte všechny 4 lekce v tomto projektu.
2. Otevřete si [Tailwind CSS Playground](https://play.tailwindcss.com) a zkoušejte.
3. Studujte [dokumentaci](https://tailwindcss.com/docs) ke třídám, které vidíte.
4. Vytvořte si vlastní stránku – například portfolio nebo blok produktů.

---

## Tipy a triky

### 1) Mobile-first přístup

Vždy začněte stylem pro mobil, pak přidávejte breakpointy:

```html
<!-- Špatně: nejdřív psát desktop, pak mobile -->
<div class="hidden lg:block">

<!-- Správně: vše je vidět na mobilu, na desktopu se změní -->
<div class="lg:hidden">
```

### 2) Barvy a konsistence

Vždy používejte paletu z `tailwind.config.js`. Nemixujte random barvy:

```html
<!-- Dobré: používáte konsistentní barvy -->
<button class="bg-blue-600 hover:bg-blue-500">Tlačítko</button>

<!-- Špatné: kopírování barev -->
<button style="background-color: rgb(100,150,200)">Tlačítko</button>
```

### 3) Opakovatelné komponenty

Až vytvoříte web s Tailwindem, vytvářejte si vlastní komponenty HTML (např. `card.html`), aby vám třídy neunikaly.

### 4) Responsivní obrázky

Obrázky nesmí přetékat:

```html
<!-- Správně: obrázek se přizpůsobí šířce rodiče -->
<img src="..." alt="..." class="w-full h-auto object-cover">
```

---

## Struktura projektu

```
tailwind-4-lekce/
├── README.md                    ← Tento soubor
├── package.json                 ← npm konfigurace
├── input.css                    ← Vstupní CSS (kde je @import tailwindcss)
├── tailwind.config.js           ← Konfigurace Tailwindu
├── dist/
│   └── output.css               ← Vygenerovaný CSS (po npm run build)
├── assets/
│   ├── images/                  ← Fotografie pro lekce
│   └── icons/                   ← Místo pro ikony
└── lekce-*/
    ├── index.html               ← HTML každé lekce
    └── README.md                ← Vysvětlení Tailwind tříd pro tuto lekci
```

---

## Rychlý start

1. **Nainstalujte závislosti:** `npm install`
2. **Spusťte dev režim:** `npm run dev` (CSS se regeneruje při změnách)
3. **Otevřete HTML v prohlížeči:** např. `lekce-1-magazin/index.html`
4. **Přečtěte si README** pro danou lekci a experimentujte!

Hodně štěstí s učením! 🚀
