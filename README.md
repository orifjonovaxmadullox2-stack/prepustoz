# PrepUstoz — Jonli AI Speaking (PWA)

Bu papka **PrepUstoz** ilovasini telefonga haqiqiy ilova (**PWA**) sifatida o'rnatish va **mikrofon + qiz bola ovozini 100% ishlatish** uchun tayyorlangan.

## Tarkibi
- `index.html` — asosiy Speaking ilova (12 ta emotsiyali qahramon ichiga joylangan)
- `tailwindcss.min.js` — dizayn kutubxonasi (internetsiz ham ishlaydi!)
- `manifest.json` — telefon ekraniga o'rnatish sozlamalari
- `sw.js` — oflayn ishlash uchun Service Worker
- `icon-192.png`, `icon-512.png`, `icon-maskable.png` — ilova ikonkalari

---

## 1-usul: Netlify Drop (Eng tez — 30 soniya, bepul `https://` havola)
1. Brauzerda **https://app.netlify.com/drop** saytini oching.
2. `prepustoz-pwa` papkasini (yoki `prepustoz-pwa.zip` faylini) sahifaga tashlang.
3. Netlify sizga bepul `https://....netlify.app` havola beradi.
4. O'sha havolani telefoningizda **Google Chrome**'da oching:
   - **Mikrofon** va **qiz bola ovozi** to'liq ishlaydi!
   - Ekran yuqorisida yoki Chrome menyusida **"Ilovani o'rnatish" (Install app)** chiqadi — bossangiz bosh ekranga haqiqiy ilova bo'lib tushadi!

## 2-usul: GitHub Pages (Doimiy bepul `https://` havola)
1. GitHub'da yangi public repository oching (masalan: `prepustoz`).
2. `prepustoz-pwa` ichidagi barcha fayllarni repo'ga yuklang.
3. **Settings → Pages → Build and deployment → Branch: `main` / `(root)` → Save**.
4. 1 daqiqada `https://<username>.github.io/prepustoz/` manzili tayyor bo'ladi!

## Maslahat
- Mikrofon va ovoz eng yaxshi **Google Chrome** (Android) va **Edge/Chrome** (kompyuter) da ishlaydi.
- `Sozlamalar (⚙️)` bo'limidan istalgan qiz bola ovozini tanlab, **`🔊 Ovozni sinash`** tugmasi bilan tekshirishingiz mumkin.
