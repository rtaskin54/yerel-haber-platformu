# Harita: Yerel Haber Platformu (Sakarya pilotu)

Labels: wayfinder:map

## Destination

Sakarya pilotu için **onaylanmış karar paketi** (konumlandırma, içerik operasyonu, trafik stratejisi, gelir modeli, MVP kapsamı, teknik mimari, marka) + **müşteri sunum dosyası** + **tıklanabilir demo**. Bu noktada yapım işi "kodlamaya başla" diye devredilebilir ve müşteri ikna edilmeye hazırdır.

## Notes

- Alan: Türkiye'de yerel dijital haber yayıncılığı. Dil: Türkçe. Terimler için `GLOSSARY.md` (Platform, Kiracı, Yayın, İl Ağı, Pilot).
- Her oturum grilling biletlerinde `grilling` + `domain-modeling` skill'lerini çağırır; terimler netleştikçe `GLOSSARY.md` güncellenir.
- **İstisna (yürütme izni):** Demo prototipi ve sunum dosyası haritanın içinde üretilir — varış noktasının parçasıdır.
- Sabit kararlar (ilk grilling oturumu):
  - Altyapı **geliştiriciye ait, çok kiracılı Platform**; müşteri ilk ve en büyük Kiracı, markası ileride İl Ağı'na büyüyebilir.
  - "Siyasi" = **yerel siyaset haberine ağırlık**, tarafsız yayın çizgisi; parti sesi değil.
  - Müşterinin amacı **etki ve prestij**.
  - Müşterinin **içerik üretme gücü yok** → içerik modeli: **otomasyon + 1 editör**, ileride gönüllü muhabir ağı.
  - Pilot: **yalnız Sakarya, 16 ilçe derinliği**; altyapı ilk günden çok il/ilçe destekli.
  - Geliştiricinin geliri: **kurulum + aylık platform ücreti**.
  - Marka **sıfırdan**. Teknik/bütçe kısıtı **yok** (hız ve SEO kritik).
- Araştırma bulguları `research/<ad>` dallarında, `research/` klasöründe durur; dallar birleştirilmez.

## Decisions so far

<!-- kapanan her bilet için bir satır -->

- [Türkiye'de haber sitesi yazılımı pazarı](issues/02-haber-yazilimi-pazari.md): rakipler alan adı başına lisans satıyor, il ağı yönetimini öne çıkaran yerli satıcı bulunamadı; öneri "yönetilen yerel yayın platformu", kurulum ₺75–150 bin + aylık ₺7,5–15 bin (tahmin).
- [Google Search / News / Discover'da yerel haber için güncel kurallar](issues/04-google-kurallari.md): AI serbest ama editör onayı ve şeffaflık şart, kazıyıp yeniden yazmak ihlal; News'e başvuru yok, otomatik; Favorites alan adı düzeyinde çalıştığı için İl Ağı yapısını etkiliyor; AI Mode organik tıklamayı düşürüyor, kazanç son dakika + Discover + doğrudan kitlede.
- [Yasal çerçeve ve Basın İlan Kurumu resmî ilan şartları](issues/03-yasal-cerceve-bik.md): tek editör sorumlu müdür olabilir ve tüm yayının cezai sorumluluğunu taşır; künye, tarih, 2 yıl arşiv, 1 günde cevap/düzeltme zorunlu; BİK resmî ilanı Sakarya'da 8 SGK'lı kadro + günde 25 özgün haber + 10 bin tekil/gün ister → pilotta "yalnız resmî reklam" yolu, resmî ilan sonraki aşama.
- [Sakarya ve çevre illerde rakip haber siteleri analizi](issues/01-rakip-analizi.md): pazarda tek dev (medyabar, ayda ~2,3 milyon ziyaret) ve birbirine benzeyen Daktilo/TE siteleri var; Google News'te halk54 önde; ilçe derinliği, servis aramaları (kesinti, eczane, göl seviyesi) ve meclis/siyaset takibi boş alan; kopya bülten ve yoğun reklam yaygın.
- [Sakarya için otomatik içerik kaynakları](issues/05-otomatik-icerik-kaynaklari.md): RSS yok, sitemap/liste taraması gerekiyor; Valilik + 16 Kaymakamlık + Emniyet/Jandarma/AFAD tek ayrıştırıcıyla taranabiliyor; AFAD deprem servisi açık; Büyükşehir API'si, SASKİ/SEDAŞ kesintileri ve MGM izin/teklif istiyor; ajanslar aboneliksiz kullanımı yasaklıyor (AA ~₺25 bin/ay, İHA ~₺16 bin/ay, anekdot).

## Not yet specified

- **Gönüllü muhabir / okur ihbar ağı**: WhatsApp üzerinden ihbar, doğrulama, teşvik — içerik operasyon modeli netleşince bilete döner.
- **Başarı ölçütleri ve müşteriye verilecek hedefler**: 3/6/12 ayda trafik, Google News'e kabul, BİK eşiği gibi KPI'lar — trafik ve gelir kararlarından sonra keskinleşir.
- **Geliştirici–müşteri sözleşmesi**: platform mülkiyeti, içerik/alan adı mülkiyeti, ayrılık durumu, SLA — gelir modeli ve sunum biletleri ilerledikçe.
- **Editörün (aynı zamanda sorumlu müdür) kim olacağı / işe alımı ve BİK resmî ilan için 8 kişilik kadroya geçişin zamanlaması**: yasal asgari netleşti; içerik operasyonu ve gelir modeli kararlarından sonra bilete döner.
- **İkinci ile genişleme sırası ve tetikleyicisi** (Kocaeli, Düzce, Bolu, Bilecik): pilot kapsamı ve mimari sonrası.

## Out of scope

- Sitenin fiilen yapılması / canlıya alınması — varış noktasından sonraki iş (demo hariç).
- Platformun diğer illerdeki yerel gazetecilere pazarlanması ve satışı — ayrı bir efor.
