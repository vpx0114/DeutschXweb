DeutschX — scroll-video sayt

Ishga tushirish: papkani istalgan hostingga (Firebase Hosting ham bo'ladi) yuklang yoki lokal serverda oching:
    python3 -m http.server 8000   ->  http://localhost:8000
(index.html ni to'g'ridan-to'g'ri fayl sifatida ochsangiz video ishlaydi, lekin teskari ovoz ishlamaydi — brauzer fayl o'qishni bloklaydi.)

index.html  — sayt (matnlar, ranglar shu faylning boshida)
media/video.mp4   — xvd videosi (H.264, har 3 kadrda keyframe: orqaga qaytganda qotmaydi)
media/audio.m4a   — videoning ovozi (teskari ovoz shundan hosil qilinadi)
media/teaser.jpg  — planshet ichidagi dastlabki kadr
