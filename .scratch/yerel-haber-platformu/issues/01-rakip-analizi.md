# Sakarya ve çevre illerde rakip haber siteleri analizi

Type: research
Status: resolved
Blocked by: —

## Question

Sakarya'da (ve karşılaştırma için Kocaeli, Düzce, Bolu, Bilecik'te) okura en çok ulaşan yerel haber siteleri hangileri; her birinin tahmini trafiği, trafik kaynakları (Google/Discover/sosyal), kullandığı yazılım, içerik deseni (ilçe kapsamı, servis içerikleri, siyaset haberi), hız/mobil kalite, reklam yoğunluğu, Google News varlığı ve **zayıf noktaları** neler? Farklılaşmanın yapılabileceği boşluklar nerede?

## Answer

Bulgular: `research/rakip-analizi` dalı, `research/01-rakip-analizi.md` (commit 9522c7c; birleştirilmez). Trafik rakamları Similarweb tahmini; küçük sitelerde sadece sıralama için kullanılmalı.

- **Pazar yapısı.** Tek bir dev var: medyabar.com, ayda yaklaşık 2,3 milyon ziyaret, %60'ı doğrudan trafik. Arkasında uzun bir küçük site kuyruğu var (yaklaşık 3–160 bin): akyazihaber, sakaryayenihaber, halk54, t54, bizimsakarya…
- **Google News'te durum farklı.** halk54.com "Adapazarı" ve "belediye meclisi" sorgularında sonuçların yarısına yakınını alıyor; medyabar burada ikinci.
- **Ürün olarak farksızlar.** Sitelerin neredeyse hepsi Daktilo ya da TE Bilişim kullanıyor; menüleri, servis kutuları ve reklam düzenleri aynı. Lider sitede ana sayfada 17 reklam alanı var.
- **Kopya içerik yaygın.** Aynı bülten 5–10 sitede birebir yayımlanıyor.
- **Boşluklar:**
  - **İlçe derinliği yok.** 8 ilçenin güçlü bir dijital yayını yok.
  - **Servis aramalarını ulusal siteler alıyor** (nöbetçi eczane, elektrik kesintisi). SASKİ su kesintisi ve Sapanca Gölü seviyesi için düzenli sayfa yok.
  - **Yerel siyasette meclis kararı / oylama / vaat takibi yapan yok.**
- **Karşılaştırma illeri (tahmin):** ozgurkocaeli yaklaşık 1,5 milyon, bolugundem yaklaşık 429 bin, oncurtv yaklaşık 261 bin, bilecik11 yaklaşık 40 bin. En zayıf rekabet Bilecik'te.
- **Fırsatlar:** ilçe sayfaları, otomasyonla beslenen servis katmanı, meclis kararı arşivi, editörün değer kattığı bülten haberleri, hızlı ve az reklamlı site, Google News'te erken görünürlük.
- **Sınırlar:**
  - Hız (Core Web Vitals) ölçülemedi.
  - oncurtv'nin yazılımı tespit edilemedi.
  - Yazılım dağılımı [haber yazılımı pazarı](02-haber-yazilimi-pazari.md) bulgusuyla kısmen çelişiyor (orada 4 Sakarya sitesinden 1'inde Gazisoft görülmüştü).
