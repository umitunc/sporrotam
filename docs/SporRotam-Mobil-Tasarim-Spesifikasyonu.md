# SporRotam · Mobil Tasarım Spesifikasyonu

**Kapsam:** Yalnızca telefon, 10 ekran  
**Kaynak:** [Figma · SporRotam · Mobil düzenleme](https://www.figma.com/design/V7K78z0u6iM5jE4NtwTQpc/Untitled?node-id=3-2)  
**Birim:** px. Değerler Figma katmanlarından okunmuştur.

## Ekran ve çerçeve

| Özellik | Değer |
|---|---|
| Telefon ekranı | 390 × 854 |
| Ekran köşe yarıçapı | 42 |
| Ekran konturu | #5E4F7D, %27, Inside, 1 |
| Ekran yerleşimi | Auto layout, dikey; padding 0, gap 0; Clip content açık |
| Mockup çerçevesi | 542 × 1018 |
| Dışa aktarma | PNG, 2x (1084 × 2036) |

## 1. Renkler

| Token (öneri) | HEX | Kullanım |
|---|---|---|
| text-primary | #211838 | Başlık ve ana metin |
| text-secondary | #615772 | Açıklama, pasif sekme |
| primary | #5836BE | Ana buton, logo, aktif sekme |
| surface | #FFFFFF | Kart, form, alt gezinme |
| border | #E6DEF1 | Kart ve alan kenarlığı |
| primary-soft | #EDE3FF | Karakter ve özet kartları |
| primary-subtle | #F3EDFC | Segment zemini, set satırı |
| tab-active | #F0E9FD | Aktif sekme zemini |
| track | #DDD2F0 | İlerleme çubuğu zemini |
| success | #0E655D | Dinlenme, davet, başarı |
| success-soft | #DBF8F1 | Plan ve bilgi kartları |
| streak-text | #734A10 | Seri etiketi metni |
| streak-bg | #FFF0CB | Seri etiketi zemini |

**Haftalık yarış ve küçük vurgular:** #352071, #6442BA, #583B99, #7156A0, #F0E8FF, #B8F4E7, #94E6D7, #FFE4A0, #BEE5DD

**Ekran zemini:** #F5F5F5 (görselden örneklenmiştir).

## 2. Tipografi

Yazı ailesi: **Inter**. Harf aralığı belirtilmedikçe %0’dır.

| Boyut / satır | Ağırlık | Renk | Örnek |
|---|---|---|---|
| 33 / 38 (−%3) | Bold | #211838 | Hareket et. Seviye atla. |
| 30 / 35 (−%3) | Bold | #211838 | Hesap oluştur; 00:45 |
| 29 / 34 (−%3) | Bold | #211838 | Merhaba, Ada!; Egzersiz Seçimi |
| 25 / 30 (−%3) | Bold | #211838 | Tekrar hoş geldin |
| 24 / 29 (−%3) | Bold | #211838 | 4.280; 2 / 3 |
| 22 / 26 | Bold | #FFFFFF | Haftanın temposu |
| 19 / 23 | Bold | #211838 | Alt Vücut Gücü |
| 19 / 22 | Bold | #211838 | SporRotam (marka) |
| 17 / 21 | Bold | #211838 | Günlük görevler |
| 16 / 20 | Bold | #211838 | Tamamlanan egzersizler |
| 14 / 18 | Bold | #211838 | Goblet Squat |
| 14 / 18 | Bold | #FFFFFF / #5836BE | Buton metinleri |
| 13 / 17 | Regular | #615772 | Açıklama, alan ipucu |
| 13 / 17 | Bold | #211838 / #5836BE | Görev adı; Görev tamamlandı |
| 12 / 16 | Semi Bold | #211838 | E-posta; Şifre |
| 12 / 16 | Bold | #5836BE / #211838 | Şifremi unuttum; Kategoriler |
| 12 / 16 | Regular | #615772 | Yeni misin? |
| 11 / 15 | Regular | #615772 | Kart detayı |
| 11 / 15 | Semi Bold | #615772 / #0E655D / #5836BE | Yardımcı bilgi |
| 11 / 15 | Bold | Duruma göre | Etiketler, filtreler |
| 11 / 14 | Bold / Semi Bold | #5836BE / #615772 | Alt gezinme (aktif / pasif) |
| 10 / 14 | Bold | #5836BE / #615772 | Üst etiketler |
| 10 / 14 | Regular | #615772 | @selinaras |
| 10 / 13 | Bold | #5836BE | SPOR & OYUN |
| 9 / 13 | Bold | #615772 / #5836BE | Tablo başlıkları; ROTA’DAN |

## 3. Bileşenler

| Bileşen | Ölçü (G × Y) | Köşe | İç boşluk Ü/S/A/L · gap |
|---|---|---|---|
| Ana buton | 314–348 × 46 | 14 | 0/14/0/14 · 8 |
| Giriş alanı | 314–316 × 42 | 12 | 0/12/0/12 · 9 |
| Arama alanı | 348 × 42 | 12 | 0/12/0/12 · 9 |
| Segment kontrol | 348 × 38 | 13 | 3/3/3/3 · 3 |
| Segment sekmesi | 112 × 32 | 10 | gap 4 |
| Ölçüm kartı | 169 × 106 | 20 | 12 · 4 |
| Egzersiz kartı | 348 × 75 (ara 14) | 16 | 12/10/12/10 · 9 |
| Görev kartı | 348 × 72 (ara 20) | 20 | 11 · 8 |
| Alt gezinme | 388 × 58, Y 779 | 0 | 0 |
| Aktif sekme | 88 × 49 | 14 | gap 3 |

## 4. Ekranlar

| No | Ekran | İçerik | Ana eylemler | Aktif sekme |
|---|---|---|---|---|
| 01 | Giriş | Karşılama görseli, e-posta, şifre | Giriş yap, Şifremi unuttum, Hesap oluştur | Yok |
| 02 | Hesap oluştur | Ad soyad, e-posta, şifre (en az 8 karakter) | Hesap oluştur, Giriş yap | Yok |
| 03 | Ana Sayfa | Seri, seviye/XP, adım, haftalık antrenman, günün planı, görevler | Antrenmana başla | Ana Sayfa |
| 04 | Egzersiz Seçimi | Arama, kategori ve kas grubu filtreleri, 4 hareket | Filtrele, hareket seç | Antrenman |
| 05 | Aktif Antrenman | Hareket görseli, set tablosu, dinlenme sayacı | +15 sn, Sonraki sete geç, Antrenmanı bitir | Antrenman |
| 06 | Antrenman Sonucu | XP, rozet, süre, tamamlanan egzersizler | Ana sayfaya dön | Antrenman |
| 07 | Günlük Görevler | 3 görev, XP ödülleri, seri hedefi | Segment değiştir | Hedefler |
| 08 | Karakter ve Gelişim | Seviye/XP, alternatif karakter, kas grubu gelişimi | Karakter değiştir | Karakter |
| 09 | Haftalık Yarış | Hafta özeti, liderlik tablosu | Segment değiştir | Hedefler |
| 10 | Arkadaşlık | Arama, davet, istekler, arkadaş listesi | Davet et, Kabul et, Reddet | Hedefler |

### Temel akış

Giriş / Hesap oluştur → Ana Sayfa → Aktif Antrenman → Antrenman Sonucu → Ana Sayfa

## 5. Ekran yerleşimleri

Konumlar telefon ekranının sol üst köşesine göredir. Alt gezinme 03–10 ekranlarında Y 779’dadır.

### 01 Giriş

| Blok | X, Y | G × Y | Köşe |
|---|---|---|---|
| Karşılama kartı | 21, 90 | 348 × 331,7 | 20 |
| Giriş formu | 21, 441,7 | 348 × 363 | 20 |
| E-posta alanı | 37, 553,7 | 316 × 42 | 12 |
| Şifre alanı | 37, 627,7 | 316 × 42 | 12 |
| Giriş yap | 37, 709,7 | 316 × 46 | 14 |

### 02 Hesap oluştur

| Blok | X, Y | G × Y | Köşe |
|---|---|---|---|
| Karşılama kartı | 21, 92 | 348 × 297,7 | 20 |
| Form kartı | 21, 411,7 | 348 × 382 | 20 |
| Ad soyad alanı | 38, 460,7 | 314 × 42 | 12 |
| E-posta alanı | 38, 541,7 | 314 × 42 | 12 |
| Şifre alanı | 38, 622,7 | 314 × 42 | 12 |
| Hesap oluştur | 38, 683,7 | 314 × 46 | 14 |

### 03 Ana Sayfa

| Blok | X, Y | G × Y | Köşe |
|---|---|---|---|
| Seviye ve XP | 21, 160 | 348 × 182,9 | 20 |
| Adım kartı | 21, 359,9 | 169 × 106 | 20 |
| Antrenman sayısı | 200, 359,9 | 169 × 106 | 20 |
| Bugünün planı | 21, 482,9 | 348 × 137 | 20 |
| Antrenmana başla | 34, 560,9 | 322 × 46 | 14 |
| Görev kartı | 21, 674,9 | 348 × 72 | 20 |

### 04 Egzersiz Seçimi

| Blok | X, Y | G × Y | Köşe |
|---|---|---|---|
| Arama | 21, 184 | 348 × 42 | 12 |
| Goblet Squat | 21, 413 | 348 × 75 | 16 |
| Romanian Deadlift | 21, 502 | 348 × 75 | 16 |
| Geriye Lunge | 21, 591 | 348 × 75 | 16 |
| Glute Bridge | 21, 680 | 348 × 75 | 16 |

### 05 Aktif Antrenman

| Blok | X, Y | G × Y | Köşe |
|---|---|---|---|
| Hareket görseli kartı | 21, 178 | 348 × 196,5 | 20 |
| Set tablosu | 21, 390,5 | 348 × 127 | 20 |
| Dinlenme sayacı | 21, 533,5 | 348 × 87 | 20 |
| Sonraki sete geç | 21, 636,5 | 348 × 46 | 14 |
| Antrenmanı bitir | 21, 698,5 | 348 × 46 | 14 |

### 06 Antrenman Sonucu

| Blok | X, Y | G × Y | Köşe |
|---|---|---|---|
| XP ve rozet kartı | 21, 179 | 348 × 225 | 20 |
| Süre | 21, 421 | 169 × 106 | 20 |
| Egzersiz | 200, 421 | 169 × 106 | 20 |
| Tamamlanan egzersizler | 21, 544 | 348 × 142 | 20 |
| Ana sayfaya dön | 21, 703 | 348 × 46 | 14 |

### 07 Günlük Görevler

| Blok | X, Y | G × Y | Köşe |
|---|---|---|---|
| Segment | 21, 183 | 348 × 38 | 13 |
| Görev ilerlemesi | 21, 241 | 348 × 109 | 20 |
| Adım görevi | 21, 415 | 348 × 72 | 20 |
| Antrenman görevi | 21, 507 | 348 × 72 | 20 |
| Hedef seçme görevi | 21, 599 | 348 × 72 | 20 |
| Seri Ustası rozeti | 21, 691 | 348 × 54 | 17 |

### 08 Karakter ve Gelişim

| Blok | X, Y | G × Y | Köşe |
|---|---|---|---|
| Ada profili | 21, 189 | 348 × 180,4 | 20 |
| Mert kartı | 21, 393,4 | 348 × 80,3 | 16 |
| Kas grubu gelişimi | 21, 497,6 | 348 × 259 | 20 |

### 09 Haftalık Yarış

| Blok | X, Y | G × Y | Köşe |
|---|---|---|---|
| Segment | 21, 175 | 348 × 38 | 13 |
| Haftanın temposu | 21, 227 | 348 × 136 | 20 |
| Liderlik tablosu | 21, 412 | 348 × 206 | 20 |
| Ada · Sen satırı | 22, 495 | 346 × 40 | 0 |
| Rota ipucu | 21, 661 | 348 × 87,1 | 16 |

### 10 Arkadaşlık

| Blok | X, Y | G × Y | Köşe |
|---|---|---|---|
| Segment | 21, 175 | 348 × 38 | 13 |
| Arama | 21, 227 | 348 × 42 | 12 |
| Rotanı paylaş | 21, 283 | 348 × 51 | 16 |
| Gelen istek | 21, 387 | 348 × 50 | 20 |
| Arkadaş listesi | 21, 486 | 348 × 130 | 20 |
| Rota ipucu | 21, 659 | 348 × 84,3 | 16 |
