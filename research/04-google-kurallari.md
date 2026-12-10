# Google Search / News / Discover'da yerel haber için güncel kurallar (Aralık 2026)

Bilet: `.scratch/yerel-haber-platformu/issues/04-google-kurallari.md`
Araştırma tarihi: 10 Aralık 2026. Önce birincil kaynaklar kullanıldı: developers.google.com/search, Search Central Blog, Google News Publisher Center Help, Google Search Status Dashboard ve blog.google. Trafik etkisi verileri sektör kaynaklarından (Reuters Institute, Pew, Chartbeat) alındı.

> Not: Google dokümantasyon sayfalarının çoğunda görünür bir "son güncelleme" tarihi yok. Tarih verilen yerlerde tarih, blog yazısından, Status Dashboard'dan ya da yardım sayfasının kendisinden geliyor.

---

## 1. 2024–2026 arasında ne değişti (zaman çizelgesi)

| Tarih | Değişiklik | Kaynak |
|---|---|---|
| 5 Mar 2024 | March 2024 core + spam update. "Helpful content" sistemi core sıralama sistemlerine katıldı. Yeni spam politikaları geldi: **scaled content abuse**, **site reputation abuse**, expired domain abuse | https://status.search.google.com/products/rGHU1u87FJnkP6W2GwMi/history |
| 12 Mar 2024 | Core Web Vitals'ta FID'in yerini **INP** aldı (eşik < 200 ms) | https://developers.google.com/search/docs/appearance/core-web-vitals |
| Nis 2024 | Publisher Center'a yeni yayın **eklenemez** oldu | https://searchengineland.com/google-publisher-center-to-stop-allowing-you-to-add-publications-439978 |
| 19 Kas 2024 | Site reputation abuse netleştirildi: "birinci taraf gözetimi" muafiyet sağlamıyor | https://developers.google.com/search/blog/2024/11/site-reputation-abuse |
| 23 Oca 2025 | Quality Rater Guidelines güncellendi. Ana içeriği büyük ölçüde otomatik/GenAI ile, emek ve özgün katkı olmadan üretilen sayfalar "Lowest" olarak değerlendiriliyor (ikincil kaynak) | https://searchengineland.com/google-quality-raters-content-ai-generated-lowest-quality-454161 |
| Mart 2025 sonu | Google News **tamamen otomatik yayın sayfalarına** geçti. Başvuru/kayıt yok; Publisher Center'dan RSS ve bölüm tanımları kullanılmıyor | https://support.google.com/news/publisher-center/answer/15898024 |
| 22 Tem 2025 | Pew araştırması: AI özeti gösterilen aramalarda klasik sonuca tıklama %8, özetsiz aramalarda %15 | https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/ |
| Oca 2026 | Reuters Institute (Chartbeat, 2.500+ site): Google organik trafiği Kas 2024 – Kas 2025 arasında küresel ölçekte **%33** düştü | https://reutersinstitute.politics.ox.ac.uk/journalism-media-and-technology-trends-and-predictions-2026 |
| 5–27 Şub 2026 | **İlk Discover'a özel core update.** Hedefler: yerel içerik, daha az clickbait, konu bazlı uzmanlık. Önce ABD/İngilizce, ardından tüm ülke ve dillere genişleme planı | https://developers.google.com/search/blog/2026/02/discover-core-update |
| 18 Şub 2026 | **AI Modu ve AI Bakışı (AI Overviews) Türkiye'de** kademeli olarak açıldı (Gemini 3) | https://blog.google/intl/tr-tr/urun-duyurulari/turkiyede-ai-modu-ve-ai-bakisi-donemi-basliyor/ |
| Mayıs 2026 | Google'ın "AI optimization guide" yayımlandı: llms.txt ve özel işaretleme gerekmiyor; sorgu varyasyonu başına sayfa üretmek scaled content abuse | https://developers.google.com/search/docs/fundamentals/ai-optimization-guide |
| 27 May 2026 | Preferred Sources AI Overviews ve AI Mode'a da taşındı. "Highly Cited" rozeti yaygınlaştı | https://blog.google/products-and-platforms/products/search/original-high-quality-content-search/ |
| 3 Haz 2026 (tüm siteler: 31 Ağu 2026) | Search Console'a "Search Generative AI performance" raporları eklendi (AI Overviews/AI Mode gösterimleri; Aralık'ta tıklama ve CTR de eklendi) | https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports |
| 30 Eki 2026 | IETF AIPREF tabanlı ortak "AI eğitim" robots.txt token'ı duyuruldu (2027'de devreye girecek; Search sıralamasını etkilemiyor) | https://developers.google.com/search/blog/2026/10/ai-training-control |
| 1 Ara 2026 | Preferred Sources ile Discover "Follow" özelliği **Favorites** adı altında birleşti. Top Stories, AI özellikleri ve Discover'da geçerli | https://developers.google.com/search/blog/2026/12/the-ai-search-conversation , https://developers.google.com/search/docs/appearance/preferred-sources |
| Kas–Ara 2026 | November 2026 core update (10–24 Kas), December 2026 core update (24 Kas'ta önceden duyuruldu), December 2026 spam update (8–9 Ara) | https://status.search.google.com/products/rGHU1u87FJnkP6W2GwMi/history |

Ritim konusunda bir not: 2026'da en az 3 core ve 4 spam güncellemesi yayımlandı. Ölçek ve kalite sinyalleri yılda birkaç kez yeniden değerlendiriliyor, yani "bir kere geçtik" diye bir durum yok.

---

## 2. Spam politikaları: otomasyon modelini doğrudan ilgilendirenler

Kaynak: https://developers.google.com/search/docs/essentials/spam-policies

### Scaled content abuse (ölçeklenmiş içerik istismarı)
- Tanım: "many pages are generated for the primary purpose of manipulating search rankings and not helping users". Politika, içeriğin **nasıl üretildiğinden bağımsız** ("no matter how it's created") uygulanıyor.
- Bizi doğrudan ilgilendiren örnekler:
  - "Using generative AI tools or other similar tools to generate many pages without adding value for users"
  - "Scraping feeds, search results, or other content to generate many pages (including through automated transformations like synonymizing, translating, or other obfuscation techniques), where little value is provided to users"
  - "Stitching or combining content from different web pages without adding value"
  - "Creating multiple sites with the intent of hiding the scaled nature of the content"
- **Yorum:** Ajans haberini (AA/İHA/DHA) ya da başka sitelerin haberini yapay zekâyla "eş anlamlılarla yeniden yazmak", politika metninde açıkça sayılan ihlal örneği. İl Ağı'nda aynı içeriği birden çok alan adına dağıtmak da "multiple sites ... hiding the scaled nature" riskini taşıyor.

### Site reputation abuse
- Politika, üçüncü taraf içeriğin ev sahibi sitenin sıralama sinyallerinden yararlanmak için yayımlanmasını hedefliyor. Ancak "Wire service or press release service sites", "News publications that have syndicated news content from other news publications" ve köşe yazıları gibi editoryal işler açıkça **ihlal sayılmıyor**.
- 19 Kas 2024 netleştirmesi: "no amount of first-party involvement alters the fundamental third-party nature of the content"; içeriği alt dizine taşımak da politikayı atlatma girişimi sayılabilir (https://developers.google.com/search/blog/2024/11/site-reputation-abuse).
- **Yorum:** Haber sitesi için asıl risk, ileride kurulacak "sponsorlu içerik / tanıtım yazısı / kupon-bahis" alt bölümleri. Ajans ya da bülten içeriği tek başına bu politikaya takılmıyor. Ölçek sorunu ise scaled content abuse kapsamında değerlendiriliyor.

### Quality Rater Guidelines (Ocak 2025 ve sonrası)
- Ana içeriği otomatik ya da GenAI araçlarıyla, emek ve özgün katkı olmadan üretilen sayfalar "Lowest" alıyor. Ancak "GenAI kullanmak tek başına kaliteyi belirlemez" (ikincil kaynak: https://searchengineland.com/google-quality-raters-content-ai-generated-lowest-quality-454161 ; orijinal PDF ayrıca doğrulanmalı).

---

## 3. Yapay zekâ ile üretilmiş içerik ve helpful content / E-E-A-T

Kaynaklar: https://developers.google.com/search/docs/fundamentals/using-gen-ai-content , https://developers.google.com/search/docs/fundamentals/creating-helpful-content

- **Yasak değil, gözetim şart:** "It is critical to manually factcheck and review all AI-generated content for accuracy". Bu inceleme başlık, meta açıklama, yapısal veri ve görsel alt metnini de kapsıyor.
- **Emek ölçütü:** "using generative AI to produce large amounts of text without manual oversight or curation" Google'ın tanımında "düşük emek" sayılıyor.
- **Who / How / Why çerçevesi:**
  - *Who:* "strongly encourage adding accurate authorship information, such as bylines". **Uydurma yazar profilleri** (AI üretimi portre, sahte unvan) Google'a göre aldatma sayılıyor.
  - *How:* "Is the use of automation, including AI-generation, self-evident to visitors through disclosures or in other ways?" Okurun "bu nasıl üretildi?" diye sorması beklenen yerlerde açıklama yapılması öneriliyor.
  - *Why:* İçerik öncelikle insanlara yardım etmek için üretilmeli. Ana amacı sıralama manipülasyonu olan otomasyon spam sayılıyor.
- **E-E-A-T:** "trust is most important". E-E-A-T tek bir sıralama faktörü değil, birden çok sinyalin bileşimi. YMYL konularında (sağlık, finans, güvenlik; deprem ve afet haberleri de buna yakın) ağırlığı daha yüksek.

### Haber özelinde "topic authority"
- Google, yerel ve konu bazlı otoriteyi şu sinyallerle ölçüyor: yere ya da konuya özgü yayın olmak, **özgün habere (ilk haber veren olmaya) yapılan atıflar**, "Highly Cited" etiketi, yüksek kaliteli habercilik geçmişi (https://developers.google.com/search/blog/2023/05/understanding-news-topic-authority).
- Şubat 2026 Discover güncellemesi de uzmanlığı **konu bazında** değerlendiriyor ("a local news site with a dedicated gardening section could have established expertise in gardening").
- **Yorum:** Yeniden yazılmış bülten haberleri özgün habercilik sinyali üretmiyor. İlçe ilçe özgün haber (editör ve muhabir ağı) üretmek, bu sinyalin neredeyse tek kaynağı.

---

## 4. Google News: nasıl girilir (2026 durumu)

- **Başvuru yok.** "Content from publishers that adheres to our content policies is automatically eligible". Yayın sayfaları Mart 2025'ten beri otomatik üretiliyor ve "Some publications may not have an automatically-generated landing page" (https://support.google.com/news/publisher-center/answer/15898024).
- Publisher Center artık yalnızca News Showcase ve Reader Revenue Manager için logo ve ülke ayarlarında kullanılıyor. RSS, bölüm ve logo özelleştirmesi kaldırıldı.
- Sıralama faktörleri: "relevance, prominence, authoritativeness, freshness, location, and language".
- **Google News politikaları — şeffaflık** (https://support.google.com/news/publisher-center/answer/6204050): "Clear dates and bylines", "Information about the authors, publication, and publisher", "Information about the company or network behind the content", "Contact information". Sponsorlu içerik açıkça işaretlenmeli ve editoryal içerikten fazla olmamalı. Tekrarlanan ya da ciddi ihlaller siteyi haber yüzeylerinden çıkarabiliyor.
- **Makale sayfası teknik kuralları** (https://support.google.com/news/publisher-center/answer/9607104):
  - Görünür tarih **ve saat** zorunlu. Önemli bir ekleme yapmadan "yapay tazeleme" (tarih güncelleme) yasak.
  - Başlık `<h1>` içinde ve `<title>` ile uyumlu olmalı: 2–22 kelime, en az 10 karakter. Yapısal veride headline ≤ 110 karakter.
  - Her sayfa en az bir statik metin bağlantısıyla erişilebilir olmalı. Kısa yönlendirme zincirleri ve 301 kullanılmalı.
  - Başlık ile gövde arasında fazladan metin olmamalı. Künye/tarih ilk cümleden ayrı durmalı.
  - Google News sitemap girdilerinde `<publication_date>` olmalı.
- **Google News AI özellikleri ve lisans:** News AI Pilot ve Showcase ortaklıkları var (https://support.google.com/news/publisher-center/answer/19014848). Yeni ve küçük bir yayının bunlara erken girmesi gerçekçi değil. Ortak olmayan yayınlar aynı sıralama kriterleriyle değerlendiriliyor.

---

## 5. Top Stories

- Top Stories için **işaretleme şartı yok**: "there's no markup requirement to be eligible for Google News features like Top stories" (https://developers.google.com/search/docs/appearance/structured-data/article). AMP de gerekmiyor.
- Belirleyici olanlar: tazelik, yerel ve konu otoritesi, Google News politikalarına uyum, sayfa deneyimi.
- **Favorites** (eski adıyla Preferred Sources): Okurun favoriye eklediği siteler Top Stories'te ve AI Overviews/AI Mode destek bağlantılarında "Favorite" rozetiyle daha sık çıkıyor. Tüm dillerde kullanılabiliyor. Yalnızca alan adı ya da alt alan adı düzeyinde çalışıyor, **alt dizinler uygun değil**. Google'a göre okurlar favori kaynağa 2 kat daha fazla tıklıyor ve kullanım 2026'da 7 kattan fazla arttı (https://developers.google.com/search/docs/appearance/preferred-sources , https://developers.google.com/search/blog/2026/12/the-ai-search-conversation).
  - Uygulama: `publisher.js` ve `<div google-favorites-btn>`, ya da `https://www.google.com/preferences/favorites?q=alanadi` derin bağlantısı.

---

## 6. Discover

Kaynak: https://developers.google.com/search/docs/appearance/google-discover

- Ayrıca bir uygunluk şartı yok. Dizine eklenmiş ve politikalara uyan içerik uygun sayılıyor, ama gösterim garantisi yok.
- Görsel: **en az 1200 px genişlik**, 300.000 pikselin üzerinde, 16:9 oran; `max-image-preview:large`; `og:image` ya da schema ile temsil edici görsel. Logo ve yazı ağırlıklı görsel kullanılmamalı.
- Clickbait, yanıltıcı önizleme ve sansasyon (morbid merak, öfke) kullanılmamalı. Discover politikalarının ihlali "Discover manual action" ile sonuçlanabiliyor.
- **Şubat 2026 Discover core update:** "Showing users more locally relevant content from websites based in their country", daha az clickbait, konu bazlı uzmanlık. Önce ABD/İngilizce'de başladı. Google "tüm ülke ve dillere genişletme" planını duyurdu, Türkiye/Türkçe için ayrı bir tarih **açıklanmadı** (https://developers.google.com/search/blog/2026/02/discover-core-update , https://status.search.google.com/incidents/mYbNTqV1ytDc2fA8hUz4).
- Google'a göre Discover trafiği dalgalı ve arama trafiğinin "tamamlayıcısı". Android'in güçlü olduğu Türkiye gibi pazarlarda Discover, haber trafiğinin büyük kısmını getirebiliyor (Reuters Institute 2026, Discover trafiğinin de düştüğünü not ediyor).
- **Yorum:** Discover ve yerel içerik, Sakarya odaklı bir yayın için büyük fırsat. Buna karşılık sansasyonel başlık atan otomasyon en hızlı cezalandırılan davranış.

---

## 7. Yapısal veri (NewsArticle)

Kaynak: https://developers.google.com/search/docs/appearance/structured-data/article

- Zorunlu bir özellik yok. Önerilenler: `headline`, `image` (birden çok yüksek çözünürlüklü görsel, 16x9 / 4x3 / 1x1 oranlarında, ≥ 50K piksel), `datePublished`, `dateModified` (ISO 8601, **saat dilimiyle**, örn. `+03:00`), `author` (`Person`/`Organization`, `name` alanında yalnızca ad, `url` ya da `sameAs` ile yazar sayfası). Her yazar ayrı bir `author` girdisi olmalı.
- Google News önerisi ayrıca `isAccessibleForFree` ve `author.url` içeriyor.
- GenAI arama özellikleri için özel bir schema gerekmiyor (https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).

---

## 8. Core Web Vitals

Kaynak: https://developers.google.com/search/docs/appearance/core-web-vitals

- Eşikler: **LCP < 2,5 sn**, **INP < 200 ms** (12 Mart 2024'ten beri FID'in yerine), **CLS < 0,1**.
- Google bunları "highly recommend" ediyor ve core sistemlerin ödüllendirdiği şeyle uyumlu olduğunu söylüyor. Ağırlığı açıklanmadı. CWV belirleyici değil, ama haber sitelerindeki reklam kaynaklı CLS ve INP sorunları Discover ve Top Stories rekabetinde dezavantaj yaratıyor.

---

## 9. AI Overviews / AI Mode ve haber trafiği

- **Türkiye'de durum:** AI Modu ve AI Bakışı 18 Şubat 2026'dan beri kademeli olarak açılıyor (https://blog.google/intl/tr-tr/urun-duyurulari/turkiyede-ai-modu-ve-ai-bakisi-donemi-basliyor/).
- **Google'ın resmi tutumu:** GenAI özellikleri "core Search ranking and quality systems" üzerine kurulu. Destek bağlantısı olarak görünmek için sayfanın dizinde ve snippet'e uygun olması ve Search Console'daki "Search generative AI" ayarında sitenin dahil olması yeterli. llms.txt ve "AEO/GEO hileleri" etkisiz. Sorgu varyasyonu başına sayfa üretmek scaled content abuse sayılıyor (https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).
- **Kontroller** (https://developers.google.com/search/docs/fundamentals/gen-ai-controls):
  - Search Console "Search generative AI" kontrolü: AI Overviews/AI Mode'da (ve Discover GenAI'da) grounding ve gösterimi yönetiyor. Diğer arama sonuçları için **sıralama sinyali değil**.
  - `Google-Extended`: Gemini gibi ürünlerde eğitim ve grounding'i yönetiyor. Search'ü etkilemiyor.
  - `nosnippet` / `data-nosnippet`: AI Overviews girdisini engelliyor, ama klasik snippet'i de kapattığı için trafik kaybı riski taşıyor (bu son kısım çıkarım).
- **Trafik etkisi (sektör verisi):**
  - Pew (Tem 2025, ABD): AI özeti çıkan aramalarda tıklama %8, çıkmayanlarda %15. Özetteki bağlantıya tıklama yalnızca %1. 10 kelime ve üzeri sorgularda özet çıkma oranı %53 (https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/).
  - Reuters Institute / Chartbeat (Oca 2026): Google organik trafiği küresel %33, ABD'de %38 düştü. Bunun ne kadarının AI Overviews'tan kaynaklandığı belirsiz. Yayıncılar 3 yılda %40'ın üzerinde düşüş bekliyor. Yerel haber "en çok sarsılan" sektörler arasında (https://reutersinstitute.politics.ox.ac.uk/journalism-media-and-technology-trends-and-predictions-2026).
  - Chartbeat 2026 Publisher Playbook (ikincil aktarım, doğrulanmadı): Tem 2025 – Tem 2026 arasında Google arama yönlendirmeleri −%40,2. Küçük yayıncılar 2 yılda arama trafiğinin yaklaşık %60'ını kaybetti (Axios/Chartbeat aktarımı, https://ppc.land/small-publishers-lost-60-of-search-traffic-as-ai-reshapes-the-web/).
- **Yorum:** En çok trafik kaybeden içerik "emtia" bilgi: nöbetçi eczane, hava durumu, genel açıklamaların özeti, "X nedir" türü sayfalar. AI özeti bu soruları kendisi cevaplıyor. Son dakika yerel haber, Top Stories, Discover ve Favorites ise AI özetinin en zayıf olduğu alanlar. Yerel yayının trafik stratejisi bu yüzeylere ve doğrudan kitleye (favori, bildirim, WhatsApp kanalı, bülten) dayanmalı.

---

## 10. Çizgi nerede? Sentez

Google'ın kuralı "AI yasak" değil. Kural şu: **amaç sıralama manipülasyonu olmamalı, her sayfa okura değer katmalı, ölçek emeğin önüne geçmemeli, kim/nasıl şeffaf olmalı.** Somut olarak:

| Kabul edilebilir (savunulabilir) | Ceza riski yüksek |
|---|---|
| Resmî duyurunun (valilik, belediye, AFAD, SASKİ vb.) editör onayıyla, kaynak gösterilerek, yerel bağlam eklenerek habere dönüştürülmesi | Duyuruların ya da başka sitelerin haberlerinin onaysız, toplu biçimde yeniden yazılıp yayımlanması |
| Ajans abonelik içeriğinin lisanslı olarak, ajans adıyla yayımlanması (syndication "news publications ... syndicated" kapsamında ihlal değil) | Ajans ya da rakip haberini "eş anlamlılarla" yeniden yazıp özgünmüş gibi sunmak (politika metnindeki örnek) |
| Haber başına gerçek bir insan editörün künyesi ve "AI destekli hazırlandı, editör tarafından doğrulandı" açıklaması | Uydurma yazar persona'ları, AI portreleri, sahte muhabir isimleri |
| Günde yönetilebilir hacim (editörün gerçekten okuyabildiği kadar) | Editör kapasitesinin çok üstünde sayfa sayısı (16 ilçe × şablon × konu kombinasyonu) |
| İlçe sayfalarının gerçek haber akışıyla dolması | Boş ya da şablon ilçe/konu sayfaları, "Sakarya X ilçesinde Y" türünden programatik sayfalar |
| Kendi alan adı ya da alt alan adıyla İl Ağı (her ilin özgün içeriği varsa) | Aynı içeriği birden çok alan adına kopyalayıp ölçeği gizlemek |
| Önemli bir güncelleme olduğunda `dateModified` değiştirmek | Değişiklik yokken tarihi tazelemek (Google News kuralı) |
| Bilgilendirici ve doğru başlık | Clickbait ve sansasyon (Discover'da doğrudan cezalandırılıyor) |

---

## Otomasyon + editör modeli için kırmızı çizgiler

1. **Editör onayı olmadan hiçbir içerik yayımlanmaz.** Otomasyon yalnızca taslak üretir. Başlık, meta açıklama, görsel alt metni ve yapısal veri de insan incelemesinden geçer (Google: "manually factcheck and review all AI-generated content", metadata dahil).
2. **Hacim editör kapasitesine bağlıdır.** Tek editörün günde gerçekten okuyup doğrulayabileceği sayının üzerinde yayın yapılmaz. "Many pages ... without adding value" scaled content abuse'un tanımı.
3. **Başka yayınların haberi yeniden yazılmaz.** Kaynak yalnızca birincil resmî açıklamalar ve lisanslı ajans içeriği olabilir. Ajans içeriği ajans adıyla ve lisansla yayımlanır, "özgünleştirme" yapılmaz.
4. **Sahte yazar yok.** Künyede yalnızca gerçek kişiler (editör, sorumlu müdür, ileride muhabirler) ya da kurumsal imza ("[Yayın] Haber Merkezi") yer alır. AI persona'sı ve AI portresi kullanılmaz.
5. **Otomasyon kullanımı açıklanır.** Haber altında süreç notu ve bir "Yapay zekâ kullanım ilkeleri" sayfası bulunur (Google "How" sorusu).
6. **Programatik ya da şablon sayfa üretilmez.** İçeriği olmayan ilçe×konu×tarih sayfaları dizine açılmaz (gerekirse `noindex`).
7. **Clickbait ve sansasyon yok.** Başlık şablonları "öfke/merak" kalıplarına izin vermez. Bu kural, özellikle Discover'ın Şubat 2026 güncellemesi açısından kritik.
8. **Yapay tazeleme yok.** `dateModified` yalnızca önemli bir içerik değişikliğinde güncellenir.
9. **Sponsorlu ya da tanıtım içeriği** açıkça etiketlenir, editoryal içerikten az tutulur ve "third-party içerik deposu" (kupon, bahis, rehber) alt bölümleri açılmaz (site reputation abuse).
10. **İl Ağı'nda aynı metin birden çok alan adına kopyalanmaz.** Her ilin yayını kendi özgün içeriğiyle büyür.
11. **YMYL haberlerinde** (afet, sağlık, ekonomik duyurular) otomasyon yalnızca taslak üretir ve kaynak bağlantısı zorunludur.

---

## Ürün gereksinimlerine yansıyanlar

**İçerik iş akışı (CMS)**
- Durum makinesi: `taslak (otomasyon) → editör incelemesi → yayın`. Otomatik yayın modu bulunmamalı ya da varsayılan olarak kapalı olmalı.
- Her içerikte kaynak kaydı tutulmalı: kaynak türü (resmî duyuru / ajans / özgün / okur ihbarı), kaynak URL'si, lisans. Ajans içeriği için ajans imzası otomatik eklenmeli.
- Onaylayan editörün kimliği ve onay zaman damgası saklanmalı. Gerekirse sayfada "Editör: X" olarak gösterilmeli.
- Benzerlik kontrolü yapılmalı: taslağın kaynak metne ve diğer yayınların haberlerine benzerlik skoru hesaplanmalı (synonymizing tespiti için).
- Günlük yayın kotası ve editör yükü paneli olmalı. Hacim, onay kapasitesiyle sınırlanmalı.
- Başlık linter'ı: 2–22 kelime, ≤ 110 karakter, tarih ya da saat içermeyen başlık; clickbait kalıp listesi uyarısı.
- `dateModified` yalnızca "önemli güncelleme" işaretlendiğinde değişmeli. Güncelleme notu sayfada görünmeli.

**Şeffaflık sayfaları ve künye**
- Yazar sayfaları (`/yazar/ad-soyad`): gerçek kişi, biyografi, iletişim, `sameAs` bağlantıları.
- Künye, hakkımızda, sahiplik/şirket bilgisi, iletişim, düzeltme politikası, "Yapay zekâ kullanım ilkeleri" sayfası (Google News şeffaflık maddeleri).
- Haber altında süreç notu bileşeni ("Bu haber [kaynak] açıklamasından yararlanılarak AI destekli hazırlanmış, editör tarafından doğrulanmıştır").
- Sponsorlu içerik etiketi ve ayrı bir şablon.

**Teknik SEO**
- Her makalede `NewsArticle` JSON-LD: `headline`, birden çok `image` (16x9 / 4x3 / 1x1), `datePublished`/`dateModified` (+03:00), `author` (Person + url), `publisher`, `isAccessibleForFree`.
- Google News sitemap'i (`<publication_date>`), normal sitemap ve statik bağlantılarla erişilebilir arşiv ve ilçe sayfaları.
- Görünür tarih ve saat, `<h1>` ile `<title>` uyumu, başlık ile gövde arasında araya giren metin olmaması.
- Görsel hattı: en az 1200 px genişlik, 16:9 kırpım, `max-image-preview:large` robots meta, `og:image`. Logo ya da yazılı görsel kapak olarak kullanılmamalı. AI üretimi görsel kullanılacaksa IPTC `TrainedAlgorithmicMedia` metadata'sı ve görünür etiket eklenmeli.
- Core Web Vitals bütçesi: LCP < 2,5 sn, INP < 200 ms, CLS < 0,1. Reklam alanları için sabit yükseklik ayrılmalı ve CI'da Lighthouse/CrUX izlenmeli.
- İçeriği olmayan ilçe/etiket sayfaları otomatik olarak `noindex` olmalı.
- İl Ağı mimarisi: her il için ayrı alan adı ya da alt alan adı (Favorites alt dizinleri desteklemiyor). Aynı içeriğin iller arasında kopyalanmasını engelleyen kural olmalı.

**Kitle ve ölçüm**
- Favorites butonu (`publisher.js`) ve derin bağlantının (`google.com/preferences/favorites?q=...`) site, bülten ve sosyal medyada kullanılması.
- Search Console: Performance (Search, Discover, News), Search Generative AI raporu, manuel işlemler takibi. Bunlar için bir platform paneli entegrasyonu (Search Console API GenAI verisi, Ara 2026).
- Trafik bağımlılığını azaltmak için doğrudan kanallar: web push, WhatsApp kanalı, e-posta bülteni.
- AI kontrolleri ayar olarak bulunmalı: Search Console GenAI ayarı, `Google-Extended` ve 2027'deki AIPREF token'ı. Varsayılan öneri, AI Overviews'tan çıkmamak (görünürlük kaybı) ve eğitim tercihini kiracının belirlemesi.

**Operasyon**
- Editörün günlük kapasitesine göre yayın planı yapılmalı. Özgün içerik payı (ilçe haberi, fotoğraf, yerinde haber) hedef olarak izlenmeli. "Highly Cited" ve konu otoritesi yalnızca özgün haberle oluşuyor.
- Core ve spam güncellemesi takvimi (Status Dashboard) izlenmeli ve güncellemelerden sonra trafik analizi yapılmalı.

---

## Belirsizlikler / doğrulanması gerekenler
- Şubat 2026 Discover güncellemesinin Türkiye ve Türkçe için devreye girip girmediği resmî olarak açıklanmadı.
- Quality Rater Guidelines'ın 2025–2026 sürümlerindeki tam ifadeler ikincil kaynaklardan alındı. Orijinal PDF kontrol edilmeli.
- Chartbeat 2026 Playbook'taki −%40,2 rakamı ikincil aktarımdan geliyor.
- Google'ın sendikasyon (rel=canonical ve noindex) kılavuzunun güncel hâli bu araştırmada birincil kaynaktan doğrulanamadı. Ajans içeriği için kanonik stratejisi ayrıca netleştirilmeli.
