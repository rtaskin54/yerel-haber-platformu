# Türkiye'de haber sitesi yazılımı pazarı

Bilet: `.scratch/yerel-haber-platformu/issues/02-haber-yazilimi-pazari.md`
Araştırma tarihi: **10 Aralık 2026**. Fiyatlar aksi belirtilmedikçe bu tarihte satıcı sitesinden okunmuştur. KDV hariç olarak verilmiştir; satıcı açıkça belirtmediyse "KDV ?" notu düşülmüştür.
İşaretler: **[satıcı]** satıcının kendi beyanı (doğrulanmadı), **[forum]** kullanıcı yorumu (anekdot), **[tahmin]** bizim çıkarımımız.

## Özet

- Pazar üç katmanlı: (1) **yönetilen, kapalı kaynak "haber yazılımı" firmaları** (TE Bilişim, CM Bilişim, Daktilo, Gazisoft), (2) **tek seferlik lisanslı PHP scriptler** (Tumeva, haberyazilimi.com/Turkticaret), (3) **WordPress haber temaları** (yerli Kanews/Kan Themes; global Newspaper/tagDiv vb.).
- Fiyat yelpazesi çok geniş: WordPress teması **₺3.500–6.500 tek sefer**, Gazisoft **₺1.500 kurulum + ₺300–500/ay**, TE Bilişim **₺40.000–80.000 lisans + ₺2.700/ay'dan başlayan hizmet bedeli**.
- "Ajans botu" (AA/DHA/İHA içerik çekme), AMP, Google News uyumu ve **BİK/ilan.gov.tr uyumu** artık **masa başı (temel) özellik**. Yapay zekâ (AI) desteği 2025–2026'da hızla yaygınlaştı (Tumeva, Kanews, haberyazilimi.com, TE Nova AI). AI çoğunlukla "kendi API anahtarını getir" modeliyle sunuluyor.
- **Çok site / il ağı yönetimini** ürün özelliği olarak öne çıkaran yerli satıcı bulunamadı. Lisanslar alan adı başına satılıyor.
- Sakarya'da örneklenen yerel sitelerde **TE Bilişim** (Sakarya Gazetesi, Bizim Sakarya) ve **Gazisoft** (Sakarya'dan Haber) altyapısı görüldü. Daktilo da "Sakarya'dan Haber" referansını gösteriyor.
- Yaygın şikâyetler: sunucu/barındırma ücretlerinin sonradan artması, satıcıya kilitlenme (veri/sunucu verilmemesi), yıllık güncelleme ücretleri ve küçük müşteriye zayıf destek.

## Karşılaştırma tablosu

| Satıcı / ürün | Model | Fiyat (tarih) | Otomatik içerik | AI | AMP / hız | Çok site | BİK uyumu | Teknoloji | Kaynak |
|---|---|---|---|---|---|---|---|---|---|
| **TE Bilişim – Nova** | Kapalı kaynak, yalnız TE sunucusunda barındırılır | Lisans **Lite ₺40.000 / Full ₺80.000** (tek sefer, alan adı başına) + **₺2.700/ay** hizmet bedeli (5 GB disk, 50 GB trafik dahil). Trafik/disk aşımı ayrıca ücretlendirilir. Mobil uygulama ek ücretli: liste ₺80.000, kampanyada ₺50.000 (Ara 2026) | AA/DHA/İHA ajans botları, gazete manşetleri, namaz/hava/piyasa verisi | "Nova AI" kontrol eklentisi [satıcı] | Tüm haberlerde otomatik AMP, CDN | Belirtilmemiş | BİK uyumlu, resmî ilan siteleri için pazarlanıyor [satıcı] | Belirtilmemiş | [tebilisim.com](https://www.tebilisim.com/), [haber-yazilimi](https://www.tebilisim.com/haber-yazilimi) |
| **Gazisoft Haber Yazılımı v8** | Yönetilen abonelik (SaaS benzeri) | Kurulum **₺1.500** + aylık **Eko ₺300 / Pro ₺400 / Süper ₺500** (trafik kademesi: 30 bin / 100 bin / 300 bin ziyaretçi). Yıllık ödemede "2 ay hediye" (Ara 2026) | 10 ajans entegrasyonu + özel RSS botu | Belirtilmemiş | Hız/AMP belirtilmemiş; IndexNow, WebP var | Belirtilmemiş | Belirtilmemiş | PHP 8.x | [gazisoft.com](https://www.gazisoft.com/) |
| **Tumeva** | Tek seferlik lisans + sunucu | **Basic ₺10.000 / Pro ₺20.000 / Premium ₺30.000 / Full ₺60.000** (kampanya, tek sefer, KDV hariç). İlk yıl sunucu ücretsiz. Sonrası ₺800–2.400 (sayfada hem "aylık" hem "yıllık" yazıyor, çelişkili) (Ara 2026). 2025'te forumda "₺7.500" anılmıştı | Ajans botları (Pro+), yeniden yazarak yayın | Pro+: OpenAI, Claude, Gemini vb. Kendi API anahtarı ya da Tumeva AI kredisi | Tüm paketlerde AMP, WebP, Cloudflare önbellek/R2, Redis | Belirtilmemiş | Premium+ (resmî ilan, sayaç) | Tailwind, Alpine.js, Redis, Cloudflare, Algolia, PWA | [tumeva.com](https://www.tumeva.com/), [R10 2025](https://www.r10.net/ucretli-script-istek/4578713-haber-scripti-ariyorum.html) |
| **haberyazilimi.com (Turkticaret.Net)** | Tek seferlik lisans | **Standart ₺24.000 / VIP ₺40.000** (tek sefer, Ara 2026) | Belirtilmemiş | AI içerik oluşturucu (iki pakette) | AMP belirtilmemiş | Belirtilmemiş | VIP'de "Basın İlan uyumluluğu" | Belirtilmemiş | [haberyazilimi.com](https://www.haberyazilimi.com/) |
| **Kan Themes – Kanews (WordPress)** | Tek seferlik tema lisansı, kendi hostingin | **Ekonomik ₺3.500 (1 site) / Standart ₺4.500 (2) / Avantaj ₺5.500 (3) / Ultra ₺6.500 (5) / 200 lisans ₺15.500**. Yıllık yenileme yok. Destek 6–24 ay (Ara 2026) | RSS "Haber Botu", MCP tabanlı "Kanews Agent" | KAI: OpenAI, Gemini, Claude, Grok. Kendi API anahtarın | AMP. PageSpeed 99/98 hedefi, "skor garantisi yok" | Çok lisanslı paketler var (ağ yönetimi değil) | ilan.gov.tr şablonu, Basın İlan No, BİK künye | WordPress, IonCube şifreli `functions.php` | [kanthemes.com/kanews](https://www.kanthemes.com/kanews/) |
| **CM Bilişim – CMNews** | Kapalı kaynak, teklif usulü | Listelenmemiş (teklif). Forumda "diğerlerine göre çok pahalı, yıllık güncelleme ücreti var" [forum, 2024] | Belirtilmemiş | Belirtilmemiş | Belirtilmemiş | Belirtilmemiş | Belirtilmemiş | Belirtilmemiş | [cmbilisim.com](https://www.cmbilisim.com/), [R10 2024](https://www.r10.net/sorum-var/4047648-hangi-haber-yazilimini-sizce-secmeliyim.html) |
| **Daktilo** | Yönetilen, ücretsiz deneme | Fiyat sayfası otomatik erişime kapalı (403). "Güncellemeler için ödeme yok" [satıcı]. Forumda "sunucu ücreti yazılımdan ayrı" [forum, 2024] | "Robot editörler" + zamanlama, e-postadan habere dönüştürme | Açıkça yok | Belirtilmemiş | Belirtilmemiş | Belirtilmemiş | Belirtilmemiş | [daktilo.com](https://www.daktilo.com/) |
| **Newspaper (tagDiv, global WP)** | Tek seferlik tema | **$59** regular lisans, 6 ay destek, 12 aya uzatma ~$17,6 (Ara 2026). 157 bin+ satış | Yok (eklentiyle) | Yok (eklentiyle) | AMP eklentisi | Hayır | Hayır | WordPress | [themeforest](https://themeforest.net/item/newspaper/5489609) |

Not: Tablodaki "belirtilmemiş" ifadesi özelliğin olmadığı anlamına gelmez. Satıcının ana/ürün sayfasında bu özellik geçmiyor demektir.

## Sakarya'daki yerel siteler hangi altyapıyı kullanıyor (örneklem)

| Site | Altyapı (footer'daki ifade) |
|---|---|
| [sakaryagazetesi.com.tr](https://www.sakaryagazetesi.com.tr/) | "Haber Yazılımı: TE Bilişim" |
| [bizimsakarya.com.tr](https://www.bizimsakarya.com.tr/) | "Haber Yazılımı: TE Bilişim" |
| [sakaryadanhaber.com](https://www.sakaryadanhaber.com/) | "Sistem: Gazisoft" |
| [sakaryahaber.com](https://www.sakaryahaber.com/) | Kredi yok (özel/bilinmiyor) |

Örneklem küçük (4 site). Bu yüzden "TE Bilişim yerelde baskın" çıkarımı **[tahmin]** düzeyindedir. TE Bilişim'in referansları arasında ulusal yayınlar (TRT Haber, NTV, Haber 7, T24) da var [satıcı]. Daktilo'nun referans listesinde Kocaeli ağırlıklı yerel yayınlar görülüyor (Özgür Kocaeli, Kocaeli Denge, Bugün Kocaeli, Kartepe Gazetesi). Bu, ikinci il adayı Kocaeli için rakip bilgisidir.

## Yaygın şikâyetler (forum kaynaklı, anekdot)

- **Sunucu bağımlılığı ve sonradan artan barındırma ücreti:** "Ya kendi sunucularında tutuyorlar, şifreli de olsa vermiyorlar ya da bir süre sonra çok yüksek sunucu parası istiyorlar." TE Bilişim için "sunucu şartı ve fiyat politikası" eleştirisi var ([R10, Nis 2024](https://www.r10.net/sorum-var/4047648-hangi-haber-yazilimini-sizce-secmeliyim.html)). TE'nin kendi SSS'i de barındırmanın yalnız kendi sunucularında olduğunu ve trafik/disk aşımının ayrıca ücretlendirildiğini doğruluyor.
- **Yıllık güncelleme ücreti, yüksek fiyat:** CM Bilişim için ([R10, Nis 2024](https://www.r10.net/sorum-var/4047648-hangi-haber-yazilimini-sizce-secmeliyim.html)).
- **Küçük müşteriye zayıf destek:** Bu firmaların "agresif satıp" düşük bütçeli müşteriye satış sonrası az ilgi gösterdiği, büyük bütçeli projelere ise iyi hizmet verdiği söyleniyor ([R10, Ağu 2022](https://www.r10.net/sorum-var/3312225-cm-bilisim-vs-te-bilisim.html)).
- **Göç/taşıma zorluğu ve SEO kaybı:** Satıcı değiştirirken eski içeriğin taşınması ve 301 yönlendirmeleri ciddi bir endişe. Satıcılar "%90–100 aktarım" vaadiyle rekabet ediyor (Tumeva, Gazisoft) ([R10, Nis 2024](https://www.r10.net/sorum-var/4047648-hangi-haber-yazilimini-sizce-secmeliyim.html)).
- **WordPress tarafında:** Şifreli tema dosyaları (Kanews `functions.php` IonCube), tema başına lisans ve hız sonucunun hosting'e bağlı olması ("skor garantisi verilmez") ([kanthemes](https://www.kanthemes.com/kanews/)).
- **Tam otomatik (bot) sitelerde hukuki risk:** Otomatik içerik siteleri için ihtarname ve kaldırma talebi uyarısı var ([R10, Şub 2026](https://www.r10.net/off-topic/4707578-haber-sitesi-yazilimimi-satmayi-dusunuyorum-r10.html)).

## Pazar yapısı ve boşluklar

1. **Fiyat ile hizmetin ayrışması:** Ucuz uçta (Gazisoft ₺300–500/ay, Kanews ₺3.500) yazılım neredeyse emtia haline geldi. Pahalı uçta (TE) bedelin karşılığı marka, ajans entegrasyonları ve uygulamalar. **Hiçbir satıcı "içerik operasyonu" satmıyor.** Hepsi araç satıyor, sonucu (trafik, Google News kabulü, BİK eşiği) satmıyor.
2. **AI çoğunlukla "ajans haberini yeniden yaz" düzeyinde.** Yerel kaynakları (belediye meclis kararları, ilçe duyuruları, resmî ilanlar, nöbetçi eczane, vefat ilanları) yapılandırılmış biçimde izleyen ve 16 ilçe derinliğinde içerik üreten bir ürün görülmedi **[tahmin: satıcı sayfalarında rastlanmadı]**.
3. **Çok il / il ağı yönetimi** (tek panelden birden çok il yayını, ortak ve yerel içerik paylaşımı) hiçbir yerli satıcıda ürün özelliği olarak sunulmuyor. Lisanslar alan adı başına satılıyor.
4. **Şeffaflık ve veri sahipliği** açık bir şikâyet alanı: barındırma kilidi, sürpriz trafik ücreti, dışa aktarma imkânı.
5. **BİK uyumu** (künye, ilan.gov.tr şablonu) temel özellik haline geldi. Ancak BİK trafik eşiğine ilerlemeyi izleyen bir panel ürün içinde yok. Kan Themes'in ayrı bir "BİK Trafik Hesaplayıcı" aracı bu ihtiyacın varlığını gösteriyor.

## Konumlanma ve fiyat bandı önerisi

**Konum:** "Haber yazılımı" değil, **"yönetilen yerel yayın platformu"**: yazılım + barındırma + otomatik yerel içerik hattı + büyüme/uyum panosu. Kıyas noktası TE Bilişim'in üst segmenti olmalı. Gazisoft/Kanews ile fiyatta yarışılmamalı.

**Farklılaştırıcılar (rakip boşluklarına göre):**
1. **İlçe derinliğinde otomatik içerik:** 16 ilçe için belediye, kaymakamlık, meclis, resmî ilan ve kamu verisi izleme. AI taslak üretir, editör onaylar. Bu yapı "otomasyon + 1 editör" modelini mümkün kılar. Rakipler yalnız ajans haberi çekiyor.
2. **İl Ağı'na hazır çok kiracılı mimari:** Tek panelden yeni il açılır. Rakiplerde ise her alan adı ayrı lisans.
3. **Ölçülebilir hız:** Core Web Vitals hedefi sözleşmede yer alır (rakipler "skor garantisi yok" diyor).
4. **BİK ve Google News yol haritası panosu:** Trafiğin BİK eşiğine ne kadar yakın olduğunu ve künye/ilan uyumunu gösterir.
5. **Şeffaf ücret ve veri taşınabilirliği:** Trafik aşımı için sürpriz ücret alınmaz, içerik dışa aktarılabilir. Bu madde doğrudan forum şikâyetlerine yanıt verir.

**Önerilen fiyat bandı (pilot kiracı için) [tahmin, müşteri görüşmesiyle doğrulanmalı]:**

| Kalem | Öneri | Gerekçe |
|---|---|---|
| Kurulum | **₺75.000–150.000** (tek sefer) | TE Full lisans ₺80.000 + mobil uygulama ₺50–80 bin ile aynı seviyede. Fiyata marka/tasarım, 16 ilçe yapılandırması ve kaynak tanımları dahil. |
| Aylık platform ücreti | **₺7.500–15.000/ay** | TE'nin ₺2.700/ay'ı yalnız barındırma ve destek karşılığı. Bizim ücretimiz otomatik içerik hattını, AI maliyetini (kota dahil) ve büyüme panosunu da kapsıyor. Bir muhabir maaşından düşük kalması hedeflenir. |
| Ek il (İl Ağı) | **₺3.000–6.000/ay** her yeni il için + düşük açılış ücreti | Rakipte yeni alan adı = yeni lisans. Bizde marjinal maliyet düşük, bu da büyümeyi teşvik eder. |
| Mobil uygulama | Ayrı kalem veya üst pakette | Pazar normu ek ücret (TE ₺50–80 bin). |

Alt sınır kontrolü: Müşteri "neden Kanews + hosting (yılda ~₺10–20 bin) değil?" diye sorarsa yanıt şu olmalı: o seçenek bir araç, içerik üretmiyor. Müşterinin içerik üretme gücü yok, bu yüzden bizim değerimiz içerik hattıdır. Aylık ücret yazılım rakipleriyle değil, **editör ya da muhabir maliyetiyle** kıyaslanmalı **[tahmin]**.

## Açık sorular / doğrulanamayanlar

- Daktilo ve CM Bilişim fiyatları otomatik erişimle alınamadı. Telefonla teklif istenmeli.
- Tumeva sunucu ücretinin aylık mı yıllık mı olduğu sayfada çelişkili.
- TE Bilişim aylık ücretinin trafik arttıkça nasıl ölçeklendiği (hesaplayıcı formülü yayımlanmamış).
- Sakarya örneklemi 4 site. Pazar payı verisi bulunamadı.
- Google News Initiative'in CMS sağlayıcı listesinde Türk satıcı yok ([kaynak](https://newsinitiative.withgoogle.com/tr-tr/cms-providers/)). Uluslararası, yerel yayıncıya yönelik WordPress çözümü olarak Newspack (Automattic) referans alınabilir.
