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

# Padding, Border va Margin: Mashq

Rasmlardagi shorthand yozuvlarga asoslangan mashq. Maqsad: qisqa yozuv (shorthand) tartibini tushunish va hisoblashni mashq qilish.

**Eslatma:** Rasmlardagi Border bo'limida 3 va 4-punktlarning izohi "top, bottom, left, right" deb yozilgan, lekin bu yerda `border-left` va `border-top-*` ko'rsatilgan. Izohni "border-left" va "border-top" ga o'zgartirish tavsiya etiladi.

## Boshlang'ich kod

**index.html**

```html
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>Shorthand mashqi</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="box box-a">A</div>
  <div class="box box-b">B</div>
  <div class="box box-c">C</div>
  <div class="box box-d">D</div>
</body>
</html>
```

**style.css**

```css
.box {
  width: 200px;
  background-color: #e0f7fa;
  margin-bottom: 10px;
}
/* Quyidagi topshiriqlarni shu yerda bajaring */
```

## 1-topshiriq: Padding shorthand

Har bir klassga quyidagi padding qiymatlarini bering va natijani oldindan taxmin qiling:

- `.box-a` → `padding: 20px;`
- `.box-b` → `padding: 20px 10px;`
- `.box-c` → `padding: 20px 10px 30px;`
- `.box-d` → `padding: 20px 10px 15px 30px;`

**Savol:** Har bir qiymat qaysi tomonga tegishli? Tartibni yozing (top, right, bottom, left).

## 2-topshiriq: Border

`.box-a` ga `border: 2px solid blue;` bering.

`.box-b` ga quyidagilarni alohida (longhand) yozing:

- `border-width: 5px;`
- `border-style: ridge;`
- `border-color: yellow;`

`.box-c` ga faqat chap tomonga chegara bering: `border-left: 2px solid blue;`

## 3-topshiriq: Margin shorthand

Quyidagi margin qiymatlarini bering:

- `.box-a` → `margin: 20px;`
- `.box-b` → `margin: 20px 10px;`
- `.box-c` → `margin: 20px 10px 30px;`
- `.box-d` → `margin: 0 auto;`

**Savol:** `margin: 0 auto;` nima qiladi va nima uchun bu usul elementni markazga joylashtiradi? (Ishlashi uchun elementga `width` berilgan bo'lishi kerak.)

## 4-topshiriq: Hisoblash

`.box-d` klassiga quyidagilarni bering:

- `width: 200px;`
- `padding: 20px 10px 15px 30px;`
- `border: 2px solid black;`
- `margin: 20px 10px;`

**Savollar:**

1. Quti kontentining kengligi necha piksel? (Brauzerda ko'rinadigan matn maydoni.)
2. Chap va o'ng padding yig'indisi necha piksel?
3. Quti (kontent + padding + border) ning umumiy kengligi necha piksel?
4. Gorizontal bo'yicha quti sahifada jami qancha joy egallaydi (margin bilan birga)?

## Javoblar

**1-topshiriq:**

- `padding: 20px 10px 15px 30px;` → top: 20px, right: 10px, bottom: 15px, left: 30px
- 3 qiymat: top = 20px, left va right = 10px, bottom = 30px
- 2 qiymat: top va bottom = 20px, left va right = 10px

**3-topshiriq:**

- `margin: 0 auto;` ga o'xshash qisqa yozuvda birinchi qiymat top/bottom, ikkinchisi left/right. `auto` esa chap va o'ng margin ni teng qilib, elementni gorizontal markazlashtiradi.

**4-topshiriq** (`box-sizing` default `content-box` deb hisoblanadi):

1. Kontent kengligi: 200px
2. Chap + o'ng padding: 30px + 10px = 40px
3. Umumiy kenglik: 200 + 40 (padding) + 4 (border: 2px chap va o'ng) = 244px
4. Margin bilan birga gorizontal joy: 244 + 10 + 10 (margin) = 264px