# Sakarya için otomatik içerik kaynakları

Type: research
Status: resolved
Blocked by: —

## Question

Sakarya ve 16 ilçesi için otomatik ya da yarı otomatik olarak çekilebilecek içerik kaynakları neler ve nasıl erişilir: Valilik, Büyükşehir ve ilçe belediyeleri, emniyet/jandarma, AFAD, Kandilli deprem, SASKİ/SEDAŞ kesinti duyuruları, nöbetçi eczane, hava durumu, vefat ilanları, meclis gündemleri, resmî sosyal medya hesapları (RSS/API/scraping uygunluğu)? Haber ajansları (AA, İHA, DHA, ANKA vb.) aboneliklerinin fiyatı ve yeniden yazma/yayın koşulları neler?

## Answer

Bulgular: `research/otomatik-icerik-kaynaklari` dalı, `research/05-otomatik-icerik-kaynaklari.md` (commit f80f310; birleştirilmez). Siteler 10.12.2026'da tek tek incelendi.

- **RSS yok.** Valilik, Büyükşehir, 16 belediye, Emniyet, Jandarma ve AFAD İl'in hiçbirinde RSS yok. Yeni içerik sitemap üzerinden ya da liste sayfası taranarak yakalanıyor.
- **Tek ayrıştırıcı, 20 site.** Valilik, 16 Kaymakamlık, Emniyet, Jandarma ve AFAD İl aynı Bakanlık yazılımını kullanıyor. Belediyelerin her biri farklı yazılımda.
- **Deprem için en iyi kaynak AFAD'ın açık servisi.** İlçe/mahalle bilgisini hazır veriyor; Kandilli yedek.
- **Büyükşehir API'si izin istiyor.** Haber, duyuru, meclis kararı ve eczane verisi veren bir API var, ama yalnızca belediye sitesinden gelen istekleri kabul ediyor. Yazılı izin olmadan kullanılmaz.
- **Kesinti verisi için resmî talep gerekiyor.**
  - Su: sakarya-saski.gov.tr (saski.gov.tr Samsun'un kurumu). Liste JS ile yükleniyor.
  - Elektrik: SEDAŞ'ta yalnız il/ilçe/mahalle seçilerek sorgulanabiliyor.
- **Vefat ilanları.** Büyükşehir sayfası reCAPTCHA arkasında. Hendek, Erenler ve Arifiye'nin sayfaları açık. KVKK değerlendirmesi gerekiyor.
- **Meclis gündem ve kararları** Büyükşehir ile 10 ilçede ayrı sayfalarda yayımlanıyor → yerel siyaset haberinin çekirdeği.
- **Hava durumu ücretli.** MGM veri satıyor; Open-Meteo'nun ticari kullanımı ücretli. İkisinin de fiyatı bilinmiyor.
- **Ajanslar (AA, ANKA, DHA):** İçeriklerini abonelik ya da izin olmadan kullanmayı açıkça yasaklıyor. Resmî fiyat yayımlamıyorlar. Forumdaki anekdotlara göre AA aylık yaklaşık ₺25 bin + KDV, İHA aylık yaklaşık ₺16 bin. Yazılı teklif alınmalı.
- **Doğrulanmayanlar:** ilan.gov.tr'ye erişim, Meta Graph API izinleri, eczane verisinin kaynağı, Ferizli Belediyesi'nin sitesi (bakımdaydı).
