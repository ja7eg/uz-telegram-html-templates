# Telegram xabar shablonlari (HTML parse_mode)

Minimalist, o‘qishga qulay va dark-mode’da toza ko‘rinadigan o‘zbekcha xabar andozalari.

## 1. Bosh ekran (Onboarding)
```html
<b>@bot_nomi</b>
<i>Qisqa, aniq va ortiqcha shovqinsiz yordamchi.</i>

<blockquote>Boshlash uchun pastdan kerakli bo‘limni tanlang yoki matn yuboring.</blockquote>
```

## 2. Hisob-kitob natijasi
```html
<b>Hisob-kitob natijasi</b>
<code>1 120 000 so‘m</code> · QQS 12%

<blockquote>Asosiy summa: 1 000 000 so‘m
QQS (12%):     120 000 so‘m
Jami:        1 120 000 so‘m</blockquote>

<i>Amaldagi stavka: 2026-yil</i>
```

## 3. Holat / Eslatma xabari
```html
<b>Eslatma · Soliq muddati</b>
<code>15-sana</code> gacha topshirish kerak.

<blockquote>• JShDS va ijtimoiy soliq
• Aylanmadan olinadigan soliq</blockquote>

<i>Keyingi eslatma: 3 kundan so‘ng</i>
```

## 4. Qidiruv natijasi (Katalog element)
```html
<b>5100 · Hisob-kitob hisobvarag‘i</b>
Tur: <code>Aktiv</code> · Bo‘lim: <code>1.2 Joriy aktivlar</code>

<blockquote>21-son BHMS (2025-yil 1-yanvardan amalda).</blockquote>
```

## 5. Bo‘sh holat (Topilmadi)
```html
<b>Hech narsa topilmadi</b>
So‘rov: <code>namuna</code>

<i>Qisqaroq so‘z yoki boshqa yozuvda (lotin/kirill) urinib ko‘ring.</i>
```

## 6. Xatolik xabari (Muloyim, texnik shovqinsiz)
```html
<b>So‘rov vaqtincha bajarilmadi</b>
<blockquote>Sabab: tashqi xizmat javob bermadi.</blockquote>

<i>Birozdan so‘ng qayta urinib ko‘ring.</i>
```
