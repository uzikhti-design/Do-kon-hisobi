# Do'kon hisobi (offline Android ilova)

Bolalar kiyimi do'koni uchun hisob ilovasi: sotuv, kirim, ombor, xarajat, nasiya, kassa va oylik foyda.
Internetsiz ishlaydi. Ma'lumotlar faqat telefonning o'zida saqlanadi.

## APK faylni olish

**1-yo'l: Android Studio.** Bu papkani Android Studio'da oching (File → Open), so'ng
Build → Build App Bundle(s) / APK(s) → Build APK(s). Tayyor fayl:
`app/build/outputs/apk/debug/app-debug.apk`

**2-yo'l: GitHub (kompyuterga hech narsa o'rnatmasdan).** Papkani yangi GitHub repozitoriyaga yuklang.
Actions bo'limida "APK yig'ish" o'zi ishga tushadi. Tugagach, Artifacts ichidan `Dokon-hisobi-apk`ni yuklab oling.

## Telefonga o'rnatish

APK faylni telefonga yuboring (Telegram orqali ham bo'ladi), ustiga bosing.
Telefon "noma'lum manbalardan o'rnatish"ga ruxsat so'rasa, ruxsat bering.

## Muhim: zaxira nusxa

Ilovani o'chirsangiz yoki telefon yo'qolsa, ma'lumot ham yo'qoladi.
Haftada bir marta: Boshqa → Zaxira nusxa olish. Faylni Telegram yoki Google Drive'ga saqlang.
Yangi telefonda: Boshqa → Zaxiradan tiklash.

Har bir telefon o'z ma'lumotlarini alohida saqlaydi: ikki telefon o'rtasida ma'lumot avtomatik almashmaydi.

## Tuzilishi

- `app/src/main/assets/index.html` — ilovaning o'zi (brauzerda ham ochiladi)
- `app/src/main/java/uz/dokon/hisobi/MainActivity.java` — Android oynasi, fayl saqlash va tanlash
