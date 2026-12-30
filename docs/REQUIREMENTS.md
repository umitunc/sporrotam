# SporRotam — Proje Gereksinim Kılavuzu (PRD)

- **Proje numarası:** #13
- **Belge sürümü:** 2.1
- **Planlanan süre:** 8 hafta
- **Platform:** Android öncelikli mobil uygulama

## 1. Yönetici Özeti & Problem Tanımı

SporRotam, kullanıcıların spor alışkanlığı kazanmasını ve motivasyonunu sürdürmesini amaçlayan oyunlaştırılmış bir mobil uygulamadır.

### Problem

- Birçok kişi spora istekli başlar ama zamanla motivasyonunu kaybeder.
- Küçük ilerlemeler görünür olmadığında verilen emek fark edilmez.
- Set, tekrar ve kilo bilgisini düzenli takip etmek zordur.
- Tek başına spor yapanlar sosyal destekten yoksun kalır.

### Çözüm

Kullanıcı antrenmanını kaydeder, XP ve rozet kazanır, seviye atlar, karakterinin kas gruplarını geliştirir ve arkadaşlarıyla haftalık liderlik tablosunda yer alır.

**Temel ürün ilkesi:** Kullanıcıyı daha fazla veya sağlıksız egzersize zorlamadan, kendi hedefine uygun ve sürdürülebilir bir spor alışkanlığı kazanmasını desteklemek.

## 2. Hedef Kitle & Değer Önerisi

### Hedef Kitle

- Spora yeni başlayanlar.
- Evde veya spor salonunda ağırlık ve vücut ağırlığı çalışması yapanlar.
- Antrenman geçmişini ve gelişimini takip etmek isteyenler.
- Oyunlaştırma ve karakter gelişiminden hoşlananlar.

### Değer Önerisi

- Antrenman, set, tekrar ve kilo bilgisini tek yerde kaydetme.
- XP, seviye ve rozetlerle ilerlemeyi görünür hale getirme.
- Bacak, sırt, göğüs ve kol seviyeleriyle karakterini geliştirme.
- Arkadaşlarla haftalık yarışarak motivasyonu koruma.

## 3. MVP Kapsamı (8 Hafta)

### Kapsam İçi (In Scope)

- [ ] Kullanıcı kayıt/giriş ve profil oluşturma
- [ ] Günlük egzersiz kaydı ve otomatik XP hesaplama
- [ ] Seviye atlama ve rozet sistemi
- [ ] Arkadaş ekleme ve haftalık liderlik tablosu
- [ ] Set, tekrar ve kilo bilgisi girişi
- [ ] Set sonrası dinlenme sayacı
- [ ] Kas grubu seviyelerini gösteren temel karakter
- [ ] Antrenman geçmişini ve gelişimi görüntüleme

### İkinci Öncelik (Zaman Kalırsa)

- [ ] Salon seçimi ve "Salondayım / Bitirdim" konum doğrulaması
- [ ] Cihazdan adım verisi okuma

### Kapsam Dışı (Out of Scope)

- [ ] Sanal oda dekorasyonu (v2)
- [ ] Makine öğrenimi (ML) ile öneri motoru (v2)
- [ ] Haftalık canavar ve ödül sistemi (v2)
- [ ] Gelişmiş avatar özelleştirme (v2)
- [ ] Kamera ile egzersiz tanıma (v2)
- [ ] QR kod ile salon doğrulama (v2)
- [ ] Turnuvalar ve gelişmiş çok oyunculu yarışmalar (v2)
- [ ] Arka planda sürekli konum takibi

## 4. Fonksiyonel Gereksinimler

| Kod | Modül | Açıklama | Öncelik |
| :--- | :--- | :--- | :--- |
| FR-01 | Hesap | Kullanıcı kayıt olabilmeli ve giriş yapabilmelidir. | Yüksek |
| FR-02 | Profil | Kullanıcı profilini görüntüleyip düzenleyebilmelidir. | Yüksek |
| FR-03 | Egzersiz Kaydı | Kullanıcı egzersiz seçip antrenman başlatabilmeli ve bitirebilmelidir. | Yüksek |
| FR-04 | Set Takibi | Her set için tekrar ve kilo girilebilmelidir. | Yüksek |
| FR-05 | Dinlenme Sayacı | Set kaydedildikten sonra sayaç başlatılabilmelidir. | Yüksek |
| FR-06 | XP | XP sunucuda otomatik hesaplanmalı ve günlük üst sınır uygulanmalıdır. | Yüksek |
| FR-07 | Seviye | XP eşiği aşıldığında kullanıcı seviye atlamalıdır. | Yüksek |
| FR-08 | Rozet | Tanımlı başarı sağlandığında rozet bir kez verilmelidir. | Yüksek |
| FR-09 | Karakter | Genel seviye ve kas grubu seviyeleri karakter üzerinde görülebilmelidir. | Yüksek |
| FR-10 | Arkadaşlık | Kullanıcı arkadaşlık isteği gönderebilmeli, kabul veya reddedebilmelidir. | Yüksek |
| FR-11 | Liderlik Tablosu | Arkadaşlar haftalık XP'ye göre sıralanmalı, sıralama her pazartesi sıfırlanmalıdır. | Yüksek |
| FR-12 | Geçmiş | Kullanıcı geçmiş antrenmanlarını görüntüleyebilmelidir. | Orta |
| FR-13 | Salon Ziyareti | Konum başlangıç ve bitişte kontrol edilmeli; en az 30 dakikalık ziyaret günde bir kez sayılmalıdır. | İkinci öncelik |
| FR-14 | Adım Takibi | Adım bilgisi desteklenen cihaz verisinden okunabilmelidir. | İkinci öncelik |

## 5. Teknik Mimari & Veri Akışı

### Teknolojiler

- **Mobil uygulama:** Flutter / Dart
- **Backend:** ASP.NET Core Web API / C#
- **Veritabanı:** Microsoft SQL Server, Entity Framework Core
- **Kimlik doğrulama:** JWT
- **Sürüm kontrolü:** Git ve GitHub

### Sistem Mimarisi

```mermaid
flowchart TD
    APP["Flutter Mobil Uygulama"] --> API["ASP.NET Core Web API"]
    API --> AUTH["JWT Kimlik Doğrulama"]
    API --> WORKOUT["Antrenman ve Set Takibi"]
    WORKOUT --> GAME["Oyunlaştırma ve XP Servisi"]
    API --> SOCIAL["Arkadaşlık ve Liderlik Tablosu"]
    AUTH --> DB["SQL Server"]
    WORKOUT --> DB
    GAME --> DB
    SOCIAL --> DB
    API -.-> EXTRA["Salon Ziyareti ve Adım (zaman kalırsa)"]
    EXTRA -.-> DB
```

### Veri Akışı

1. Kullanıcı set, tekrar ve kilo bilgisini girer.
2. Flutter uygulaması veriyi HTTPS üzerinden API'ye gönderir.
3. API girilen değerleri kontrol eder ve antrenmanı kaydeder.
4. Oyunlaştırma servisi XP, seviye, kas grubu gelişimi ve rozetleri hesaplar.
5. Sonuç SQL Server'a yazılır, uygulamaya döner ve liderlik tablosuna yansır.

### Veritabanı Taslağı

| Tablo | İçerik |
| :--- | :--- |
| Users | Hesap ve profil bilgileri |
| Exercises | Egzersizler ve ilişkili kas grupları |
| Workouts / WorkoutSets | Antrenman oturumları ve set kayıtları |
| UserProgress / MuscleGroupProgress | Genel seviye ve kas grubu seviyeleri |
| XpTransactions | XP hareketleri, nedeni ve tarihi |
| Badges / UserBadges | Rozet tanımları ve kazanılan rozetler |
| Friendships | Arkadaşlık istekleri ve durumları |
| GymLocations / GymVisits / StepRecords | Salon ve adım verileri (zaman kalırsa) |

### Güvenlik ve Gizlilik

- Arkadaşlar yalnızca görünen ad, seviye, rozet ve haftalık XP'yi görür. Kilo ve konum bilgisi paylaşılmaz.
- Parolalar güvenli biçimde hash'lenerek saklanır.
- KVKK kapsamında gerekli bilgilendirme ve açık rıza alınır, kullanıcı hesabını ve verilerini silebilir.
- Konum yalnızca "Salondayım" ve "Bitirdim" işlemlerinde kontrol edilir. Salon 30 günde bir değiştirilebilir.
- Set ve konum kayıtları egzersiz yapıldığını kesin olarak kanıtlamaz. Günlük XP sınırı ve değer kontrolü kötüye kullanımı azaltır.
- SporRotam tıbbi teşhis veya tedavi aracı değildir.

## 6. Ekip Rolleri & Sprint Yol Haritası

### Ekip Rolleri

#### Backend Developer (.NET) — Proje Lideri

- role_title: "Backend Developer (.NET)"
- required_skills: ["C#", "ASP.NET Core", "SQL Server", "REST API"]
- Sorumluluklar: API, iş kuralları, veritabanı, kimlik doğrulama ve backend testleri.

#### Mobile Developer (Flutter)

- role_title: "Mobile Developer (Flutter)"
- required_skills: ["Dart", "Flutter", "REST API", "Git"]
- Sorumluluklar: Mobil ekranlar, API bağlantıları ve mobil testler.

#### UI/UX & QA

- role_title: "UI/UX & QA"
- required_skills: ["Figma", "Flutter UI", "Testing", "Git"]
- Sorumluluklar: Ekran tasarımı, kullanıcı akışı kontrolü ve testler. Ayrı bir ekip üyesi yoksa bu görevler geliştiriciler arasında paylaşılır.

### Sprint Yol Haritası

| Hafta | Çalışmalar | Beklenen Çıktı |
| :--- | :--- | :--- |
| 1 | Kapsam, Figma taslakları, veritabanı taslağı, XP ve rozet kuralları, GitHub deposu | Onaylanmış plan |
| 2 | Backend katmanları, SQL Server bağlantısı, Flutter iskeleti | Çalışan proje iskeleti |
| 3 | Kayıt, giriş, JWT ve profil | Kullanıcı girişi |
| 4 | Egzersiz listesi, antrenman, set kaydı ve dinlenme sayacı | Antrenman takibi |
| 5 | XP, seviye, kas grubu gelişimi ve karakter ekranı | Karakter gelişimi |
| 6 | Rozetler, arkadaş ekleme ve haftalık liderlik tablosu | Sosyal motivasyon |
| 7 | Entegrasyon ve hata düzeltme; zaman kalırsa salon ve adım özellikleri | Test sürümü |
| 8 | Son testler ve dokümantasyon | Çalışan MVP |

## 7. Mimari İlkeler, Kod Kalitesi & Test Planı

### Clean Architecture

Katman yapısı: `Domain <- Application <- Infrastructure <- Presentation`. Bağımlılıklar içe, yani Domain yönüne doğrudur.

- **Domain:** XP, seviye ve rozet kuralları.
- **Application:** Kullanım senaryoları (use-case'ler).
- **Infrastructure:** Entity Framework Core, SQL Server ve dış servisler.
- **Backend Presentation:** ASP.NET Core API Controllers / Endpoints.
- **Mobile Presentation:** Flutter kullanıcı arayüzü.

### SOLID

- XP hesaplama ve rozet verme ayrı sınıflarda tutulur (tek sorumluluk).
- Yeni rozet kuralı, mevcut kurallar değiştirilmeden eklenebilir (açık/kapalı ilkesi).
- Application katmanı veritabanına doğrudan değil, arayüzler üzerinden erişir (bağımlılığın tersine çevrilmesi).

### Kod Kalitesi

- Kodlar özellik bazlı klasörlenir: `auth/`, `workouts/`, `gamification/`, `social/`.
- Hiçbir kaynak dosya 300 satırı aşmaz.
- Gizli anahtarlar depoya eklenmez.
- Değişiklikler kod incelemesinden sonra ana dala alınır.

### Test Planı

#### Unit Test

- XP hesaplama ve günlük XP üst sınırı.
- Seviye atlama ve kas grubu seviyeleri.
- Rozetin bir kez verilmesi.
- Haftalık sıralama ve sıfırlama kuralı.

#### Integration Test

- Kayıt ve giriş API uçları.
- Antrenman ve set kaydı API uçları.
- XP ve rozetlerin veritabanına kaydedilmesi.
- Arkadaşlık ve liderlik tablosu API uçları.

#### E2E Test (Kritik Kullanıcı Akışı)

1. Kayıt ol ve giriş yap.
2. Egzersiz seç, set bilgisi gir ve antrenmanı bitir.
3. Kazanılan XP, seviye ve rozeti görüntüle.
4. Arkadaş ekle ve haftalık liderlik tablosunu görüntüle.

## 8. Başarı Kriterleri (Definition of Done)

- [ ] Kullanıcı kayıt olup giriş yapabiliyor.
- [ ] Antrenman ve set bilgileri kaydedilip geçmişte görüntülenebiliyor.
- [ ] Dinlenme sayacı çalışıyor.
- [ ] XP, seviye, kas grubu seviyesi ve rozetler kurallara göre güncelleniyor.
- [ ] Arkadaş eklenebiliyor ve haftalık liderlik tablosu doğru sıralanıyor.
- [ ] Unit ve Integration testleri ile kritik akışın E2E testi geçiyor.
- [ ] Hiçbir kaynak dosya 300 satırı aşmıyor.
- [ ] Bilinen kritik hata yok; kurulum ve kullanım dokümantasyonu hazır.

## 9. Başlangıç Görevleri (starter_issues)

### Issue 1 — GitHub deposu ve proje yapısı

- Açıklama: Depo, README ve özellik bazlı klasör yapısı oluşturulacak.
- required_skills: ["Git", "GitHub"]
- labels: ["setup", "documentation"]

### Issue 2 — Veritabanı ilk taslağı

- Açıklama: Kullanıcı, egzersiz, antrenman, set, ilerleme, rozet ve arkadaşlık tabloları tasarlanacak.
- required_skills: ["SQL Server", "Database Design"]
- labels: ["database", "backend"]

### Issue 3 — ASP.NET Core Web API başlangıcı

- Açıklama: Clean Architecture katmanları ve JWT yapılandırması hazırlanacak.
- required_skills: ["C#", "ASP.NET Core", "REST API"]
- labels: ["backend", "setup"]

### Issue 4 — Flutter uygulama iskeleti

- Açıklama: Giriş, ana sayfa, antrenman, karakter ve liderlik ekranları arasında gezinme kurulacak.
- required_skills: ["Dart", "Flutter"]
- labels: ["mobile", "setup"]

### Issue 5 — Ekran taslakları

- Açıklama: Set girişi, karakter gelişimi ve liderlik tablosu ekranları Figma'da çizilecek.
- required_skills: ["Figma", "UI/UX"]
- labels: ["design", "mobile"]

### Issue 6 — XP, seviye ve rozet kuralları

- Açıklama: Puan değerleri, günlük üst sınır, seviye eşikleri ve ilk rozetler belirlenip test senaryoları yazılacak.
- required_skills: ["C#", "Testing"]
- labels: ["gamification", "backend", "testing"]