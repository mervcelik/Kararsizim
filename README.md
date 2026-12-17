# Kararsızım

**Sen sor, kalabalık karar versin.**

Kararsızım, kullanıcıların kararsız kaldıkları konuları 2–5 seçenekli küçük anketlere dönüştürüp kalabalığa danıştığı bir web uygulamasıdır. "Bu akşam sinema mı, restoran mı?" diye sorarsın, herkes oy verir, sonuç anında görünür.

> *A small polling web app where people turn their indecisions into quick polls and let the crowd decide. Built with Django and PostgreSQL (Supabase), deployed on Vercel.*

> ⏸️ **Canlı demo şu an durduruldu.** Uygulama Vercel + Supabase üzerinde yayındaydı (`kararsizim-tawny-tau.vercel.app`). Ücretsiz katmanda kullanılmadığı için proje duraklatıldı. Kodu yerelde birkaç dakikada çalıştırabilirsin (aşağıya bak).

---

## Özellikler

- **Anket akışı:** Yeni, Popüler (son 7 günün oyları) ve Kapananlar sekmeleri, sayfalama
- **Üyeliksiz oy:** Ziyaretçiler giriş yapmadan oy verebilir; bir kişi bir ankete bir kez oy verir
- **Gizli sonuç:** Oy vermeden önce yüzdeler gizlidir (sürü etkisini kırmak için); oy verince sonuç çubukları animasyonla dolar
- **Karar çubuğu ve kararsızlık rozeti:** "Kalabalık da kararsız", "Az farkla önde", "Karar net"
- **Anket yönetimi:** 2–5 seçenekli anket oluşturma, kapatma ve silme; kullanıcı başına günlük 10 anket sınırı
- **Kayıt / giriş:** Kullanıcı adı + e-posta + parola; e-posta hiçbir sayfada görünmez
- **JavaScript kapalıyken de çalışır:** Form gönderimi ve oy verme progressive enhancement ile yapılır
- **Erişilebilirlik:** Klavye ile tam kullanım, görünür odak, `aria-live` sonuç bölgesi, `prefers-reduced-motion` desteği, 360px'e kadar mobil uyum

## Teknolojiler

| Katman | Teknoloji |
|---|---|
| Backend | Python, Django 6 (template'ler dahil, ayrı API katmanı yok) |
| Veritabanı | PostgreSQL (Supabase), psycopg 3, dj-database-url |
| Frontend | HTML, CSS (tasarım token'ları), Vanilla JavaScript |
| Statik dosyalar | WhiteNoise |
| Deployment | Vercel (Serverless Python, Frankfurt) |
| Test | Django test framework — 90 test |

## Mimari ve teknik notlar

- **İnce view'lar:** Yazma iş mantığı `services.py`, okuma sorguları `selectors.py` içinde
- **Yarış durumuna dayanıklı oylama:** `transaction.atomic()` + `F()` ifadeleri ve veritabanı unique kısıtı; aynı anda iki sekmeden verilen ikinci oy `409` alır
- **N+1 yok:** `select_related` / `prefetch_related`; ana sayfanın sorgu sayısı testlerle sabitlenmiş
- **Anonim oy kimliği:** Session'da saklanan `voter_key`; giriş yapınca anonim oy kullanıcıyla eşleşmeye devam eder
- **Hız sınırı (`throttle` uygulaması):** Sayaçlar veritabanında sabit pencerelerle tutulur (serverless örnekler belleği paylaşmaz). Ham IP saklanmaz, IP'nin HMAC'i kullanılır. IPv4 için gevşek (CGNAT, okul Wi-Fi'ı), IPv6 /64 blokları için sıkı sınırlar; kayıtta honeypot alanı
- **Supabase güvenliği:** Uygulama Supabase'i yalnızca Postgres olarak kullanır. Data API'ye karşı tüm tablolarda RLS açılıp `anon`/`authenticated` rolleri kilitlenir (`lock_public_tables` komutu)
- **Serverless + bağlantı havuzu:** Transaction pooler, `CONN_MAX_AGE=0`, sunucu taraflı cursor'lar kapalı

## Yerelde çalıştırma

```bash
git clone https://github.com/mervcelik/Kararsizim.git
cd Kararsizim
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # DATABASE_URL boş kalırsa SQLite kullanılır
python manage.py migrate
python manage.py seed_demo       # örnek kullanıcılar, anketler ve oylar
python manage.py runserver
```

Testler:

```bash
python manage.py test
```

Supabase ve Vercel'e kurulum adımları için: [`docs/DEPLOY.md`](docs/DEPLOY.md)

## Geliştirme süreci

Proje, [`docs/PROJECT.md`](docs/PROJECT.md) dosyasındaki teknik şartnameye göre fazlar halinde geliştirildi: iskelet → veri modeli → kimlik doğrulama → anketler → oylama → arayüz → deployment → sertleştirme. Her fazın kabul kriterleri doğrulanıp commit'lendi. Kodlama sürecinde yapay zekâ destekli geliştirme aracı olarak **Claude Code** kullanıldı; şartname, mimari kararlar ve kabul kontrolleri bana aittir.

## Geliştirici

**Merve Çelik** — [LinkedIn](https://www.linkedin.com/in/merveclk) · [GitHub](https://github.com/mervcelik)
