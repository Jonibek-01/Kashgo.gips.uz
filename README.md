# Kashpo.gips.uz — sayt

## Qanday ochish kerak
`index.html` faylini ikki marta bosing — sayt brauzerda ochiladi. Yoki VS Code'da
"Live Server" kengaytmasi bilan oching (rasm/video yangilanishlarini darhol ko'rish uchun tavsiya etiladi).

## Papka tuzilishi
```
index.html        ← saytning o'zi (HTML + CSS + JS bitta faylda)
media/             ← barcha rasm va videolar shu yerda
README.md          ← shu fayl
```

## 1) Rasm yoki videoni almashtirish
`media/` papkasidagi kerakli faylni xuddi shu nom bilan o'zingiznikiga almashtiring
(masalan eski `media/lavanda.jpg`ni o'chirib, yangi rasmni xuddi shu nom — `lavanda.jpg` — bilan saqlang).
Sayt avtomatik yangi faylni ko'rsatadi, kodni ochish shart emas.

## 2) Yangi mahsulot (karta) qo'shish
`index.html` faylini oching, `<script>` ichida **PRODUCTS** ro'yxatini toping
(qidiruv: `const PRODUCTS = [`). Yon-bag'irda katta izoh bor — shu namuna bo'yicha
yangi obyekt qo'shing:

```js
{
  id: "noyob-nom",
  category: "naborlar",   // naborlar | dekorlar | shamlar
  media: { type: "image", src: "media/yangi-rasm.jpg" },
  title: { uz: "Mahsulot nomi", ru: "Название товара" },
  desc:  { uz: "Qisqa tavsif", ru: "Краткое описание" },
  price: 150000            // narx aniq bo'lmasa: price: null
}
```

Video uchun:
```js
media: { type: "video", src: "media/video.mp4", poster: "media/video-rasm.jpg" }
```
(`poster` — video yuklanguncha ko'rinadigan rasm, ixtiyoriy)

## 3) Bo'lim (kategoriya) nomini o'zgartirish
`CATEGORIES` obyektini toping (`const CATEGORIES = {`) — har bir bo'lim uchun
uz/ru nomini shu yerda o'zgartirasiz.

## 4) "Barchasi" bo'limidagi oxirgi (qadoqlash) karta
`CLOSING_CARD` obyektini toping — shu yerda matn yoki videoni o'zgartirishingiz mumkin.

## 5) Matnlarni tahrirlash (sarlavhalar, tugmalar va h.k.)
Pastroqda **dict** obyekti bor (`const dict = { uz: {...}, ru: {...} }`) —
saytdagi barcha statik matnlar shu yerda, ikki tilda.

## 6) Lokatsiya (manzil)
`mapQuery` o'zgaruvchisini toping (`const mapQuery = ...`) — manzilni shu yerda yozing,
Google va Yandex xarita havolalari avtomatik shu manzil bo'yicha yasaladi.

## 7) Telegram / Instagram havolalari
Faylda `https://t.me/Kashpo_gips` va `https://www.instagram.com/kashpo.gips.uz`
qatorlarini qidirib, kerak bo'lsa almashtiring (bir nechta joyda takrorlanadi).

---
Savol tug'ilsa — shu suhbatga qaytib so'rashingiz mumkin.
