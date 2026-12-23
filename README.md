# Uzbek Telegram bot HTML message templates | O‘zbekcha Telegram bot xabar dizayni

Telegram botlarda `parse_mode="HTML"` bilan ishlatish uchun 6 ta minimalist, o‘zbekcha xabar andozasi. Onboarding, hisob-kitob natijasi, eslatma, katalog qidiruv natijasi, bo‘sh holat va xatolik xabari.

[Shablonlar](tg-messages.md) · [Download ZIP](https://github.com/ja7eg/uz-telegram-html-templates/archive/refs/heads/main.zip)

## Formatlar

- `<b>` sarlavha, `<i>` qo‘shimcha izoh.
- `<code>` qiymat yoki qisqa identifikator.
- `<blockquote>` o‘qishga qulay tafsilotlar.
- O‘zbekcha lotin yozuvida qisqa va tushunarli UI matnlari.

## Qanday ishlatiladi?

`tg-messages.md` ichidagi kerakli HTML andozasini nusxalang. Namuna qiymatlarni haqiqiy, tasdiqlangan qiymatlarga almashtiring va Telegram Bot API xabarini `parse_mode="HTML"` bilan yuboring. Dinamik foydalanuvchi matnini HTML escape qiling. Soliq stavkasi, muddat yoki buxgalteriya ma’lumotlari shunchaki namuna matni: amaldagi rasmiy ma’lumot sifatida ishlatmang.

## FAQ

**Telegram bot uchun o‘zbekcha HTML xabar shablonlari bormi?** Ha, ushbu repo 6 xil bot holati uchun namuna beradi.

**Bu Telegram Mini App UI kitmi?** Yo‘q. Chat xabarlari va Bot API HTML formatlash shablonlari; veb frontend yoki bot serveri emas.

Jonli Telegram renderi sinovdan o‘tmagan.

## Related projects / Boshqa qismlar

- [Combined Telegram UI Kit](https://github.com/ja7eg/uz-telegram-ui-kit)
- [Inline keyboard JSON](https://github.com/ja7eg/uz-telegram-inline-keyboard-json)
- [HTML message templates](https://github.com/ja7eg/uz-telegram-html-templates)
- [Python helper](https://github.com/ja7eg/uz-telegram-ui-python)
- [JavaScript helper](https://github.com/ja7eg/uz-telegram-ui-js)

[Official Telegram Bot API](https://core.telegram.org/bots/api) · [Telegram bot design guidelines](https://core.telegram.org/bots/guidelines)
