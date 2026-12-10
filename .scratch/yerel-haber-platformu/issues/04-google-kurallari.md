# Google Search / News / Discover'da yerel haber için güncel kurallar

Type: research
Status: resolved
Blocked by: —

## Question

2026 sonu itibarıyla yerel bir haber sitesinin Google Search (Top Stories), Google News ve Discover'dan trafik alması için geçerli kurallar ve sinyaller neler: yapay zekâ ile üretilmiş / ölçeklenmiş içerik politikaları (scaled content abuse, site reputation abuse), helpful content / E-E-A-T, yazar ve künye sinyalleri, yapısal veri (NewsArticle), Core Web Vitals, Google News Publisher Center durumu, AI Overviews'un haber trafiğine etkisi? Otomasyon + editör modelinin cezalandırılmaması için uyulması gereken çizgi nerede?

## Answer

Bulgular: `research/google-kurallari` dalı, `research/04-google-kurallari.md` (commit a7817f4; birleştirilmez).

- **AI içerik yasak değil; ölçek ve değer cezalandırılıyor.** Scaled content abuse politikası, beslemeden/haberden kazıyıp yeniden yazmayı ve ölçeği gizlemek için çok site açmayı açıkça ihlal örneği sayıyor. AI içeriği (başlık ve meta veriler dahil) insan tarafından doğrulanmalı.
- **Google News'e başvuru yok.** Mart 2025'ten beri yayın sayfaları otomatik oluşuyor. Belirleyici olan politikalara uyum ve şeffaflık: tarih, künye, yazar, sahiplik, iletişim bilgisi.
- **Yapısal veri ve görsel.** Top Stories ve Discover için yapısal veri zorunlu değil, NewsArticle yine de öneriliyor. Discover için en az 1200 px görsel ve `max-image-preview:large` gerekiyor.
- **Şubat 2026 Discover güncellemesi** yerel içeriği öne çıkarıyor, clickbait'i cezalandırıyor ve uzmanlığı konu bazında ölçüyor. Önce ABD/İngilizce'de başladı; Türkçe için tarih açıklanmadı.
- **Favorites (Aralık 2026).** Favoriye eklenen kaynak Top Stories'te, AI Mode'da ve Discover'da öne çıkıyor. Yalnızca alan adı ya da alt alan adı düzeyinde çalışıyor → İl Ağı'nın alan adı yapısını etkiliyor.
- **AI Mode ve AI Bakışı Türkiye'de** Şubat 2026'dan beri açılıyor. Organik tıklamalar düşüyor (AI özeti çıkan aramalarda tıklama %15'ten %8'e iniyor). Kazanç alanları: son dakika yerel haber, Top Stories, Discover ve doğrudan kitle.
- **Core Web Vitals hedefleri:** LCP < 2,5 sn, INP < 200 ms, CLS < 0,1. Etkisi destekleyici, belirleyici değil.
- **Kırmızı çizgiler:**
  - Editör onayı olmadan yayın yok.
  - Hacim editör kapasitesiyle sınırlı.
  - Başka sitelerin haberi yeniden yazılmıyor.
  - Sahte yazar ya da AI persona yok.
  - Otomasyon kullanımı okura açıklanıyor.
  - İçeriği olmayan programatik ilçe sayfası yok.
  - Clickbait ve tarih tazeleme yok.
  - Sponsorlu içerik etiketleniyor.
- **Doğrulanamayanlar:** Quality Rater Guidelines'ın tam ifadeleri, Chartbeat'in −%40,2 rakamı, Discover güncellemesinin Türkçe'ye gelip gelmediği.
