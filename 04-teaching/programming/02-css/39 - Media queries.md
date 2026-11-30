# Media queries — to'liq qo'llanma

## Mundarija

- [[#1. Media queries nima va nega kerak]]
- [[#2. Sintaksis]]
- [[#3. Media turlari va xususiyatlari]]
- [[#4. Breakpointlar]]
- [[#5. Mobile-first va desktop-first]]
- [[#6. Logik operatorlar]]
- [[#7. HTML'da media queries]]
- [[#8. Amaliy misollar]]
- [[#9. Xulosa: tezkor shpargalka]]
- [[#10. Amaliy mashqlar]]
- [[#11. Tipik xatolar]]

---

## 1. Media queries nima va nega kerak

Bitta sayt telefon, planshet va kompyuter ekranlarida to'g'ri ko'rinishi kerak. Media query CSS'ga shart qo'yadi: "agar ekran shu o'lchamda bo'lsa, shu qoidalarni qo'lla".

```css
/* Oddiy qoida: har doim qo'llanadi */
.header {
  padding: 16px;
}

/* Shartli qoida: faqat 768px va undan keng ekranda */
@media (min-width: 768px) {
  .header {
    padding: 32px;
  }
}
```

> [!tip] Eslab qoling Media query — bu CSS'dagi `if` shartiga o'xshaydi. Shart to'g'ri bo'lsa, ichidagi qoidalar ishlaydi.

---

## 2. Sintaksis

```css
@media media-turi and (xususiyat: qiymat) {
  /* qoidalar */
}
```

|Qism|Vazifasi|
|---|---|
|`@media`|Media query boshlanishi|
|`media-turi`|`screen`, `print` va h.k. (ixtiyoriy)|
|`and`|Shartlarni birlashtiradi|
|`(xususiyat: qiymat)`|Tekshiriladigan shart, masalan `(min-width: 768px)`|

```css
/* Faqat ekran uchun, kengligi 600px dan katta bo'lsa */
@media screen and (min-width: 600px) {
  body {
    font-size: 18px;
  }
}
```

---

## 3. Media turlari va xususiyatlari

### Media turlari

|Tur|Ma'nosi|
|---|---|
|`all` (default)|Hamma qurilma|
|`screen`|Kompyuter, telefon, planshet ekrani|
|`print`|Chop etish|

```css
@media print {
  nav, footer, .ads {
    display: none;
  }
}
```

### Eng ko'p ishlatiladigan xususiyatlar

|Xususiyat|Ma'nosi|
|---|---|
|`width` / `height`|Viewport o'lchami|
|`min-width` / `max-width`|Minimal yoki maksimal kenglik|
|`min-height` / `max-height`|Minimal yoki maksimal balandlik|
|`orientation`|`portrait` (vertikal) yoki `landscape` (gorizontal)|
|`prefers-color-scheme`|`light` yoki `dark` (foydalanuvchi tizim sozlamasi)|
|`prefers-reduced-motion`|Animatsiyani kamaytirish istagi|
|`hover`|Qurilma hover qila oladimi (`hover`, `none`)|
|`pointer`|Asosiy ko'rsatkich turi (`fine` — sichqoncha, `coarse` — barmoq)|

```css
/* Tungi rejim */
@media (prefers-color-scheme: dark) {
  body {
    background: #111;
    color: #eee;
  }
}

/* Animatsiyasiz rejim */
@media (prefers-reduced-motion: reduce) {
  * {
    animation: none !important;
    transition: none !important;
  }
}
```

> [!note] Eslatma `width` o'rniga `min-width` va `max-width` ko'proq ishlatiladi, chunki ular "dan katta" va "dan kichik" shartlarini aniq ifodalaydi.

---

## 4. Breakpointlar

Breakpoint — dizayn o'zgaradigan ekran kengligi nuqtasi. Aniq qurilmalarga emas, balki **kontentning buzilish nuqtasiga** qarab tanlang.

|Nom|Kenglik|Odatiy qurilma|
|---|---|---|
|`sm`|640px|Katta telefonlar (gorizontal)|
|`md`|768px|Planshetlar|
|`lg`|1024px|Kichik noutbuklar|
|`xl`|1280px|Kompyuter ekranlari|
|`2xl`|1536px|Katta ekranlar|

```css
:root {
  --bp-sm: 640px;
  --bp-md: 768px;
  --bp-lg: 1024px;
}
```

> [!warning] Eslatma: CSS o'zgaruvchilari media queryda ishlamaydi `var(--bp-md)` media query shartida ishlamaydi. Breakpointni har joyda qattiq yozing: `@media (min-width: 768px)`.

> [!tip] Tavsiya Breakpointlarni kamroq saqlang (3–4 ta yetarli). Har bir yangi breakpoint kodni murakkablashtiradi.

---

## 5. Mobile-first va desktop-first

### Mobile-first (tavsiya etiladi)

Avval telefon uchun asosiy stil yoziladi, keyin `min-width` bilan kattaroq ekranlar uchun qo'shiladi.

```css
/* Asos: telefon */
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

/* Planshet va undan katta */
@media (min-width: 768px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Kompyuter */
@media (min-width: 1024px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

### Desktop-first

Avval katta ekran uchun yoziladi, keyin `max-width` bilan kichraytiriladi.

```css
.grid {
  grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 1023px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 767px) {
  .grid {
    grid-template-columns: 1fr;
  }
}
```

> [!note] Qaysi birini tanlash kerak? Mobile-first kodni toza va kengayishga qulay qiladi. Telefondan foydalanuvchilar soni ko'p bo'lgan loyihalarda ayniqsa foydali. Desktop-first esa eski loyihalarda uchrashi mumkin.

---

## 6. Logik operatorlar

### `and` — ikkala shart ham to'g'ri bo'lishi kerak

```css
@media (min-width: 768px) and (max-width: 1023px) {
  /* faqat planshet o'lchamida */
}
```

### Vergul (`,`) — yoki (OR) vazifasini bajaradi

```css
@media print, (max-width: 480px) {
  /* chop etish yoki juda kichik ekran */
}
```

### `not` — inkor

```css
@media not all and (min-width: 768px) {
  /* 768px dan kichik ekranlar */
}
```

> [!warning] Diqqat `not` butun shartga ta'sir qiladi. `not all and (...)` ko'pincha kutilmagan natija beradi, shuning uchun uni ishlatishdan oldin sinab ko'ring.

### `only` — eski brauzerlar uchun

```css
@media only screen and (min-width: 768px) {
  /* eski brauzerlar bu qoidani o'qimaydi */
}
```

---

## 7. HTML'da media queries

### Viewport meta tegi

Mobil qurilmalarda media queries to'g'ri ishlashi uchun `<head>` ichida bu teg bo'lishi shart:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

> [!bug] Bu tegsiz telefonda sayt kichraytirilgan ko'rinadi Brauzer sahifani "desktop" kengligida render qiladi va media queries noto'g'ri ishlaydi.

### `<link>` ichida media

Stillarni alohida fayllarga ajratib, media atributi bilan yuklash mumkin:

```html
<link rel="stylesheet" href="style.css">
<link rel="stylesheet" href="print.css" media="print">
<link rel="stylesheet" href="wide.css" media="(min-width: 1024px)">
```

> [!note] Eslatma Bu usul kamdan-kam ishlatiladi. Ko'p hollarda bitta CSS faylda `@media` yozish yetarli va tezroq.

---

## 8. Amaliy misollar

### Navigatsiya: telefonda burger, kompyuterda oddiy menyu

```css
.menu-toggle {
  display: block;
}

.nav-links {
  display: none;
}

@media (min-width: 768px) {
  .menu-toggle {
    display: none;
  }

  .nav-links {
    display: flex;
    gap: 24px;
  }
}
```

### Matn o'lchamini sozlash

```css
h1 {
  font-size: 28px;
}

@media (min-width: 768px) {
  h1 {
    font-size: 40px;
  }
}

@media (min-width: 1024px) {
  h1 {
    font-size: 56px;
  }
}
```

### Sidebar: telefonda pastda, kompyuterda yonida

```css
.layout {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

@media (min-width: 1024px) {
  .layout {
    flex-direction: row;
  }

  .sidebar {
    flex: 0 0 260px;
  }

  .content {
    flex: 1;
  }
}
```

> [!example] Flexbox bilan bog'liqlik Bu misol [[Flexbox — to'liq qo'llanma|Flexbox]] mavzusidagi `flex-direction` va `flex` xususiyatlarini media query bilan birlashtiradi.

---

## 9. Xulosa: tezkor shpargalka

```css
/* Mobile-first asos */
.element { /* telefon uchun */ }

@media (min-width: 640px)  { .element { /* sm */ } }
@media (min-width: 768px)  { .element { /* md */ } }
@media (min-width: 1024px) { .element { /* lg */ } }
@media (min-width: 1280px) { .element { /* xl */ } }

/* Qo'shimcha xususiyatlar */
@media (orientation: landscape) { }
@media (prefers-color-scheme: dark) { }
@media (prefers-reduced-motion: reduce) { }
@media (hover: hover) and (pointer: fine) { }
@media print { }
```

|Maqsad|Yozilishi|
|---|---|
|Kattaroq ekran uchun|`@media (min-width: ...)`|
|Kichikroq ekran uchun|`@media (max-width: ...)`|
|Oraliq o'lcham|`@media (min-width: ...) and (max-width: ...)`|
|Tungi rejim|`@media (prefers-color-scheme: dark)`|
|Chop etish|`@media print`|
|Gorizontal holat|`@media (orientation: landscape)`|

---

## 10. Amaliy mashqlar

- [ ] Sahifani telefonda bir ustunli, planshetda ikki ustunli, kompyuterda uch ustunli qiling.
- [ ] `<meta name="viewport">` tegini qo'shing va uni olib tashlab, farqni brauzer DevTools'da kuzating.
- [ ] Navigatsiyani telefonda burger menyu, kompyuterda oddiy gorizontal menyu qiling.
- [ ] `prefers-color-scheme: dark` bilan sahifaga tungi rejim qo'shing.
- [ ] Sahifani `print` uchun tayyorlang: navigatsiya va reklamalarni yashiring.
- [ ] Bitta sarlavha uchun uchta breakpointda `font-size` ni o'zgartiring.
- [ ] DevTools'da Responsive rejimda 320px, 768px, 1024px kengliklarini sinab ko'ring.

---

## 11. Tipik xatolar

> [!bug] Telefonda sayt kichik ko'rinadi Sabab: `<meta name="viewport">` yozilmagan.

> [!bug] Media query ishlamayapti Sabablar: qavs yoki ikki nuqta xatosi (`(min-width 768px)` — `:` yo'q), yoki `@media` ichidagi qoida noto'g'ri selektor yozilgan.

> [!bug] CSS o'zgaruvchi breakpointda ishlamaydi Sabab: `var()` media query shartida ishlamaydi. Qiymatni to'g'ridan-to'g'ri yozing.

> [!bug] Kod juda uzun va takrorlanadi Sabab: desktop-first va `max-width` aralash ishlatilgan. Mobile-first yondashuvga o'ting va breakpointlarni kamaytiring.

> [!bug] `min-width` va `max-width` tartibi chalkashadi Sabab: `min-width` pastdan yuqoriga, `max-width` yuqoridan pastga ishlaydi. Qaysi yondashuvni tanlaganingizga qarab bir xil yozuvni ishlating.

> [!bug] Breakpointlar bir-biriga to'g'ri kelmaydi Sabab: bir xil kenglik ikki marta yozilgan yoki oraliqlar yo'qolgan. Breakpointlar jadvalini bir joyda saqlang.

---

## Bog'liq yozmalar

- [[Flexbox — to'liq qo'llanma]] — responsive layoutning asosiy vositasi
- [[CSS Grid]] — ikki o'lchamli layout
- [[Responsive dizayn]] — umumiy yondashuv
- [[Box model]] — o'lchamlar va bo'shliqlar
- [[Mini loyiha: Landing page]]

#css #responsive #media-queries #frontend

## Related Notes
- [[04-teaching/programming/02-css/00 - Index]]
- [[38 - Responsive web design]]
- [[40 - Breakpoints]]
