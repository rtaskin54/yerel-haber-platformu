# Rakip analizi: Sakarya ve çevre illerde yerel haber siteleri

Bilet: `.scratch/yerel-haber-platformu/issues/01-rakip-analizi.md`
Tarih: 10 Aralık 2026
Kapsam: Sakarya (birincil); Kocaeli, Düzce, Bolu ve Bilecik (karşılaştırma için).

## Yöntem ve güvenilirlik notu

| Veri | Kaynak | Güven |
|---|---|---|
| Trafik, trafik kaynağı | Similarweb'in herkese açık site sayfaları (`similarweb.com/website/<alan-adı>/`), **Kasım 2026** | **TAHMİN.** Similarweb'in panel verisi, ayda 50 binin altındaki sitelerde çok oynak (bazı siteler için tek ayda ±%50–70 değişim gösteriyor). Mutlak sayıdan çok **sıralama** için kullanılmalı. Ücretsiz sayfa yalnızca ilk 3 kanalı, çoğunda da sadece 1. kanalın yüzdesini gösteriyor. |
| CMS/yazılım, reklam yuvası, servis sayfaları, yapısal veri | Sitelerin ana sayfa ve örnek haber sayfası HTML'i (10.12.2026'da mobil User-Agent ile `curl` ile çekildi), parmak izi taraması | Yüksek (doğrudan gözlem). |
| Google News görünürlüğü | Google News RSS araması (`news.google.com/rss/search?q=<terim>&hl=tr&gl=TR&ceid=TR:tr`), 10.12.2026; her sorguda ilk ~100 sonucun kaynak alan adları sayıldı | Orta-yüksek. Bu, o anki görünürlüğün bir kesiti; kişiselleştirilmemiş RSS sonucu. |
| Servis aramalarında kim sıralanıyor | Web araması (eczane, elektrik/su kesintisi) | Orta (arama motoru sonucu, Türkiye'den yapılan Google sonucu ile birebir aynı olmayabilir). |
| Hız/mobil | **Lighthouse/PageSpeed ölçülemedi** (PSI API kotası dolu, yerel Lighthouse çalıştırma izni verilmedi). Bunun yerine vekil göstergeler: TTFB, HTML ağırlığı, script sayısı, lazy-load, WebP | Düşük-orta. Gerçek Core Web Vitals (CrUX) ölçümü ayrı yapılmalı. |

## 1. Sakarya: pazarın haritası

### 1.1 Oyuncular ve tahmini trafik (Similarweb, Kasım 2026, TAHMİN)

| Site | Aylık ziyaret (tahmin) | TR sırası | 1. trafik kanalı | Yazılım (gözlem) | Not |
|---|---|---|---|---|---|
| **medyabar.com** | **~2,3 M** | #493 | Doğrudan %60 | Daktilo v1.9 | Açık ara lider. "Sakarya'dan 24 Saat Haber". Canlı yayın, deprem, resmi ilan, haber ihbar sayfaları var. |
| akyazihaber.com | ~160 B | #4.876 | Doğrudan %79 | PHP haber yazılımı (`css-loader.php`; sakaryahaber.com ile aynı altyapı) | İlçe sitesi ama il geneli de yayımlıyor. Google News'te "Akyazı" sorgusunu domine ediyor (81/102). |
| sakaryayenihaber.com | ~64 B | #10.116 | Doğrudan %63 | Daktilo | Ana sayfa yoğun icra/ihale **resmi ilanı** içeriyor (BİK geliri). |
| halk54.com | ~38 B | #14.454 | Organik arama %80 | TE Bilişim | Similarweb'e göre küçük, **Google News'te ise Sakarya'nın en görünür sitesi** (aşağıda). Similarweb'in küçük sitelerde yanıldığına iyi bir örnek. |
| t54.com.tr | ~35 B | #14.846 | Doğrudan %45 | Daktilo | |
| sakaryasondakika.com | ~30 B | #15.415 | Organik arama %48 | Daktilo | |
| sakaryahaber.com | ~21 B | #24.349 | Doğrudan %41 | PHP haber yazılımı | Köklü alan adı, düşük trafik. |
| sakaryayenigun.com.tr | ~13 B | #31.579 | Doğrudan %41 | Daktilo | Basılı gazete (Yenigün). |
| bizimsakarya.com.tr | ~12 B | #37.907 | Organik arama %55 | TE Bilişim | Basılı gazete. Google News yayın sayfası var. |
| yenisakarya.com | ~9 B | #45.868 | Organik arama %41 | TE Bilişim | Basılı gazete. |
| sozsakarya.com | ~3 B | #72.443 | Organik arama %40 | Daktilo | |
| sakaryapostasi.com | ~1 B | #91.828 | Organik arama %40 | Daktilo | |
| sakaryaolay.com | ~0,3 B | — | Organik arama %41 | WordPress (Newspaper teması) | habersakarya.com ve sakaryaguncel.com.tr ile **aynı AdSense yayıncı kimliği** (`ca-pub-8587962033258737`), yani aynı sahibin site ağı. |

Kaynaklar: `https://www.similarweb.com/website/<alan-adı>/` (her satır için ilgili alan adı).

Ayrıca taranıp trafiği ölçülmeyen yerel siteler: adapostasi.com, medyarota.com, akyazi.net (Daktilo); hendekhaber.com.tr, karasuhaberleri.com (TE Bilişim); hendeksonhaber.com; haber54.com.tr (WordPress); sakaryamanset.com (özel yapım, hafif); sakaryagundem.com (**Joomla 2005–2007 sürümü, UA- analitik kodu**, terk edilmiş görünümlü); sapancahaber.net (çok hafif, 3 script; "göl seviyesi" niş servisi).

**Tuzak:** `sakaryagazetesi.com.tr` bir **Eskişehir** gazetesi (başlık: "Sakarya Gazetesi: Eskişehir Haber"). Similarweb bunu Sakarya rakibi gibi listeliyor, ama değil.

**Çıkarım:**
- Pazar **tek bir dev (Medyabar) ve uzun bir küçükler kuyruğundan** oluşuyor. Medyabar'dan sonraki en büyük il geneli site, tahminen Medyabar'ın %3'ü kadar trafik alıyor.
- Medyabar dahil büyüklerin 1. kanalı **"Doğrudan"** (%60–79). Bu, sadık okur, uygulama, OneSignal push bildirimi (Medyabar ana sayfasında 37 OneSignal referansı var) ve WhatsApp/sosyal medyadan gelen ve referansı görünmeyen trafik ("dark social") karışımıdır. Yani lider konum Google'dan değil, **marka alışkanlığından ve dağıtım kanallarından** geliyor.

### 1.2 Google News görünürlüğü (RSS kesiti, 10.12.2026)

Her sorgunun ilk ~100 sonucunda en çok çıkan kaynaklar:

| Sorgu | Öne çıkanlar (adet / ~100) |
|---|---|
| "Sakarya" | **halk54.com 22**, medyabar.com 17, akyazihaber.com 10, yerel-haberler.haberturk.com 9; ulusallar dağınık |
| "Adapazarı" | **halk54.com 44**, dha.com.tr 18, medyabar.com 4 |
| "Sakarya belediye meclisi" | **halk54.com 49**, aksamhaberleri 7, sakaryahaber 6, medyabar 6, diğer yereller 1–4 |
| "Hendek" | hendeksonhaber.com 39, hendekhaber.com.tr 25, halk54.com 16 |
| "Akyazı" | akyazihaber.com 81 |
| "Karasu" | karasuhaberleri.com 36, halk54.com 13 |
| "Geyve" | halk54.com 31; geri kalanı dağınık (hiçbir yerel Geyve sitesi yok) |

Kaynak: `https://news.google.com/rss/search?q=<sorgu>&hl=tr&gl=TR&ceid=TR:tr`

**Çıkarım:**
- Google News'te Sakarya'yı fiilen **halk54.com** (TE Bilişim altyapılı) taşıyor. Yerel siyaset/meclis sorgusunda yarı yarıya tek başına. Medyabar ikinci. Diğer Daktilo siteleri neredeyse görünmüyor.
- İlçe sorgularında ya **tek bir ilçe sitesi** (Akyazı, Hendek, Karasu) ya da **hiçbir yerel uzman yok** (Geyve ve küçük ilçeler). Bu durumda boşluğu il geneli bir site (halk54) dolduruyor.
- Örnek haber sayfalarında (medyabar, halk54) Google News "takip et" bağlantısı ve `NewsArticle`, `Person` (yazar), `datePublished` yapısal verisi var. Bu, yazılımın verdiği taban seviye; **teknik SEO tek başına fark yaratmaz.**

### 1.3 Yazılım (CMS) tablosu

| Yazılım | Sakarya siteleri | Çevre iller |
|---|---|---|
| **Daktilo** (SaaS haber yazılımı, `static.daktilo.com`, "daktilo haber yazılımı v1.9") | medyabar, sakaryayenihaber, t54, sakaryasondakika, sakaryayenigun, sozsakarya, sakaryapostasi, adapostasi, medyarota, akyazi.net | ozgurkocaeli, kocaeligazetesi, bolugundem, duzceninsesi |
| **TE Bilişim** (SaaS, `teimg.com` görsel CDN'i, "Yazılım: TE Bilişim") | halk54, bizimsakarya, yenisakarya, hendekhaber, karasuhaberleri | koroglugazetesi (Bolu) |
| WordPress | habersakarya / sakaryaguncel / sakaryaolay (aynı sahip), haber54 | bilecik11 |
| Diğer | sakaryahaber + akyazihaber (ortak PHP yazılımı), sakaryagundem (Joomla, çok eski) | — |

**Çıkarım:** Bölgenin büyük çoğunluğu **iki hazır SaaS haber yazılımının şablonuyla** çalışıyor. Bu yüzden siteler görsel ve yapısal olarak birbirinin kopyası: aynı menü (Foto, Video, Makale, Anket, Röportaj, Bilgi), aynı servis widget'ları (nöbetçi eczane, namaz, hava, vefat, puan durumu, altın/döviz, trafik durumu) ve aynı reklam yuvası düzeni. Ürün farkı neredeyse sıfır.

### 1.4 İçerik deseni

**İlçe kapsamı**
- İncelenen il geneli sitelerin hiçbirinde **ilçe başına bir haber merkezi sayfası** (ör. `/geyve` haber akışı) bulunamadı. Daktilo sitelerinde URL yapısı düz (`/haber/<id>/<slug>`). İlçe sadece başlıkta geçiyor.
- İstisna: TE Bilişim siteleri (bizimsakarya, halk54) **16 ilçe için otomatik nöbetçi eczane ve hava durumu sayfası** üretiyor (ör. `bizimsakarya.com.tr/sakarya-hendek-nobetci-eczaneler`). Bunlar haber merkezi değil, servis sayfası.
- İlçe derinliği yalnızca **tek ilçe siteleri** tarafından sağlanıyor: Akyazı (akyazihaber, akyazi.net), Hendek (hendekhaber, hendeksonhaber), Karasu (karasuhaberleri), Sapanca (sapancahaber.net). **Geyve, Pamukova, Taraklı, Kaynarca, Kocaali, Ferizli, Söğütlü ve Karapürçek'in güçlü bir yerel dijital yayını görünmüyor.**

**Servis içerikleri**
- Nöbetçi eczane, namaz vakti, hava, vefat listesi, puan durumu ve altın fiyatı **her sitede var ve hepsi aynı**. Bunlar CMS'in hazır widget'ları. Ayrıca "X Aralık Sakarya'da vefat edenler" ve "Sakarya'da altın fiyatları" gibi günlük **şablon haberler** yazılıyor (sakaryayenigun, sakaryayenihaber, sakaryasondakika).
- Arama sonuçlarında "Sakarya nöbetçi eczane" ve "Sakarya elektrik kesintisi" gibi servis sorgularını **ulusal siteler** kapıyor: Gazete Vatan, Habertürk, Posta, Sabah, Türkgün, Cumhuriyet'in günlük "SAKARYA elektrik kesintisi" sayfaları, Türkiye Gazetesi, GZT. Yerel siteler bu sorgularda ilk sırada görünmüyor.
  - https://www.gazetevatan.com/nobetci-eczaneler/sakarya/adapazari/
  - https://www.haberturk.com/nobetci-eczaneler/sakarya
  - https://www.cumhuriyet.com.tr/turkiye/26-nisan-sakarya-elektrik-kesintisi-sakarya-ilcelerinde-elektrikler-ne-2332577
  - https://www.gzt.com/gundem/sakarya-elektrik-kesintisi-5-temmuz-2026-elektrikler-ne-zaman-gelecek-4238503
- **Su kesintisi (SASKİ)** için yapılandırılmış ve güncel bir yerel sayfa yok. Sonuçlarda belediyenin kendi haberleri ve eski ulusal haberler çıkıyor.
- Sakarya'ya özgü servis boşlukları: Sapanca Gölü seviyesi (yalnız sapancahaber.net ve Medyabar haberlerinde konu ediliyor), kar tatili/taşımalı eğitim duyurusu, otobüs/ulaşım değişiklikleri (ör. "1 Ocak'tan itibaren otobüse nakit yok").

**Yerel siyaset**
- Belediye meclisi haberciliği var ama **olay bazlı**: "Büyükşehir meclisinde bunlar konuşulacak" ve "Meclis toplanıyor! ZAM, YENİ HAT VE DEV KREDİ GÜNDEMDE" gibi başlıklar (medyabar, sakaryayenihaber ana sayfaları). Meclis kararlarının kalıcı bir arşivi, oylama takibi, vaat takibi ya da ilçe belediyesi bazında sayfa yok.
- Ana sayfa başlıklarında belediye başkanı adı sık geçiyor (Yusuf Alemdar: sakaryamanset 23, medyabar 6). Bu, içeriğin önemli bir kısmının belediye basın bülteni olduğuna işaret ediyor. Muhalefet sesi de var ama dağınık (ör. Medyabar'da "İYİ Parti Sakarya'dan 'fon vurgunu' videosu" ve "Başkan Tepecik; 'Sakarya'da 36 hastaya 2 hemşire düşüyor'").

**Kopya içerik**
- 10.12.2026 ana sayfalarında aynı bülten/ajans haberi birebir slug'larla tekrar ediyor. "Sakaryaspor altyapısından 3 genç yetenek milli takıma çağrıldı" **10 sitede**, "Selin vurduğu mahallede iki aylık değişim havadan görüntülendi" **8 sitede**, "Beyaz örtü altında kalan ilçede hayat zorlaştı" **5 sitede** var. İçeriğin büyük kısmı basın bülteni (belediye, valilik, kulüp) ve ajans (İHA/DHA) kopyası, özgün içerik az.
- Bölgede ayrıca 3. parti toplayıcılar var: `yerel-haberler.haberturk.com` (her ilin Google News sonuçlarında 9–16 adet) ve `mersinhaber.com` (her ilde çıkan programatik içerik).

**İçerik karışımı** (Medyabar ana sayfası, 40 başlık örneği, gözleme dayalı kaba sınıflama): çok sayıda Sakaryaspor/taraftar ("Tatangalar") haberi, asayiş/kaza/ölüm, belediye/valilik duyurusu, birkaç ekonomi haberi (asgari ücret, sanayide işten çıkarma, ekmek zammı) ve köşe yazıları. Sansasyonel başlık dili baskın ("Ankara dönüşü feci kaza!", "şüpheli ölüm!", "kriz alarmı!").

### 1.5 Hız, mobil ve reklam yoğunluğu (vekil göstergeler)

Lighthouse ölçülemedi (bkz. yöntem). HTML'den gözlenenler:

| Site | Ana sayfa reklam yuvası (gözlem) | Haber sayfası reklam yuvası | Diğer |
|---|---|---|---|
| medyabar.com | **17** `rkm` reklam alanı (6'sı içerik akışı arası mobil, yan ve üst alanlar) | **8** | 43 inline script, `data-src` ile lazy-load, WebP; Clarity ve 3. parti reklam sunucusu (`reklam.sakaryagyo.com`) |
| akyazi.net | 19 | — | AdMatic + AdSense + consent (Gatekeeper) |
| t54.com.tr | 13 | — | AdSense |
| bolugundem.com (Bolu) | 16 | — | |
| ozgurkocaeli.com.tr (Kocaeli) | 7 | — | |
| halk54.com (TE) | ~4 reklam kapsayıcısı | 2 | 117 `loading="lazy"` görsel, daha sade |
| sakaryagundem.com | — | — | Joomla 2007, 442 `<img>` ana sayfada |

- TTFB (10.12.2026, Türkiye dışından tek ölçüm, TAHMİN): Daktilo siteleri ~0,3–1,0 s; sakaryahaber/sakaryaolay/sakaryamanset 4–5 s toplam; **sakaryaguncel.com.tr 11 s**.
- Bütün sitelerde viewport/mobil uyum var. Ama Daktilo şablonunda ana sayfa ~200–245 KB HTML ve 40'tan fazla inline script içeriyor. Reklam yuvaları içerik akışının içine giriyor.
- **Değerlendirme:** Lider site okuru **yoğun reklamla** (ana sayfada 17, haberde 8 alan) paraya çeviriyor. Hızlı, sade ve reklamı ölçülü bir deneyim, gözle görülür bir fark olur. Bu iddia gerçek CWV ölçümüyle (PageSpeed Insights / CrUX) teyit edilmeli.

### 1.6 Gelir sinyalleri

- **BİK resmi ilanı:** bizimsakarya, sakaryayenigun, sakaryayenihaber, sozsakarya, yenisakarya ve medyabar'da `ilan.gov.tr` widget'ı veya `/resmi-ilanlar` sayfası var. sakaryayenihaber ana sayfasının görünür bir kısmı icra/ihale ilanı. (Uygunluk koşulları yasal çerçeve biletinin konusu.)
- AdSense, AdMatic, doğrudan yerel reklam (Medyabar: `reklam.sakaryagyo.com`, yerel market bağlantısı) ve firma rehberi/ilan (akyazihaber `/firma-rehberi`, `/ilanlar`).
- Belediye ve kurum reklamlarına bağımlılık bu şablonun doğal sonucu. Tarafsız çizgi için risk.

## 2. Karşılaştırma illeri

| İl | Lider(ler) (Similarweb, Kasım 2026, TAHMİN) | 1. kanal | Yazılım | Google News "<il>" sorgusu (adet/~100) |
|---|---|---|---|---|
| **Kocaeli** | ozgurkocaeli.com.tr **~1,5 M** (#827); kocaeligazetesi.com.tr ~480 B | Organik arama %60 / %54 | Daktilo, Daktilo | kocaeligazetesi 34, ozgurkocaeli 15, kocaelibarisgazetesi 8, cagdaskocaeli 7 |
| **Düzce** | oncurtv.com ~261 B (#2.740); duzceninsesi.com.tr | Organik arama %54 | (oncurtv bot isteklerini engelledi); duzceninsesi: Daktilo | oncurtv 30, duzcegazeteefsane 6, duzce.bel.tr 6 |
| **Bolu** | bolugundem.com ~429 B (#2.431); koroglugazetesi.com ~114 B | Organik %44 / Doğrudan %71 | Daktilo / TE Bilişim | koroglugazetesi 25, bolugundem 12 |
| **Bilecik** | bilecik11.com ~40 B; bilecikhaber.com.tr, medyamidas.com | Doğrudan %42 | WordPress | bilecik11 9, medyamidas 8; geri kalanı ulusal ve toplayıcılar |

Kaynaklar: `similarweb.com/website/{ozgurkocaeli.com.tr, kocaeligazetesi.com.tr, oncurtv.com, bolugundem.com, koroglugazetesi.com, bilecik11.com}/`, Google News RSS.

**Çıkarım:**
- Nüfusa göre beklenen sıra (Kocaeli > Sakarya > Düzce/Bolu > Bilecik) trafikte de görülüyor. Sakarya'nın lideri (Medyabar ~2,3 M), Kocaeli liderinden (~1,5 M) bile büyük. Sakarya'da **toplam talep yüksek, ama tek oyuncuda yoğunlaşmış.**
- Kocaeli ve Bolu'da Google'dan gelen trafik daha baskın. Sakarya'da lider doğrudan ve sosyal kanalla büyümüş. Kocaeli'de birden fazla güçlü yayın Google News'te paylaşım yaparken Sakarya'da Google News **halk54'ün tekelinde**.
- Bilecik zayıf bir pazar: ilçe ve il sorgularının çoğunu ulusal siteler ve toplayıcılar (Habertürk yerel, sondakika.com, mersinhaber.com) alıyor. Düşük rekabetli genişleme adayı.
- Bütün illerde aynı iki SaaS yazılımı ve aynı şablon kullanılıyor. Burada bulunan boşluklar İl Ağı genişlemesinde de büyük ölçüde geçerli.

## 3. Zayıf noktalar (özet)

1. **Ürün farkı yok.** Daktilo ve TE Bilişim şablonları; aynı menüler, aynı widget'lar.
2. **Kopya içerik.** Aynı bülten 5–10 sitede birebir. Özgün haber, veri haberi ve açıklayıcı içerik çok az.
3. **İlçe derinliği yok.** İl geneli sitelerde ilçe haber merkezi yok. 8+ ilçede uzman yerel dijital yayın bulunmuyor.
4. **Servis içeriği commodity ve kaybediliyor.** Eczane ve kesinti sorgularını ulusal siteler kazanıyor. Su kesintisi, göl seviyesi ve okul tatili gibi Sakarya'ya özgü servisler yapılandırılmamış.
5. **Yerel siyaset olay bazlı.** Meclis kararı arşivi, oylama/vaat takibi, ilçe belediyesi profili gibi kalıcı ve aranabilir bir yapı yok. Siyaset haberinin önemli kısmı basın bülteni.
6. **Yoğun reklam ve ağır sayfa.** Liderde ana sayfada 17, haber sayfasında 8 reklam alanı. Sansasyonel başlık dili.
7. **Google News'te yoğunlaşma.** Tek bir site (halk54) Sakarya yerel siyaset ve meclis aramalarının yarısını alıyor. Bu kırılgan bir liderlik: yayın kalitesi değil, düzenli ve hızlı yayın akışıyla kazanılmış.
8. **Eski/terk edilmiş varlıklar.** sakaryagundem.com (Joomla 2007), sakaryahaber.com (köklü alan adı, düşük trafik). Satın alma veya ortaklık için aday olabilirler (değerlendirilmedi).

## Farklılaşma fırsatları

1. **16 ilçe haber merkezi:** Her ilçe için kalıcı bir sayfa: ilçe haber akışı, ilçe belediyesi/meclis, muhtarlıklar, servisler. Özellikle Geyve, Pamukova, Taraklı, Kaynarca, Kocaali, Ferizli, Söğütlü ve Karapürçek'te rakip yok. "Geyve" gibi sorgularda Google News'i şu an il geneli bir site dolduruyor.
2. **Otomasyonla gerçek servis katmanı** (otomasyon + 1 editör modeline uygun): SEDAŞ elektrik ve SASKİ su kesintisi (ilçe ve mahalle bazında, günlük, yapılandırılmış), nöbetçi eczane, Sapanca Gölü seviyesi, okul tatili ve ulaşım duyuruları, deprem. Amaç, ulusal sitelerin kazandığı servis sorgularını geri almak ve push/WhatsApp ile doğrudan dağıtım kanalı kurmak. (Liderin gücü doğrudan trafik.)
3. **Yerel siyaset veri katmanı:** Büyükşehir ve 16 ilçe belediye meclisinin gündemi ve kararları için aranabilir bir arşiv, karar özetleri, oylama/vaat takibi ve ihale takibi. Tarafsız ama derin. Mevcut sitelerin hiçbirinde yok. Etki ve prestij hedefiyle de uyumlu.
4. **Bülten kopyasına karşı "değer katılmış bülten":** Basın bültenini otomasyonla al, editör tek satır bağlam/veri ekleyip yeniden yazsın. Bu, 10 sitedeki aynı metinden ayrışır ve Google'ın kopya içerik filtresine takılmaz.
5. **Hız ve sade reklam:** Liderin 17 reklam alanına karşı ölçülü reklam ve CWV'si iyi bir site, okur deneyiminde ve Google Discover uygunluğunda avantaj sağlar. (Gerçek CWV ölçümü ile teyit edilmeli.)
6. **Google News'e erken ve hızlı giriş:** Google News'teki liderlik tek bir sitenin düzenli ve hızlı yayınına dayanıyor. Doğru yapısal veri, yazar sayfaları ve ilçe/meclis haberlerinde hız ile kazanılabilir bir alan.
7. **Çoklu il genişleme sırası için not:** Aynı boşluklar Kocaeli, Bolu ve Düzce'de de var. Bilecik en düşük rekabetli, Kocaeli en büyük ama en rekabetçi pazar.
