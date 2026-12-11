# CSS Grid

> [!summary] Qisqacha CSS Grid — bu **ikki o'lchamli** layout tizimi: bir vaqtning o'zida ham **qatorlarni**, ham **ustunlarni** boshqaradi. Murakkab sahifa tuzilmalari (header, sidebar, kartochkalar to'ri, landing page) uchun eng qulay vosita.

---

## 1. Grid nima va nega kerak

- **Flexbox** — bir o'lchamli (faqat qator _yoki_ faqat ustun).
- **Grid** — ikki o'lchamli (qator _va_ ustun birga).

Qachon Grid, qachon Flexbox:

|Vazifa|Tanlov|
|---|---|
|Navigatsiya menyusi, tugmalar qatori|Flexbox|
|Kartochkalar to'ri (3×3)|Grid|
|Sahifaning umumiy tuzilmasi (header/main/footer)|Grid|
|Element ichidagi markazlashtirish|Flexbox|

> [!tip] Qoida Ikkalasi ham ishlaydi. Odatda: **sahifa skeleti — Grid**, **komponent ichi — Flexbox**.

---

## 2. Asosiy tushuncha: container va items

Grid ikki qismdan iborat:

- **Grid container** — `display: grid` berilgan ota element.
- **Grid items** — containerning to'g'ridan-to'g'ri bolalari.

```html
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```

```css
.container {
  display: grid;
}
```

`display: grid` yozilgach, bolalar avtomatik ravishda grid katakchalariga joylashadi. Lekin hozircha ularni hech narsa bo'lingan joyga qo'ymagan — ustun va qator aniqlanmagan.

---

## 3. Ustun va qatorlarni aniqlash

### `grid-template-columns`

```css
.container {
  display: grid;
  grid-template-columns: 200px 200px 200px; /* 3 ta ustun, har biri 200px */
}
```

### `fr` birligi

`fr` — "fraksiya" (bo'sh joydan ulush). Qolgan joyni proporsional bo'lib beradi.

```css
.container {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr; /* o'rtasi ikki baravar keng */
}
```

### `repeat()` funksiyasi

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 ta teng ustun */
}
```

### `grid-template-rows`

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: 100px auto 100px; /* header, asosiy qism, footer */
}
```

> [!note] `auto` `auto` qatorga/ustunga ichidagi kontentga qarab balandlik/kenglik beradi.

---

## 4. Oraliq masofa: `gap`

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;          /* qator va ustunlar orasi */
  /* yoki alohida: */
  /* row-gap: 24px; */
  /* column-gap: 8px; */
}
```

> [!tip] Eslatma Eski yozuvlarda `grid-gap` uchraydi. Hozir to'g'risi — `gap`.

---

## 5. Elementlarni joylashtirish

### Ustun va qator bo'yicha joylashuv

Grid chiziqlari 1 dan boshlanadi:

```css
.header {
  grid-column: 1 / 4;  /* 1-chiziqdan 4-chiziqgacha, ya'ni 3 ta ustun */
  grid-row: 1;         /* 1-qator */
}

.sidebar {
  grid-column: 1;      /* faqat 1-ustun */
  grid-row: 2 / 4;     /* 2- va 3-qatorlarni egallaydi */
}
```

### `span` — necha katakchani egallashi

```css
.card-wide {
  grid-column: span 2; /* 2 ta ustunni egallaydi */
}
```

> [!warning] Chiziq va katakcha farqi `1 / 4` — **chiziqlar** oralig'i (3 ta katak). `span 3` — **3 ta katak**. Adashib qolish keng tarqalgan xato.

---

## 6. `grid-template-areas` — nomlangan joylar

Eng o'qiladigan usul, sahifa maketini "chizib" ko'rsatadi:

```html
<div class="page">
  <header class="header">Header</header>
  <aside class="sidebar">Sidebar</aside>
  <main class="main">Main</main>
  <footer class="footer">Footer</footer>
</div>
```

```css
.page {
  display: grid;
  grid-template-columns: 220px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header  header"
    "sidebar main"
    "footer  footer";
  min-height: 100vh;
  gap: 12px;
}

.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main    { grid-area: main; }
.footer  { grid-area: footer; }
```

> [!tip] Qoida Har bir `"..."` qator — bitta grid qatori. Bir xil nom bir necha katakchani egallasa, u shu hududni hosil qiladi.

---

## 7. Tekkizlash

### Katakcha ichida

```css
.container {
  display: grid;
  align-items: center;     /* vertikal (blok o'qi) */
  justify-items: center;   /* gorizontal (qator o'qi) */
}
```

Qisqa yozuv: `place-items: center;` — ikkalasini birdan.

### Butun grid to'g'risida

```css
.container {
  display: grid;
  justify-content: center; /* grid blokining o'zi */
  align-content: start;
}
```

---

## 8. Moslashuvchan kartochkalar: `auto-fit` va `minmax()`

Media query yozmasdan, ekranga qarab ustunlar sonini o'zgartirish:

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}
```

Ma'nosi: har bir ustun **kamida 240px**, **ko'pi bilan 1 ulush**. Ekran torayganda ustunlar avtomatik kamayadi.

> [!note] `auto-fit` va `auto-fill` `auto-fit` — bo'sh ustunlarni yo'q qilib, mavjud elementlarni kengaytiradi. `auto-fill` — bo'sh ustunlarni saqlab qoladi. Ko'pincha `auto-fit` kerak bo'ladi.

---

## 9. Implicit grid: avtomatik qatorlar

Agar elementlar belgilangan qatorlardan ko'p bo'lsa, brauzer yangi qatorlarni o'zi yaratadi (implicit grid). Ularning balandligini quyidagicha boshqarish mumkin:

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 200px; /* har bir yangi qator 200px */
}
```

---

## 10. Umumiy xatolar

1. **`display: grid`ni containerga emas, itemga berish.** Grid faqat ota elementga qo'llanadi.
2. **Chiziq va span'ni aralashtirish.** `grid-column: 2` — bitta chiziq; `grid-column: span 2` — ikki katak.
3. **`grid-template-areas`da nomlar to'g'ri kelmasligi.** Har bir qator bir xil ustun sonida bo'lishi kerak, aks holda layout buziladi.
4. **Ustun kengligini `px` bilan qat'iy belgilab, mobil ekranni unutish.** Iloji bo'lsa `fr` va `minmax()` ishlating.
5. **`gap` o'rniga margin bilan ishlash.** `gap` toza va oson boshqariladi.

---

## 11. Amaliy mashq: landing page maketi

Quyidagi tuzilmani Grid bilan yasang:

- Yuqorida **header** (to'liq kenglik)
- Chapda **sidebar** (220px), o'ngda **main**
- Pastda **footer** (to'liq kenglik)
- Main ichida 3 ta kartochka, ekran torayganda 1 ta ustunga o'tsin

**Maslahat:** avval `grid-template-areas` bilan skeletni chizing, keyin `gap` va kartochkalar uchun `auto-fit` qo'shing.

**Tekshiruv savollari:**

- [ ] Container `display: grid` oldi?
- [ ] Har bir bolaga `grid-area` yoki `grid-column`/`grid-row` berildimi?
- [ ] Kartochkalar kichik ekranda ham buzilmayaptimi?
- [ ] Devtools'da _Grid_ belgisini bosib, chiziqlarni ko'rdingizmi?

---

## Qisqa xulosa

```css
.container {
  display: grid;                                   /* 1. grid yoqish */
  grid-template-columns: repeat(3, 1fr);           /* 2. ustunlar */
  grid-template-rows: auto;                        /* 3. qatorlar */
  gap: 16px;                                       /* 4. oraliq */
  place-items: center;                             /* 5. hizalash */
}

.item {
  grid-column: span 2;                             /* 6. joylashuv */
}
```

---

## Bog'liq yozuvlar

- [[flexbox]] — bir o'lchamli layout
- [[responsiv-dizayn]] — media query va moslashuvchanlik
- [[css-asoslari]] — selectorlar va box model
- [[css-moc]] — CSS bo'yicha barcha yozuvlar

#css #grid #module-1

## Related Notes
- [[04-teaching/programming/02-css/00 - Index]]
- [[59 - Flexbox yordamida loyihani yaxshilash]]
- [[61 - Best practices]]
