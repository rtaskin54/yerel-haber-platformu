# Sakarya için otomatik içerik kaynakları

Bilet: `.scratch/yerel-haber-platformu/issues/05-otomatik-icerik-kaynaklari.md`
Araştırma tarihi: 10 Aralık 2026. Siteler bu tarihte `curl` ve WebFetch ile tek tek açıldı: ana sayfa, `robots.txt`, `sitemap.xml`, RSS yolları ve sayfanın kullandığı JS dosyalarındaki API çağrıları kontrol edildi. Kaynağı belirtilmeyen hiçbir iddia bu belgeye alınmadı. Fiyat bulunamayan yerlere **bilinmiyor** yazıldı ve fiyatın nasıl öğrenileceği belirtildi.

## Özet bulgular

1. **Hiçbir resmî kurum RSS yayınlamıyor.** Valilik, Büyükşehir, 16 ilçe belediyesi, AFAD İl, Emniyet ve Jandarma'nın hiçbirinde `<link rel="alternate" type="application/rss+xml">` yok. `/rss` ve `/feed` yolları ya 404 veriyor ya da ana sayfaya düşüyor (sakarya.gov.tr/rss → 404; hendek.bel.tr/rss → 404; adapazari.bel.tr/rss ve erenler.bel.tr/rss → HTML ana sayfa).
2. **Yeni içeriği yakalamanın en temiz yolu XML site haritası (sitemap).** Sitemap'te `lastmod` olduğu için yeni haberler buradan tespit edilebiliyor. Sitemap'i olanlar: Büyükşehir (`sitemap-news.xml`, `sitemap-announcements.xml`), Serdivan (`sitemap-haberler.xml`), Erenler, Hendek, Karapürçek ve Taraklı. Diğerlerinde liste sayfasını HTML olarak taramak gerekiyor.
3. **Bazı kaynaklarda gerçek, yapısal API var:**
   - **AFAD deprem servisi:** Herkese açık JSON. İl, ilçe ve mahalle alanları geliyor.
   - **Kandilli:** Düz metin liste yayınlıyor.
   - **Büyükşehir'in kendi API'si** (`sbbpublicapi.sakarya.bel.tr`): Haber, duyuru, meclis kararı ve nöbetçi eczane uçları var. Ancak API, isteğin gerçekten belediye sitesinden geldiğini kontrol ediyor (Origin doğrulaması). Bu yüzden **yazılı izin alınmadan** kullanılmamalı.
4. **Vefat ilanlarının ana kaynağı otomasyona kapalı.** Büyükşehir MEBİS "Bugün Vefat Edenler" sayfası reCAPTCHA arkasında. Atlatılmamalı; ya kurumdan izin/veri akışı istenmeli ya da editör elle girmeli. Bazı ilçe belediyelerinde (Hendek, Erenler, Arifiye) açık cenaze ilanı sayfası var.
5. **Ajans içerikleri abonelik olmadan kullanılamaz.**
   - AA ve ANKA: Abonelik sözleşmesi olmadan yeniden yayımın 5187 s. Kanun m.24 uyarınca suç olduğunu açıkça yazıyor.
   - DHA: "kaynak gösterilerek dahi" izinsiz kullanılamayacağını yazıyor.
   - Hiçbir ajans resmî fiyat yayımlamıyor. Teklif almak gerekiyor.
   - Forumlardaki 2026 anekdotlarına göre AA aylık yaklaşık 25.000 TL + KDV. Bağlamdan İHA olduğu tahmin edilen bir teklif aylık yaklaşık 16.000 TL.

## Kaynak tablosu

Sütunlar:
- **Erişim yöntemi:** RSS / API / sitemap / HTML tarama / elle.
- **Güvenilirlik:** Resmî ve birincil kaynaksa "yüksek".

### A. Resmî kurumlar

| Kaynak | İçerik türü | Erişim yöntemi | Sıklık | Güvenilirlik | Not |
|---|---|---|---|---|---|
| **Sakarya Valiliği** – https://www.sakarya.gov.tr | Valilik haberleri, Vali'nin programı, duyurular (okul tatili, yasaklar, sınavlar), ihale | HTML tarama. Liste sayfaları `/valiliktenhaberler`, `/validen-haberler`, `/duyurular`. Tarihler `gg.aa.yyyy` biçiminde. RSS yok, sitemap yok (404). | Günde birkaç kez | Yüksek | Bakanlığın ortak "kurumlar" CMS'i. `robots.txt` yalnızca `/kurumlar`, `/kullanicilar` ve `/ortak_icerik` yollarını ve arşiv botlarını yasaklıyor. Görsel dosyaları `/kurumlar` altında durduğu için görseller indirilmemeli, metin kullanılmalı. Okul tatili gibi duyurular sitenin en kritik "son dakika" içeriği. |
| **16 Kaymakamlık** – `www.<ilçe>.gov.tr` (akyazi, arifiye, erenler, ferizli, geyve, hendek, karapurcek, karasu, kaynarca, kocaali, pamukova, sapanca, serdivan, sogutlu, tarakli, adapazari) | Kaymakamlık haberleri ve duyuruları | HTML tarama. Valilikle aynı CMS olduğu için tek bir ayrıştırıcı (parser) 17 siteye birden uyar. | Haftada birkaç kez | Yüksek | 16 alan adının tamamı 10.12.2026'da 200 döndü. İlçe derinliği için ucuz ve yüksek getirili bir kaynak. |
| **Sakarya Büyükşehir Belediyesi** – https://www.sakarya.bel.tr | Haberler, duyurular, meclis/encümen/UKOME kararları, ihaleler, projeler | (1) **Sitemap:** `https://sakarya.bel.tr/sitemaps/sitemap-news.xml` (`lastmod` var), `sitemap-announcements.xml`. (2) Sayfa HTML'i Angular SPA ve sunucu tarafında render ediliyor (SSR). (3) Arka uç API'si `https://sbbpublicapi.sakarya.bel.tr/api/v1/SakaryaBeltr/News`, `/Announcements`, `/ToplantiKarar/GetMeclisKararlari`, `/Ihale/GetIhaleDuyuruList`. API Origin/Referer doğrulaması yapıyor ("Origin validation failed"). | Günde 3–10 haber | Yüksek | `robots.txt` her şeye izin veriyor (`Allow: /`). Sitemap + haber sayfası tarama yöntemi meşru. API'yi başka bir site gibi davranarak (Origin taklidiyle) kullanmak **uygun değil**. Basın birimi üzerinden yazılı izin ya da veri akışı istenmeli. SASKİ haberleri de büyük ölçüde burada yayımlanıyor. |
| **Adapazarı Bld.** – https://www.adapazari.bel.tr | Haber, duyuru, meclis | HTML tarama (`/haberler`, `/haber/<slug>`, `/duyurular`, `/sayfalar/meclis`). Sitemap boş. | Günlük | Yüksek | `robots.txt` `/upload/kararlar/` yolunu yasaklıyor, yani meclis karar PDF'leri taranmamalı; gerekirse elle okunmalı. |
| **Serdivan Bld.** – https://serdivan.bel.tr | Haber, etkinlik | Sitemap: `sitemap-haberler.xml`, `sitemap-etkinlik.xml` (`lastmod` var). Site React SPA; botlara hazır HTML (prerender) veriyor. | Günlük | Yüksek | `robots.txt` açık. |
| **Erenler Bld.** – https://www.erenler.bel.tr | Haber, duyuru, ihale, **cenaze ilanları**, meclis kararları | Sitemap (562 URL) + HTML (`/guncel/duyurular`, `/cenaze-ilanlari`, `/kurumsal/meclis-encumen/meclis-kararlari`) | Günlük | Yüksek | Next.js tabanlı. |
| **Akyazı Bld.** – https://www.akyazi.bel.tr | Haber, duyuru, ihale, **meclis gündemleri** | HTML (`/duyurular`, `/belediye-meclis-gundemleri`) | Haftalık | Yüksek | Sitemap yok. |
| **Arifiye Bld.** – https://www.arifiye.bel.tr | Haber, duyuru, **cenaze ilanları**, meclis haberleri | HTML (`/guncel/duyurular`, `/guncel/cenaze-ilanlari`, `/guncel/haberler`) | Haftada birkaç | Yüksek | Joomla. |
| **Ferizli Bld.** – https://www.ferizli.bel.tr | — | 10.12.2026'da "Bakım Çalışması" sayfası döndü | — | — | Tekrar kontrol edilmeli. Geçici olarak Kaymakamlık ve sosyal medya kullanılabilir. |
| **Geyve Bld.** – https://www.geyve.bel.tr | Duyuru, **aylık meclis toplantı ilanları** | HTML (`/duyurular`, `/<yıl>-<ay>-ayi-belediye-meclis-toplantisi-ilani`) | Aylık + düzensiz | Yüksek | Sitemap yok. |
| **Hendek Bld.** – https://www.hendek.bel.tr | Haber, duyuru, etkinlik, **vefat edenler**, meclis gündem/karar haberleri | Sitemap (3.463 URL) + HTML (`/haberler`, `/hendek/vefat-edenler`, `/kurumsal/meclis-kararlari`) | Günlük | Yüksek | İlçeler arasında en zengin yapı. |
| **Karapürçek Bld.** – https://www.karapurcek.bel.tr | Duyuru, ilan, meclis kararları | Sitemap (114 URL) + HTML (`duyuru/<slug>`, `meclis-kararlari`) | Haftalık | Yüksek | |
| **Karasu Bld.** – https://www.karasu.bel.tr | Haber, ihale, **meclis gündemi ve kararları** | HTML (`/haberler`, `/meclis-gundemi`, `/meclis-kararlari`) | Haftalık | Yüksek | Sitemap yok. |
| **Kaynarca Bld.** – https://www.kaynarca.bel.tr | Duyuru (elektrik kesintisi dahil), etkinlik, ihale | HTML (`Duyurular`, `Duyuru-<başlık>-<id>.html`) | Düzensiz | Orta | `sitemap.xml` 500 hatası veriyor. Eski tip CMS. |
| **Kocaali Bld.** – https://kocaali.bel.tr (www olmadan) | Haber, duyuru, meclis gündem/karar | HTML (`/haberler.php`, `/haber-detay.php?id=N` sıralı ID, `/kurumsal.php?b=meclis-gundemi`) | Haftalık | Yüksek | `www.kocaali.bel.tr` bağlantı hatası verdi. Sıralı ID olduğu için yeni haber tespiti kolay. |
| **Pamukova Bld.** – https://www.pamukova.bel.tr | Haber, duyuru | HTML (`/Content/News`, `/Announcement/Detail/<id>`) | Düzensiz | Orta | Ana sayfada meclis bağlantısı bulunamadı. |
| **Sapanca Bld.** – https://www.sapanca.bel.tr | Haber, duyuru, **meclis gündem/karar** | HTML (`/haberler`, `/duyurular`). Meclis sayfaları ayrı portalda: `https://webportal.sapanca.bel.tr/bilgilendirmeler/meclis-gundem` | Haftalık | Yüksek | |
| **Söğütlü Bld.** – https://www.sogutlu.bel.tr | Haber, duyuru | HTML (`/haberler/<slug>`, `/duyurular`) | Haftalık | Yüksek | Sitemap boş döndü. |
| **Taraklı Bld.** – https://www.tarakli.bel.tr | Haber, **aylık meclis kararları** ("2026 Yılı Ekim Ayı Meclis Kararları") | Sitemap (130 URL) + HTML (`haberler/...`, `belediye/meclis`) | Aylık | Yüksek | |
| **Sakarya İl Emniyet Müdürlüğü** – https://www.sakarya.pol.tr | Emniyet haberleri ve duyuruları (operasyon, trafik) | HTML (`/haberler`, `/duyurular`). Valilikle aynı CMS. RSS ve sitemap yok. | Haftada birkaç | Yüksek | `robots.txt` Valilikle aynı. Asayiş haberlerinin büyük kısmı sitede değil, ajanslarda ve sosyal medyada çıkıyor. |
| **Sakarya İl Jandarma Komutanlığı** – https://sakarya.jandarma.gov.tr | Haber, duyuru | HTML (`/haberler`, `/duyurular`). Aynı CMS. | Seyrek | Yüksek | Sitede yayın seyrek. Asayiş için ajans aboneliği daha verimli. |
| **AFAD Sakarya İl Müdürlüğü** – https://sakarya.afad.gov.tr | Haber, duyuru, tatbikat, uyarı | HTML (`/haberler`, `/duyurular`). Aynı CMS. `/rss` → 404. | Seyrek | Yüksek | |
| **AFAD Deprem Kataloğu (API)** – `https://servisnet.afad.gov.tr/apigateway/deprem/apiv2/event/filter` (deprem.afad.gov.tr/apiv2 bu adrese yönlendiriyor) | Deprem: büyüklük, derinlik, **il/ilçe/mahalle** | **JSON API**, kimlik doğrulama yok. Parametreler: `start`, `end`, `minlat/maxlat/minlon/maxlon`. Örnek çıktı: `"province":"Sakarya","district":"Erenler","neighborhood":"Horozlar"` | Gerçek zamanlı (birkaç dakikada bir sorgu yeterli) | Çok yüksek (resmî) | Otomatik "Sakarya'da X büyüklüğünde deprem" haberi için en iyi kaynak. İlçe alanı hazır geldiği için 16 ilçeye doğrudan eşlenebiliyor. Kullanım koşulları sayfası bulunamadı; kaynak olarak "AFAD" yazılmalı, istek sıklığı makul tutulmalı. |
| **Kandilli Rasathanesi (KRDAE)** – http://www.koeri.boun.edu.tr/scripts/lst0.asp | Son depremler listesi | Düz metin (`<pre>`), Windows-1254 kodlama, "Yer" sütununda il adı (ör. `SAKARYA`). Sabit genişlikli satırlar. | Gerçek zamanlı | Yüksek | 10.12.2026'da Sakarya kaydı görüldü. İlçe bilgisi AFAD'daki kadar düzenli değil. AFAD'a yedek ve karşılaştırma kaynağı olarak kullanılmalı. |
| **SASKİ (Sakarya Su ve Kanalizasyon İdaresi)** – https://www.sakarya-saski.gov.tr | **Su kesintileri** (`/sukesintileri`, `/kesintiler`), duyurular | Angular SPA. Arka uç `https://api.sakarya-saski.gov.tr` (ABP framework, "Kesinti" içerik türü). Ham HTML'de veri yok; JS çalıştıran tarayıcı (headless) ya da izinli API erişimi gerekiyor. | Günde birkaç (arıza ve planlı) | Yüksek | **Dikkat:** `saski.gov.tr` Samsun'un SASKİ'sidir (adresi Atakum/Samsun). Sakarya'nınki `sakarya-saski.gov.tr`. İl geneli kesinti haberleri ayrıca Büyükşehir haberlerinde çıkıyor. Kesinti verisi için SASKİ basın birimine resmî başvuru önerilir. |
| **SEDAŞ (elektrik dağıtım)** – https://www.sedas.com/Tr/ | **Planlı elektrik kesintileri**, duyurular (`/Tr/1/TumDuyurular`) | Ana sayfada "Planlı Kesinti Sorgulama" haritası var: il → ilçe → mahalle zinciri (`/Get_IL`, `/Get_ILCE?il=`, `/Get_MAHALLE?ilce=` JSON). Toplu liste için açık bir uç bulunamadı. | Günlük | Yüksek | SEDAŞ Sakarya, Kocaeli, Düzce ve Bolu'ya hizmet veriyor; bu da ileride İl Ağı'na genişlemede işe yarar. Mahalle bazında sorgu sitenin sunucusuna yük bindirir. Toplu kesinti listesi için SEDAŞ kurumsal iletişimden veri akışı istenmeli. Kaynakta veri yoksa haber üretilmez. |
| **Nöbetçi eczane** | İl geneli, ilçe bazında nöbetçi eczaneler (ad, adres, telefon, koordinat, nöbet saatleri) | (1) Büyükşehir sitesinde `/NobetciEczaneler` sayfası; arka uç `POST /api/v1/Pharmacy/GetNightPharmacy` JSON döndürüyor (`district` alanı: TARAKLI, SÖĞÜTLÜ…). Origin doğrulamalı API, izin gerekli. (2) Sakarya Eczacı Odası (seo.org.tr; API'deki kroki görselleri bu alan adından geliyor) otomatik isteklere 403 döndürdü. | Günlük (nöbet 18:30–08:30) | Yüksek | Sitenin trafik çeken, hizmet niteliğindeki sayfalarından biri. **Önerilen yol:** Büyükşehir veya Eczacı Odası ile yazılı veri paylaşımı. O gelene kadar günde bir kez editör kontrolüyle sayfa. Verinin Eczacı Odası kaynaklı olduğu, kroki alan adından yapılan bir **çıkarım**; teyit edilmeli. |
| **Hava durumu – MGM** – https://www.mgm.gov.tr/tahmin/il-ve-ilceler.aspx?il=Sakarya | İl ve ilçe tahminleri, uyarılar (turuncu/sarı kod) | MGM sitesinde gösterim var; resmî API ücretli ürün olarak satılıyor (MEVBİS: mevbis.mgm.gov.tr). Ürünler: "İl ve İlçe Merkezleri Tahminleri", "5 Günlük Tahmin" vb. Fiyatlar "2026 Yılı … Ürün Fiyatlandırma Esasları" PDF'inde. | Günde 2–4 güncelleme | Çok yüksek | Ücretli ürünler: https://mgm.gov.tr/site/urunler.aspx?u=tum. Web/medya ürünü fiyatı **bilinmiyor**; pazarlama@mgm.gov.tr veya (312) 302 2111'den teklif alınmalı. Meteorolojik uyarılar (turuncu kod) haber değeri taşıdığı için editör tarafından MGM ve Valilik duyurularından takip edilmeli. |
| **Hava durumu – Open-Meteo** – https://open-meteo.com | 16 ilçe koordinatı için saatlik/günlük tahmin | JSON API | Saatlik | Yüksek (model verisi) | **Ücretsiz katman ticari kullanıma kapalı** (günde 10.000 çağrı). Ticari plan gerekiyor: API Standard (1M çağrı/ay), Professional, Enterprise. Fiyatlar sayfada yazılı değil, **bilinmiyor**; info@open-meteo.com. Veri CC BY 4.0 lisanslı, kaynak gösterilmesi şart. https://open-meteo.com/en/pricing |
| **Vefat ilanları – Büyükşehir MEBİS** – https://mebis.sakarya.bel.tr/BugunVefatEdenler | İl geneli "Bugün Vefat Edenler" | reCAPTCHA ("İsteğiniz kontrol ediliyor") arkasında; **otomasyona kapalı** | Günlük | Yüksek | Atlatılmamalı. Büyükşehir'den izin/veri akışı istenmeli ya da editör günde bir kez elle derlemeli. Kişisel veri olduğu için KVKK değerlendirmesi gerekir (bkz. 03 numaralı yasal çerçeve bileti). |
| **Vefat ilanları – ilçe belediyeleri** | İlçe cenaze ilanları | HTML: Hendek `/hendek/vefat-edenler`, Erenler `/cenaze-ilanlari`, Arifiye `/guncel/cenaze-ilanlari` | Günlük | Yüksek | Diğer ilçelerde yaygın kanal cami anonsu ve WhatsApp. Bu boşluk gönüllü muhabir/okur ihbar ağı ile doldurulabilir. |
| **Meclis gündem ve kararları** | Büyükşehir ve ilçe meclisleri: gündem maddeleri, kararlar | Büyükşehir: sayfalar `MeclisKararlari`, `UkomeKararlari`, `Encumen/:id` (API `ToplantiKarar/*`, izinli). İlçelerdeki ayrı sayfalar: Akyazı, Karasu, Kocaali, Sapanca (webportal), Erenler, Karapürçek, Hendek, Taraklı, Geyve (toplantı ilanı), Adapazarı (`/sayfalar/meclis`) | Aylık (her ayın ilk haftası) + olağanüstü | Çok yüksek | Yerel siyaset haberinin ana hammaddesi. Çoğu PDF; metin çıkarma + LLM ile özet + editör onayı uygun bir akış. Adapazarı'nın `robots.txt` dosyası `/upload/kararlar/` yolunu yasaklıyor. |
| **Resmî ilanlar – Basın İlan Kurumu** – https://www.ilan.gov.tr | İhale, icra, kamulaştırma ilanları (il filtresi) | Portal; HTML tarama (bu çalışmada test edilmedi) | Günlük | Çok yüksek | Haber ipucu kaynağı. Erişim yöntemi ayrıca doğrulanmalı. |

### B. Resmî sosyal medya hesapları

| Kaynak | İçerik türü | Erişim yöntemi | Sıklık | Güvenilirlik | Not |
|---|---|---|---|---|---|
| X (Twitter) – Valilik, Büyükşehir, belediye başkanları, Emniyet, AFAD hesapları | Anlık açıklamalar, son dakika | Resmî X API, kullandıkça öde modeli: gönderi okuma başına 0,005 $ (docs.x.com/x-api/getting-started/pricing; Şubat 2026'dan beri sabit 200 $/ay planının yerini aldı) | Anlık | Yüksek (resmî hesap) | Kazıma (scraping) X kullanım koşullarına aykırı. 30–50 resmî hesap izlenirse aylık maliyet düşük kalır, ama fiyatlar değişebilir; Developer Console'dan teyit edilmeli. Gömme (embed) her zaman serbest ve en güvenli yol. |
| Instagram / Facebook resmî sayfaları | Fotoğraflı etkinlik paylaşımları | Meta Graph API'de başkasına ait sayfaların içeriğini okumak için "Page Public Content Access" izni ve uygulama incelemesi gerekiyor; kazıma koşullara aykırı | Günlük | Yüksek | Pratikte editörün takip listesi + gömme. Otomasyon için gerçekçi değil. (Meta izin süreci bu çalışmada birincil kaynaktan doğrulanmadı.) |
| YouTube kanalları (Büyükşehir, belediyeler) | Video, meclis canlı yayınları | Resmî kanal RSS'i: `https://www.youtube.com/feeds/videos.xml?channel_id=<ID>`; YouTube Data API ücretsiz kotası | Haftalık | Yüksek | Gömme serbest. Kanal ID'leri editör tarafından toplanmalı. |

### C. Haber ajansları

| Ajans | İçerik | Erişim | Fiyat | Yeniden yayım koşulu | Kaynak |
|---|---|---|---|---|---|
| **Anadolu Ajansı (AA)** | Ulusal ve yerel yazılı/foto/video; Sakarya bürosu var | Abonelik (FTP/API/panel; sözleşmeye göre). Siteleri RSS yayınlıyor (`aa.com.tr/tr/rss/`) ama abone olmayanlar bu içerikleri kullanamıyor. | **Resmî fiyat yok.** Forum anekdotu (Nisan–Haziran 2026): "aylık 25 BİN TL + KDV" (yerel/ulusal ve yazılı/video kapsamı belirsiz). Teklif için **abone@aa.com.tr** (kurum adı, iletişim, yayın mecrası). | "AA haberlerinin abonelik sözleşmesi olmadan kullanılması, 5187 sayılı Kanun'un 24. Maddesi uyarınca açıkça suçtur." İnternet yayıncılarına "özel tarifeli" haber ve fotoğraf hizmeti sunuluyor. | https://www.aa.com.tr/tr/p/yasal-uyari, https://www.aa.com.tr/tr/p/abonelik-talepleri, https://www.r10.net/off-topic/4757493-telifsiz-haber-haber-ajansi-aboneligi-hk.html |
| **İhlas Haber Ajansı (İHA)** | Yazılı & fotoğraflı haber, videolu haber, trend haber, canlı yayın, arşiv | Abonelik başvuru formu: https://abone.iha.com.tr/Abonelik/Basvurusu. Formdaki seçenekler: Yayın türü = İnternet Sitesi; Yayın kapsamı = Ulusal / İnternet / **Bölgesel** / Yurtdışı. | **Resmî fiyat yok.** Forum anekdotu (29.04.2026): "16 bin tl'ye abonelik veriyorlar" (aylık; ajans adı yazılmamış, bağlamdan İHA olduğu tahmin ediliyor). Telefon 0212 454 33 33. | Başvuru sayfasında koşul yazmıyor; sözleşmede belirleniyor. "Bölgesel" kapsam seçeneği, Sakarya/Marmara paketinin daha ucuz olabileceğine işaret ediyor; teklifte sorulmalı. | aynı forum; abone.iha.com.tr |
| **Demirören Haber Ajansı (DHA)** | Yazılı/foto/video | Abonelik/Kurumsal Satış: booking.dha.com.tr | **Bilinmiyor.** dhakurumsal@dha.com.tr, pazarlama@dha.com.tr, +90 212 449 60 60 | "İzin alınmadan, kaynak gösterilerek dahi kullanılamaz." Kullanım koşulları m.13: içerik yalnızca "önceden yazılı izin alınması kaydıyla" kullanılabilir. | https://www.dha.com.tr/dha-abonelik-ve-kurumsal-satis/, https://www.dha.com.tr/kullanim-kosullari |
| **ANKA Haber Ajansı** | Yazılı/foto/video; siyaset ağırlıklı | Abonelik sözleşmesi | **Bilinmiyor.** İletişim: https://ankahaber.net/iletisim | "Yeniden yayım yapılabilmesi için ANKA ile abonelik sözleşmesi imzalanmış olması gerekmektedir." Abone olmayanlar için yeniden yayımın 5187 s. Basın Kanunu m.24 gereği suç olduğunu belirtiyor. | https://ankahaber.net/yenidenyayimkonusundaveyasaluyari |
| Diğer (Hibya, Beyaz Haber Ajansı vb.) | Değişken | — | Forumda Hibya için "fiyatları uygundu", Beyaz Haber Ajansı için "ücretsiz" deniyor. **Doğrulanmadı.** | Doğrulanmadı | aynı forum |

**Yeniden yazma konusunda hukuki not.** Ajans haberini "yeniden yazmak" (rewrite) abonelik ihtiyacını ortadan kaldırmaz. AA, ANKA ve DHA koşulları her türlü kullanımı abonelik veya izne bağlıyor. İkincil hukuk kaynaklarına göre:
- Gündelik haber, FSEK m.36 kapsamında "gazete münderecatı" sayılabilir.
- 7418 sayılı Kanun (yürürlük 18.10.2022) ile internet haber siteleri de "süreli yayın" kapsamına alındığından, Basın Kanunu m.24'teki yeniden yayım hükmü artık internet siteleri için de ileri sürülebiliyor (https://www.hukukihaber.net/fikri-mulkiyet-basin-yayinda-haberin-telifi-haber-ajansi-yayininin-izinsiz-yayinlanmasi).

Bu konu kesin bir sınır olarak **03 – yasal çerçeve** biletinde mevzuat.gov.tr metni ve Yargıtay kararlarıyla netleştirilmeli. Şimdilik güvenli kural şu:
- Ajans içeriği yalnızca abonelikle kullanılır.
- Abonelik yoksa olay birincil resmî kaynaktan (kurum açıklaması) haberleştirilir.

## Uygulama notları (otomasyon tasarımı için)

- **Tek ayrıştırıcı, çok site:** Valilik, 16 Kaymakamlık, Emniyet, Jandarma ve AFAD İl aynı Bakanlık CMS'ini kullanıyor. Bu yapıya göre yazılan tek bir ayrıştırıcı 20 kaynağı karşılıyor. Belediyelerde neredeyse her biri farklı yazılım kullanıyor (Joomla, Next.js, React, Angular, eski PHP/ASP.NET); her biri için küçük bir uyarlayıcı (adapter) gerekiyor.
- **Değişiklik tespiti:** Sitemap `lastmod` varsa onu kullanmak, yoksa liste sayfasındaki ilk N bağlantının özetini (hash) karşılaştırmak yeterli. 15–30 dakikada bir tarama bu kurumlar için yeterli ve nazik bir sıklık. `robots.txt` her kaynakta otomatik kontrol edilmeli.
- **Yayın akışı önerisi:** Resmî kaynaktan otomatik taslak → LLM ile özgün haber metni ve ilçe etiketi → **editör onayı** → yayın. İstisna: deprem, nöbetçi eczane ve hava durumu gibi yapısal veriler şablonla doğrudan yayınlanabilir.
- **İzin istenmesi gereken kurumlar** (müşterinin "etki ve prestij" konumu bu ilişkiler için avantaj):
  - Büyükşehir (haber/eczane/meclis API'si, MEBİS vefat)
  - SASKİ (kesinti verisi)
  - SEDAŞ (planlı kesinti listesi)
  - Eczacı Odası

## İlk sürüm için önerilen kaynak seti

**Otomatik (1. gün):**
1. **AFAD deprem API'si**: Sakarya kutusu (bbox) filtresi, ML ≥ 2,5 için otomatik kısa haber; altındakiler "son depremler" kutusunda. Kandilli yedek kaynak.
2. **Valilik + 16 Kaymakamlık + Emniyet + Jandarma + AFAD İl**: tek CMS ayrıştırıcısı ile haber ve duyuru taslakları. Okul tatili ve yasak duyuruları için yüksek öncelikli uyarı.
3. **Büyükşehir haber ve duyuruları**: `sitemap-news.xml` ve `sitemap-announcements.xml` üzerinden. SASKİ haberleri de buradan gelir.
4. **Sitemap'i olan ilçe belediyeleri**: Serdivan, Erenler, Hendek, Karapürçek, Taraklı.
5. **HTML taramalı ilçe belediyeleri**: Adapazarı, Akyazı, Arifiye, Geyve, Karasu, Kaynarca, Kocaali, Pamukova, Sapanca, Söğütlü (Ferizli bakımdan çıkınca).
6. **Hava durumu**: Open-Meteo ticari plan (ilçe koordinatları, CC BY atfı). Alternatif olarak MGM MEVBİS teklifi alınıp karşılaştırılır.

**Yarı otomatik (editör onaylı):**
7. **Meclis gündem ve kararları**: Büyükşehir + 10 ilçe sayfası. PDF metni çıkarılır, LLM özet hazırlar, editör onaylar. Yerel siyaset haberinin çekirdeği.
8. **Nöbetçi eczane**: Büyükşehir veya Eczacı Odası'ndan izin gelene kadar editör günde bir kez günceller. İzin gelince otomatiğe alınır.
9. **Vefat ilanları**: Hendek, Erenler ve Arifiye sayfaları otomatik taslak olur. İl geneli için MEBİS izni beklenir. KVKK kontrolü yapılır.
10. **Su ve elektrik kesintileri**: SASKİ ve SEDAŞ duyuruları ile Büyükşehir haberleri editör kontrolünde. Toplu veri için iki kuruma resmî talep yazısı gönderilir.
11. **Sosyal medya**: Resmî hesaplar X API (kullandıkça öde) veya editör takip listesi ile izlenir, gömme ile kullanılır.

**Ücretli, karar gerektiren:**
12. **Bir ajans aboneliği**: Asayiş, kaza ve ilçe olayları (resmî sitelerde neredeyse hiç yer almayan içerik) için gerekli. İHA ("Bölgesel/İnternet" kapsam) ve AA'dan (abone@aa.com.tr) yazılı teklif alınıp karşılaştırılmalı. Anekdotlara göre bütçe aylık ~16.000–25.000 TL + KDV aralığında; bu rakamlar teyitsiz. Abonelik olmadan ajans metni ve fotoğrafı yeniden yazılarak da kullanılmamalı.
