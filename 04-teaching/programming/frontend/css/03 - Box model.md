# Box model (quti modeli)

> [!abstract] Asosiy g'oya Brauzerda har bir HTML element aslida to'rtburchak "quti"dir. Bu quti kenglik, balandlik va tashqi/ichki bo'shliqlarni qanday hisoblashni belgilaydi. Layout'ni tushunish uchun avval shu qutini tushunish kerak.

## 1. Qatlamlar

```
┌──────────────────── margin ────────────────────┐
│   ┌──────────────── border ─────────────────┐  │
│   │   ┌─────────── padding ───────────┐     │  │
│   │   │                               │     │  │
│   │   │            content            │     │  │
│   │   │                               │     │  │
│   │   └───────────────────────────────┘     │  │
│   └─────────────────────────────────────────┘  │
└────────────────────────────────────────────────┘
```

Tashqaridan ichkariga qarab to'rt qatlam:

|Qatlam|Vazifasi|Fon rangi ko'rinadimi?|
|---|---|---|
|**content**|Matn, rasm, boshqa elementlar|—|
|**padding**|Content va border orasidagi ichki bo'shliq|Ha, fon padding ostiga ham yoyiladi|
|**border**|Elementning chegarasi|Ha|
|**margin**|Element va uning atrofidagi boshqa elementlar orasidagi tashqi masofa|Yo'q, margin shaffof|

## 2. Har bir qatlam bilan ishlash

### Content

Kontent o'lchami `width` va `height` bilan belgilanadi:

```css
.box {
  width: 300px;
  height: 200px;
}
```

### Padding

Ichki bo'shliq. Qisqa yozuv (shorthand) soat yo'nalishi bo'yicha ishlaydi: yuqori, o'ng, pastki, chap.

```css
.card {
  padding: 16px;             /* hammasi uchun */
  padding: 12px 24px;        /* yuqori-pastki | chap-o'ng */
  padding: 8px 16px 24px;    /* yuqori | chap-o'ng | pastki */
  padding: 8px 16px 24px 4px;/* yuqori | o'ng | pastki | chap */
  padding-top: 8px;          /* faqat bitta tomon */
}
```

### Border

```css
.card {
  border: 1px solid #ccc;    /* qalinlik, uslub, rang */
  border-radius: 8px;        /* burchaklarni yumaloqlash */
}
```

### Margin

Tashqi masofa. Vertikal margin'lar ba'zan birlashadi (pastda, 5-bo'limda).

```css
.card {
  margin: 20px;              /* hammasi uchun */
  margin: 0 auto;            /* yuqori-pastki 0, chap-o'ng avtomatik (markazlash) */
  margin-bottom: 32px;       /* faqat pastki tomon */
}
```

## 3. box-sizing: eng muhim sozlama

Standart qiymati `content-box`. Bunda `width` faqat **content**ga tegishli, padding va border esa uning ustiga qo'shiladi. Natijada element kutilganidan kattaroq bo'lib qoladi.

```css
.box {
  width: 300px;
  padding: 20px;
  border: 2px solid #333;
}
/* content-box (standart): umumiy kenglik = 300 + 40 + 4 = 344px */
/* border-box:             umumiy kenglik = 300px */
```

Amalda hamma loyihalarda quyidagi reset qo'yiladi:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

> [!tip] Tavsiya Loyihangizning boshida shu qatorni yozing. Shundan keyin `width` berganda element o'zi berilgan kenglikdan chiqib ketmaydi, layout bashorat qilinadigan bo'ladi.

## 4. display va box model

Element qanday ko'rinishda bo'lishi uni qutini qanday ishlatishiga ta'sir qiladi:

- **`display: block`**: element qatorni to'liq egallaydi. `width`, `height`, `margin` va `padding`ning hammasi ishlaydi.
- **`display: inline`**: element matn ichida qatorga joylashadi. `width` va `height` ishlamaydi, vertikal `margin` ta'sir qilmaydi. Gorizontal padding va margin ishlaydi.
- **`display: inline-block`**: qatorda joylashadi, lekin `width`, `height`, `margin` va `padding`ni to'liq qabul qiladi.

```css
span {
  display: inline-block;
  width: 120px;
  padding: 8px;
}
```

## 5. Margin collapse (margin birlashuvi)

Ikki vertikal qo'shni elementning margin'lari **qo'shilmaydi**, balki birlashadi va natijada faqat kattaroq qiymat qoladi.

```css
p {
  margin: 20px 0;
}
/* Ikki paragraf orasidagi masofa 40px emas, 20px bo'ladi */
```

> [!warning] Diqqat Margin collapse faqat blok elementlar orasida va vertikal yo'nalishda ro'y beradi. `display: flex` yoki `display: grid` konteyner ichidagi elementlarda bu hodisa sodir bo'lmaydi. Padding yoki border qo'yilsa, birlashish to'xtaydi.

## 6. Markazlashtirish

Blok elementni gorizontal markazlash uchun uning kengligi aniq bo'lishi va chap-o'ng margin'lari `auto` bo'lishi kerak:

```css
.container {
  max-width: 960px;
  margin: 0 auto;
  padding: 0 16px;
}
```

## 7. Amaliy misol: karta

```html
<article class="card">
  <h2>Kurs haqida</h2>
  <p>12 oylik FullStack dasturlash kursi.</p>
</article>
```

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

.card {
  width: 320px;
  margin: 24px auto;
  padding: 20px 24px;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  background: #fff;
}

.card h2 {
  margin: 0 0 8px;
}

.card p {
  margin: 0;
  color: #4b5563;
}
```

Bu misolda `box-sizing` qo'yilgani uchun karta aniq 320px kenglikda bo'ladi, padding va border esa ichkarida hisoblanadi.

## 8. DevTools orqali tekshirish

1. Brauzerda sahifani oching va `F12` (yoki `Ctrl+Shift+C`) bosing.
2. Elementni tanlang (kursor ikonasi yoki `Ctrl+Shift+C`).
3. Pastdagi **box model diagrammasi**da har bir qatlamning o'lchamini ko'ring.
4. **Computed** tabida `box-sizing` va yakuniy qiymatlarni tekshiring.

## 9. Mashqlar

1. Ikkita bir xil kvadrat yarating: birinchisi `content-box`, ikkinchisi `border-box` bilan. Ularning kengligini DevTools'da solishtiring.
2. Sahifani markazlashgan 800px kenglikdagi konteyner ichiga joylashtiring va `margin: 0 auto` ishlashini tekshiring.
3. Ikkita paragraf orasidagi masofani margin collapse orqali 20px, keyin padding yordamida 40px qilib ko'ring.
4. Bitta `div`ga padding, border va margin qo'shing va har bir qatlamni DevTools diagrammasida toping.

## 10. Tez eslatma

- Element = content + padding + border + margin.
- Loyiha boshida `box-sizing: border-box` qo'ying.
- `margin: 0 auto` blokni markazlaydi.
- Vertikal margin'lar birlashishi mumkin.
- Layout muammosi bo'lsa, avval DevTools'da box model diagrammasini tekshiring.

## Bog'liq mavzular

- [[CSS selectorlar]]: qutiga uslub qanday beriladi
- [[Flexbox]]: qutilarni bir o'lchamda joylashtirish
- [[Grid]]: qutilarni ikki o'lchamda joylashtirish
- [[Responsiv dizayn]]: turli ekranlarda qutilar o'lchamini moslash