# SporRotam – Oyunlaştırılmış Spor ve Kişisel Gelişim Platformu

> SporRotam, kullanıcıların sürdürülebilir spor alışkanlığı kazanmasını ve motivasyonunu korumasını amaçlayan oyunlaştırılmış bir spor ve kişisel gelişim platformudur. Kullanıcılar antrenman ve set kayıtlarıyla XP ve rozet kazanır, seviyelerini ve karakterlerinin kas gruplarını geliştirir, arkadaşlarıyla haftalık liderlik tablosunda yarışır.

- **Portal:** [intern.truncgil.com](https://intern.truncgil.com) (Proje #13)
- **Canlı Vitrin / Landing Page (Hedef):** [sporrotam.truncgil.com](https://sporrotam.truncgil.com)
- **Kanban Board:** [SporRotam Kanban Board](https://github.com/users/umitunc/projects/4)
- **Gereksinim Kılavuzu (PRD v2.2):** [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md)
- **Tasarım Sistemi (Landing Page / Web):** [`truncgil-uxigl`](https://uxigl.truncgil.com)
- **Referans Örnek:** [umitunc/livacord](https://github.com/umitunc/livacord)
- **Zorluk / Tahmini Süre:** `intermediate` · 13 hafta (`28.12.2026 – 26.03.2027`)
- **Teknolojiler:** `Flutter` · `Dart` · `ASP.NET Core Web API` · `C#` · `SQL Server` · `EF Core` · `Docker` · `Docker Compose` · `React` · `truncgil-uxigl`

## Proje Ekibi
- **Eylül Özgeren** — Backend Developer (.NET) — **Takım Lideri**
- *Açık roller için [intern.truncgil.com](https://intern.truncgil.com) üzerinden başvuru yapılabilir (Mobile Developer (Flutter), UI/UX & QA).*

## Önce Vitrin, Sonra Çekirdek Geliştirme
1. **Milestone 1 (Landing Page, Mockuplar & Temel):** Kodlamadan önce `truncgil-uxigl` kullanarak (*proje bitmiş gibi gösteren*) bir Landing Page hazırlanır ve `sporrotam.truncgil.com` adresinde yayına alınır. Figma taslaklarına ek olarak hızlanmak için **GenAI / Nano Banana** ile hızlı mockup görselleri üretilir. Örnek yapı için [`umitunc/livacord`](https://github.com/umitunc/livacord) incelenebilir.
2. **Dockerize Altyapı:** Backend API, SQL Server ve Landing Page / Nginx dahil **tüm yapı Dockerize** (`Dockerfile` + `docker-compose.yml`) olmalıdır; tek komutla ayağa kalkmalıdır.
3. **Milestone 2–4:** Core Backend (.NET Web API + JWT), Flutter mobil uygulama & antrenman takibi, oyunlaştırma/sosyal özellikler ve E2E testleri.

## Fork & Pull Request Çalışma Akışı
1. Bu repoyu kendi GitHub hesabınıza **fork** edin (`https://github.com/umitunc/sporrotam`).
2. **Milestone 1** içindeki ilk issue'lardan başlayarak her görev için ayrı bir branch açın (ör. `feat/landing-page-hero`).
3. Değişikliklerinizi **Semantic Commit** (`feat:`, `fix:`, `docs:`, `chore:`) ile kaydedip bu repoya **Pull Request** açın.
4. `main` dalına doğrudan push yapılmaz; tüm PR'lar Code Review sonrası birleştirilir.
5. Hiçbir kaynak dosya **300 satırı** aşmamalıdır (SOLID ve Clean Architecture kuralları).
