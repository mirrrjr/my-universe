# Flexbox — to'liq qo'llanma
## Mundarija

- [[#1. Flexbox asoslari va atamalar]]
- [[#2. Flex direction, wrap va justify-content]]
- [[#3. Flex align-items va align-content]]
- [[#4. Flex order, grow va shrink]]
- [[#5. Flex basis va align-self]]
- [[#6. Xulosa: tezkor shpargalka]]
- [[#7. Amaliy mashqlar]]
- [[#8. Tipik xatolar]]

---

## 1. Fl
++exbox asoslari va atamalar

Flexbox ishga tushishi uchun ota elementga `display: flex` yoziladi. Shundan keyin uning bevosita farzandlari **flex elementlarga** aylanadi.

```css
.container {
  display: flex;
}
```

### Asosiy atamalar

|Atama|Ma'nosi|
|---|---|
|**Flex container**|`display: flex` berilgan ota element|
|**Flex item**|Flex container ichidagi bevosita bolalar|
|**Main axis** (asosiy o'q)|`flex-direction` ga qarab yo'nalish. Default: gorizontal (chapdan o'ngga)|
|**Cross axis** (ko'ndalang o'q)|Asosiy o'qqa perpendikulyar yo'nalish. Default: vertikal|
|**Main size**|Asosiy o'q bo'yicha element o'lchami (default: width)|
|**Cross size**|Ko'ndalang o'q bo'yicha element o'lchami (default: height)|

> [!tip] Eslab qoling Flexboxda "gorizontal" va "vertikal" so'zlari o'rniga **main** va **cross** ishlatiladi. `flex-direction` o'zgarganda asosiy o'q ham o'zgaradi.

```html
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```

---

## 2. Flex direction, wrap va justify-content

### flex-direction — elementlar yo'nalishi

|Qiymat|Natija|
|---|---|
|`row` (default)|Chapdan o'ngga|
|`row-reverse`|O'ngdan chapga|
|`column`|Yuqoridan pastga|
|`column-reverse`|Pastdan yuqoriga|

```css
.container {
  display: flex;
  flex-direction: column;
}
```

### flex-wrap — qatorga o'tkazish

Default holatda elementlar bitta qatorda qoladi va torayib ketishi mumkin. `flex-wrap` ularni yangi qatorga o'tkazadi.

|Qiymat|Natija|
|---|---|
|`nowrap` (default)|Bitta qator, elementlar siqiladi|
|`wrap`|Yetmasa, keyingi qatorga o'tadi|
|`wrap-reverse`|Keyingi qator yuqoriga qo'shiladi|

### flex-flow — qisqa yozuv

```css
.container {
  flex-flow: row wrap; /* flex-direction + flex-wrap */
}
```

### justify-content — asosiy o'q bo'ylab joylashuv

Bo'sh joy qanday taqsimlanishini belgilaydi.

|Qiymat|Natija|
|---|---|
|`flex-start` (default)|Boshiga yig'iladi|
|`flex-end`|Oxiriga yig'iladi|
|`center`|Markazga|
|`space-between`|Birinchi va oxirgisi chetda, orasi teng|
|`space-around`|Har element atrofida teng bo'shliq (chetda yarim)|
|`space-evenly`|Hamma bo'shliq teng (chetlar ham)|

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

> [!example] Misol: navigatsiya paneli Logo chapda, menyu o'ngda bo'lishi uchun `justify-content: space-between` yetarli.

---

## 3. Flex align-items va align-content

### align-items — ko'ndalang o'q bo'ylab (bitta qator ichida)

|Qiymat|Natija|
|---|---|
|`stretch` (default)|Balandlikni konteynerga cho'zadi|
|`flex-start`|Yuqoriga|
|`flex-end`|Pastga|
|`center`|Markazga|
|`baseline`|Matn asosi bo'ylab tekislaydi|

```css
.container {
  display: flex;
  height: 200px;
  align-items: center; /* vertikal markaz */
}
```

### align-content — ko'p qatorli konteyner

`align-content` **faqat** bir nechta qator bo'lganda (`flex-wrap: wrap`) ishlaydi. U qatorlarning o'zini ko'ndalang o'q bo'ylab joylashtiradi.

|Qiymat|Natija|
|---|---|
|`stretch` (default)|Qatorlar bo'sh joyni to'ldiradi|
|`flex-start` / `flex-end` / `center`|Qatorlar guruhi chetga yoki markazga|
|`space-between` / `space-around` / `space-evenly`|Qatorlar orasi taqsimlanadi|

> [!warning] Farqi `align-items` — elementni **qator ichida** joylashtiradi. `align-content` — **qatorlar guruhini** konteyner ichida joylashtiradi. `align-content` bitta qatorda sezilarli ta'sir qilmaydi.

---

## 4. Flex order, grow va shrink

### order — tartib

Elementlarning HTML'dagi tartibini o'zgartirmasdan, ko'rinish tartibini boshqaradi. Default: `0`. Kichikroq son oldinroq chiqadi. Manfiy qiymat ham ishlaydi.

```css
.first  { order: 2; }
.second { order: 1; }
.third  { order: -1; } /* eng birinchi */
```

> [!note] Eslatma `order` faqat vizual tartibni o'zgartiradi. Klaviatura bilan (Tab) yo'nalish va screen reader HTML tartibiga amal qiladi. Shu sababli muhim kontentni `order` bilan ko'chirishdan saqlaning.

### flex-grow — bo'sh joyni egallash

Qo'shimcha bo'sh joy bor bo'lsa, element qancha kengayishini belgilaydi. Default: `0` (kengaymaydi).

```css
.sidebar { flex-grow: 0; }
.content { flex-grow: 1; } /* qolgan joyni hammasini oladi */
```

Agar ikki element `flex-grow: 1` bo'lsa, bo'sh joy teng bo'linadi. `flex-grow: 2` bo'lgan element esa `1` bo'lgan elementdan ikki baravar ko'proq joy oladi.

### flex-shrink — torayish

Joy yetmasa, element qancha torayishini belgilaydi. Default: `1` (torayadi).

```css
.logo { flex-shrink: 0; } /* hech qachon toraymasin */
```

---

## 5. Flex basis va align-self

### flex-basis — boshlang'ich o'lcham

Elementning bo'sh joy taqsimlanishidan oldingi asosiy o'lchami. Default: `auto` (ya'ni `width` yoki content o'lchami).

```css
.card {
  flex-basis: 300px;
}
```

### flex — qisqa yozuv

`flex` uch xususiyatni birlashtiradi: `flex-grow`, `flex-shrink`, `flex-basis`.

```css
.item {
  flex: 1 1 300px; /* grow shrink basis */
}

.item-auto { flex: 1; }      /* 1 1 0%  */
.item-none { flex: none; }   /* 0 0 auto */
```

> [!tip] Tavsiya Amalda `flex: 1` yoki `flex: 0 0 200px` kabi qisqa yozuvlardan foydalaning. Qiymatlarni alohida yozish esa tushunishni osonlashtiradi.

### align-self — bitta elementni alohida tekislash

`align-items` barcha elementlarga ta'sir qiladi. `align-self` esa **bitta** elementni boshqa tekislaydi.

```css
.container {
  display: flex;
  align-items: flex-start;
}

.special-item {
  align-self: flex-end; /* faqat shu element pastda */
}
```

---

## 6. Xulosa: tezkor shpargalka

```css
.container {
  display: flex;                 /* flex container */
  flex-direction: row;           /* row | row-reverse | column | column-reverse */
  flex-wrap: wrap;               /* nowrap | wrap | wrap-reverse */
  justify-content: center;       /* asosiy o'q bo'ylab */
  align-items: center;           /* ko'ndalang o'q, bitta qator */
  align-content: center;         /* ko'ndalang o'q, ko'p qator */
  gap: 16px;                     /* elementlar orasidagi bo'shliq */
}

.item {
  order: 0;                      /* tartib */
  flex-grow: 0;                  /* kengayish */
  flex-shrink: 1;                /* torayish */
  flex-basis: auto;              /* boshlang'ich o'lcham */
  align-self: auto;              /* alohida tekislash */
}
```

|Maqsad|Qaysi xususiyat|
|---|---|
|Elementlarni yo'nalishini o'zgartirish|`flex-direction`|
|Qatorga o'tkazish|`flex-wrap`|
|Asosiy o'q bo'ylab markazlash|`justify-content`|
|Ko'ndalang o'q bo'ylab markazlash|`align-items`|
|Ko'p qatorlarni joylashtirish|`align-content`|
|Tartibni o'zgartirish|`order`|
|Qolgan joyni egallash|`flex-grow`|
|Torayishni cheklash|`flex-shrink`|
|Boshlang'ich o'lcham|`flex-basis`|
|Bitta elementni tekislash|`align-self`|

---

## 7. Amaliy mashqlar

- [ ] Uchta kartochkani bir qatorda, orasi teng bo'lib joylashtiring (`justify-content: space-between`).
- [ ] Konteynerni ekran o'rtasiga vertikal va gorizontal markazlang.
- [ ] 10 ta elementni `flex-wrap: wrap` bilan yozing va torroq ekranda ko'rinishini kuzating.
- [ ] Sidebar (250px, `flex-shrink: 0`) va asosiy kontent (`flex-grow: 1`) layoutini yasang.
- [ ] `order` yordamida mobil versiyada sarlavhani birinchi qilib ko'rsating.
- [ ] Bitta elementni `align-self: flex-end` bilan qatordan ajratib ko'ring.
- [ ] Shu mashqlarni [[#8. Tipik xatolar|tipik xatolar]] bo'limidagi tekshiruvlar bilan solishtiring.

---

## 8. Tipik xatolar

> [!bug] `align-content` ishlamayapti Sabab: `flex-wrap: wrap` yozilmagan. `align-content` faqat ko'p qatorli konteynerda ta'sir qiladi.

> [!bug] `justify-content` vertikal ishlamayapti Sabab: `flex-direction: column` bo'lsa, `justify-content` **vertikal** (asosiy o'q), `align-items` esa **gorizontal** bo'ladi. O'qlar almashadi.

> [!bug] Element torayib ketyapti Sabab: `flex-shrink: 1` default. Muhim elementga `flex-shrink: 0` bering yoki `min-width` belgilang.

> [!bug] `flex-grow` ishlamayapti Sabab: elementda `width` belgilangan yoki bo'sh joy yo'q. `flex-grow` faqat qo'shimcha joy bo'lganda ta'sir qiladi.

> [!bug] Element `order` bilan siljidi, lekin Tab tartibi boshqacha Bu kutilgan xulq. `order` vizual tartibni o'zgartiradi, HTML tartibini emas. Yuqoridagi eslatmaga qarang.

---

## Bog'liq yozmalar

- [[CSS Grid]] — ikki o'lchamli layout uchun
- [[Box model]] — `padding`, `margin` va o'lchamlar
- [[Responsive dizayn]] — `flex-wrap` va media queries bilan
- [[Mini loyiha: Landing page]]

#css #flexbox #frontend

## Related Notes
- [[04-teaching/programming/02-css/00 - Index]]
- [[53 - CSS advanced yordamida loyihani yaxshilash]]
- [[55 - Flex direction, wrap and justify content]]
