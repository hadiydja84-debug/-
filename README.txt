XMod UE4 (UE 4.22.3, ARM64, OFFLINE)

Build:
1) Butun loyihani GitHub'ga yuklang (.github ham).
2) Actions -> Build mymod (arm64) -> Run workflow.
3) Artifact mymod-arm64 ichidan lib/arm64-v8a/libmymod.so ni oling.

Avtomatik yuklash (smali KERAK EMAS):
1) libmymod.so ni APK dagi lib/arm64-v8a/ ga qo'ying (libUE4.so yoniga).
2) libUE4.so ga bog'liqlik qo'shing (Termux):
     pkg install patchelf
     patchelf --add-needed libmymod.so libUE4.so
   Tekshirish: readelf -d libUE4.so | grep NEEDED   (libmymod.so chiqishi kerak)
3) APK ni qayta imzolab o'rnating. Lib o'zi constructor orqali ishga tushadi.

Menyu tablari: ESP, Ultimate, Misc.
- ESP: quti, sog'liq, chiziq (faqat raqib jamoa). Proyeksiya: dvigatelning ProjectWorldLocationToScreen funksiyasi (ProcessEvent orqali).
- Ultimate: God Mode, Ultimate Money, Cheksiz o'q, Fire Rate, Speed, Raqiblarni o'ldirish.
- Misc: FPS ko'rsatkichi va FPS 144.

Menyu: oyna ekrandan chiqib ketmaydi, o'lchamini o'ng-past burchakdagi katta dastak bilan o'zgartirish mumkin.
Teginish: hodisalar navbati, faqat menyu ichidagi teginish yutiladi, UE4 kichik yuzaga chizsa teginish masshtabi avtomatik hisoblanadi.
Diagnostika (log, dump tugmalari, Status tab) olib tashlangan. Faqat OFFLINE rejim uchun.
License: Keep-The-Name 1.0. Free to use; the project name must be kept.
