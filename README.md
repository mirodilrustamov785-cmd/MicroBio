# ADTI Mikrobiologiya fanidan raqamli didaktik vosita — GitHub Pages root-versiya

Muallif: Mamadiyev Xusanboy

Bu loyiha GitHub Pages’da qulay ishlashi uchun qayta ishlangan. Oldingi versiyada `assets/css`, `assets/js`, `data` kabi ichki papkalarga murojaatlar bor edi. Bu versiyada papkalar olib tashlandi va barcha fayllar repository asosiy qismiga chiqarildi.

## Fayllar tuzilmasi

- `index.html` — bosh sahifa.
- `student.html` — talaba paneli.
- `teacher.html` — o‘qituvchi paneli.
- `style.css` — umumiy dizayn.
- `content.js` — kompetensiyalar, modul xaritasi, 200 ta topshiriq banki, keys, test va simulyator ma’lumotlari.
- `common.js` — umumiy funksiyalar, lokal xotira, render va baholash yordamchilari.
- `student.js` — talaba paneli, javoblarni yig‘ish, AI-rubrika asosida baholash.
- `teacher.js` — o‘qituvchi dashboardi, statistika, parolli kirish.
- `export.js` — Word, Excel va CSV eksport funksiyalari.
- `README.md` — loyiha izohi.

## GitHub Pages’da joylash

1. ZIP faylni oching.
2. Ichidagi barcha fayllarni GitHub repositoryning asosiy qismiga yuklang.
3. `Settings → Pages` bo‘limiga kiring.
4. `Branch: main` va `/root` ni tanlang.
5. `Save` tugmasini bosing.
6. GitHub Pages manzili ochilganda `index.html` bosh sahifa sifatida ishlaydi.

## Muhim eslatma

Bu statik web-ilova. Talaba natijalari brauzerning `localStorage` xotirasida saqlanadi. Turli qurilmalar natijalarini yagona markaziy bazaga avtomatik yig‘ish uchun keyingi bosqichda Firebase yoki Supabase ulash kerak.

© 2026 ADTI Mikrobiologiya fanidan. Raqamli didaktik vosita. Muallif: Mamadiyev Xusanboy
