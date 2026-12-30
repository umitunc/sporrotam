# SporRotam — Proje Gereksinim Kılavuzu (PRD)

- **Proje numarası:** #13
- **Belge sürümü:** 2.2
- **Planlanan süre:** 13 hafta (28.12.2026 – 26.03.2027 · 60 iş günü staj dönemi)
- **Platform:** Android öncelikli mobil uygulama + Web Landing Page (`sporrotam.truncgil.com`)
- **Altyapı:** Tüm servisler **Dockerize** (`Dockerfile` + `docker-compose.yml`)
- **Referans:** [umitunc/livacord](https://github.com/umitunc/livacord) · Tasarım sistemi: [`truncgil-uxigl`](https://uxigl.truncgil.com)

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

## 3. Ürün Vitrini & Hızlı Mockup Yaklaşımı (Geliştirme Öncesi Faz)

- Geliştirmeye başlamadan önce, **proje bitmiş gibi gösteren** bir **Landing Page** hazırlanır ve `sporrotam.truncgil.com` adresinde yayına alınır.
- Landing Page **`truncgil-uxigl`** (`https://uxigl.truncgil.com`) bileşenleriyle hızlıca geliştirilir. Örnek proje yapısı ve görsel vitrin dili için [umitunc/livacord](https://github.com/umitunc/livacord) referans alınır.
- **Figma** taslakları kullanıcı akışı ve ekran düzeni için değerlidir; buna ek olarak hızlanmak amacıyla **GenAI görsel araçları / Nano Banana** kullanılarak yüksek kaliteli ürün mockup'ları hızlıca üretilir ve Landing Page'e yerleştirilir.

## 4. MVP Kapsamı (13 Hafta · 28.12.2026 – 26.03.2027)

### Kapsam İçi (In Scope)

- [ ] **Landing Page & Mockuplar (`truncgil-uxigl`)** — `sporrotam.truncgil.com`
- [ ] **Tam Dockerize geliştirme ve yayın altyapısı** (`docker-compose.yml`)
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

## 5. Fonksiyonel Gereksinimler

| Kod | Modül | Açıklama | Öncelik |
| :--- | :--- | :--- | :--- |
| FR-00 | Landing Page | `truncgil-uxigl` ile ürün vitrini + mockuplar (`sporrotam.truncgil.com`). | Yüksek (İlk adım) |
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

## 6. Teknik Mimari, Docker & Veri Akışı

### Teknolojiler

- **Landing Page / Web Vitrin:** React / TypeScript + `truncgil-uxigl`
- **Mobil uygulama:** Flutter / Dart
- **Backend:** ASP.NET Core Web API / C#
- **Veritabanı:** Microsoft SQL Server, Entity Framework Core
- **Kimlik doğrulama:** JWT
- **Konteyner & Orkestrasyon:** **Docker & Docker Compose** (tüm servisler konteynerize)
- **Mockup & Tasarım:** Figma + GenAI / Nano Banana
- **Sürüm kontrolü:** Git ve GitHub (fork -> branch -> PR)

### Sistem Mimarisi (Dikey Akış)

```mermaid
flowchart TD
    USER["Kullanıcı / Ziyaretçi"] --> WEB["Landing Page (truncgil-uxigl / Nginx Docker)"]
    USER --> APP["Flutter Mobil Uygulama"]
    APP --> API["ASP.NET Core Web API (Docker)"]
    API --> AUTH["JWT Kimlik Doğrulama"]
    API --> WORKOUT["Antrenman ve Set Takibi"]
    WORKOUT --> GAME["Oyunlaştırma ve XP Servisi"]
    API --> SOCIAL["Arkadaşlık ve Liderlik Tablosu"]
    AUTH --> DB["SQL Server (Docker)"]
    WORKOUT --> DB
    GAME --> DB
    SOCIAL --> DB
    API -.-> EXTRA["Salon Ziyareti ve Adım (zaman kalırsa)"]
```

### Dockerize Kurulum Standardı (Zorunlu)

- `landing/` (Nginx static serve veya Node build -> Nginx runtime `Dockerfile`)
- `backend/` (ASP.NET Core multi-stage `Dockerfile`)
- `db` (SQL Server container + kalıcı volume + healthcheck)
- Kök dizinde tek `docker-compose.yml` ve `.env.example` bulunmalı; gerçek secret'lar repoya eklenmemelidir.
- `docker compose up --build` komutuyla tüm servisler temiz ortamda ayağa kalkmalıdır.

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

## 7. Ekip Rolleri & Milestone Yol Haritası

### Ekip Rolleri

- **Backend Developer (.NET) — Proje Lideri:** API, iş kuralları, veritabanı, kimlik doğrulama, Docker altyapısı ve backend testleri (`["C#", "ASP.NET Core", "SQL Server", "REST API", "Docker"]`).
- **Mobile Developer (Flutter):** Mobil ekranlar, API bağlantıları ve mobil testler (`["Dart", "Flutter", "REST API", "Git"]`).
- **UI/UX & QA:** Landing page (`truncgil-uxigl`), Figma + GenAI/Nano Banana mockuplar, kullanıcı akışı kontrolü ve testler (`["Figma", "React", "truncgil-uxigl", "Testing", "Git"]`).

### Milestones (13 Hafta · 28.12.2026 – 26.03.2027)

| Milestone | Tarih Aralığı | Kapsam | Beklenen Çıktı |
| :--- | :--- | :--- | :--- |
| **M1** | 28.12.2026 – 15.01.2027 | Landing Page (`truncgil-uxigl`), Figma + GenAI/Nano Banana mockuplar, DB & XP kuralları | `sporrotam.truncgil.com` canlı vitrin + onaylı şema |
| **M2** | 16.01.2027 – 05.02.2027 | **Docker Compose** altyapısı, ASP.NET Core Clean Architecture, SQL Server, JWT (`FR-01`, `FR-02`) | Tek komutla çalışan Dockerized API + auth testleri |
| **M3** | 06.02.2027 – 02.03.2027 | Flutter iskeleti, navigasyon, egzersiz/set/tekrar/kilo ve dinlenme sayacı (`FR-03`–`FR-05`, `FR-12`) | Çalışan mobil antrenman akışı |
| **M4** | 03.03.2027 – 26.03.2027 | XP, seviye, kas grubu gelişimi, rozetler, arkadaşlık ve haftalık liderlik (`FR-06`–`FR-11`), E2E test & teslim | Çalışan MVP + final dokümantasyon |

## 8. Mimari İlkeler, Kod Kalitesi & Test Planı

- **Clean Architecture:** `Domain <- Application <- Infrastructure <- Presentation`.
- **SOLID:** Tek sorumluluk, açık/kapalı rozet kuralları ve arayüzler üzerinden bağımlılık tersine çevirme.
- **Kod Kalitesi:** Özellik bazlı klasörleme (`auth/`, `workouts/`, `gamification/`, `social/`), **her dosya `<300` satır**, secret yok, fork -> branch -> PR incelemesi.
- **Test Planı:** Unit (XP/günlük sınır/seviye/rozet/sıralama), Integration (auth/workout/XP/social API), E2E (kayıt -> antrenman -> XP/rozet -> arkadaş/liderlik).

## 9. Başarı Kriterleri (Definition of Done)

- [ ] `truncgil-uxigl` Landing Page + mockuplar `sporrotam.truncgil.com` adresinde yayında.
- [ ] Tüm yapı `docker compose up --build` ile temiz ortamda çalışıyor.
- [ ] Kullanıcı kayıt/giriş, antrenman/set kaydı ve dinlenme sayacı çalışıyor.
- [ ] XP, seviye, kas grubu seviyesi ve rozetler kurallara göre güncelleniyor.
- [ ] Arkadaş eklenebiliyor ve haftalık liderlik tablosu doğru sıralanıyor.
- [ ] Unit, Integration ve kritik akış E2E testleri geçiyor.
- [ ] Hiçbir kaynak dosya 300 satırı aşmıyor; kurulum dokümantasyonu güncel.
