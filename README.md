# Aero S&M Laboratuvarı web sitesi

Sade, tek sayfalık statik site. Sunucu, veritabanı veya derleme gerektirmez.

- `index.html`: tüm sayfa (içerik listeleri en alttaki `<script>` içinde dizi olarak duruyor, yeni yayın/öğrenci eklemek için ilgili diziye bir satır eklemek yeterli)
- `assets/amblem.jpg`, `assets/favicon.png`: amblem

## Yayına alma (GitHub Pages, ücretsiz)

1. GitHub'da bir depo açın (`aerosmlaboratory.github.io`) ve bu klasördeki dosyaları yükleyin.
2. Settings > Pages > Source: `main` dalı, `/ (root)`.
3. Settings > Pages > Custom domain: `aerosm.gtu.edu.tr` yazın. Depoya içinde yalnızca `aerosm.gtu.edu.tr` yazan `CNAME` adlı bir dosya eklenir.
4. GTÜ Bilgi İşlem'den şu DNS kaydını isteyin:
   `aerosm.gtu.edu.tr  CNAME  aerosmlaboratory.github.io`
5. Kayıt aktif olunca Pages ayarlarında "Enforce HTTPS" kutusunu işaretleyin.
