# Prompt günlüğü

Bu dosya, Ekstre Özeti'nin yapay zekâ ile nasıl geliştirildiğini kayıt altına alır. Proje, Claude (Anthropic) ile sohbet edilerek Aralık 2026'da geliştirildi; kodun tamamını yapay zekâ yazdı.

Kullanılan yöntem **meta-prompting**: önce kısa bir istek verildi ve yapay zekâdan, bu isteği kendisine verilecek ayrıntılı bir proje tanımına (yapılandırılmış prompt'a) çevirmesi istendi. Kod bu tanıma göre yazıldı.

## 1. İlk istek (özet)

> Ödev için sıfırdan, herkese açık bir depoda yayımlanacak küçük bir proje geliştirelim. Konu: banka ekstresinden gelir-gider özeti. Canlı bir adresten açılabilsin. Proje tanımını da sen oluştur; her şey profesyonel olsun.

Bu istek tek başına şu soruları açık bırakıyordu: kim kullanacak, hangi dosya biçimi, veriler nereye gidecek, "özet" tam olarak ne, işin bittiği nasıl anlaşılacak.

## 2. Yapılandırılmış prompt (yapay zekânın yazdığı proje tanımı)

**Bağlam ve kullanıcı.** Kullanıcı küçük bir işletmenin sahibi; muhasebe bilgisi sınırlı, bankasının internet şubesinden hesap hareketlerini Excel olarak indirebiliyor. Ay sonunda paranın nereye gittiğini görmek istiyor, ama dosyasını bir yere yüklemeye çekiniyor.

**Görev.** Tarayıcıda çalışan, tek sayfalık "Ekstre Özeti" adlı bir web uygulaması yaz.

**Gereksinimler.**
1. `.xlsx`, `.xls` ya da `.csv` ekstre yüklenebilsin; ayrıca dosyasız denemek için "Örnek veriyle dene" düğmesi olsun. Sütunlar başlık satırından tanınsın (Tarih, Açıklama, Tutar ya da Borç / Alacak, varsa Bakiye); başlığın üstündeki banka bilgisi satırları atlansın.
2. Hareketler, açıklamadaki anahtar kelimelere göre gelir-gider kalemlerine kendiliğinden ayrılsın. Kurala uymayanlar işaretlensin; kullanıcı kalemi elle seçebilsin ve kendi kuralını ekleyip silebilsin.
3. Kalem × ay özet tablosu, toplam gelir, toplam gider ve net tutar gösterilsin.
4. İki grafik olsun: aylara göre gelir ve gider; kalemlere göre gider.
5. Aynı dosya ikinci kez yüklenirse çift kayıt oluşmasın; kaç hareketin atlandığı söylensin.
6. Özet Excel'e aktarılabilsin ve yazdırılabilsin.

**Kısıtlar.**
- Sunucu yok: dosya tarayıcıdan çıkmasın, hiçbir yere gönderilmesin. Bunu arayüzde açıkça yaz.
- Tek HTML dosyası, kurulum gerektirmesin; statik olarak yayımlanabilsin.
- Arayüz Türkçe; tutarlar Türkçe biçimde (1.234,56) gösterilsin.
- Örnek veri kurgusal olsun; gerçek kişi ya da firma verisi kullanılmasın.
- Telefonda da okunabilsin; klavyeyle kullanılabilsin.

**Doğrulama.** Bitirmeden önce uygulamayı gerçek bir tarayıcıda çalıştır: dosya yükle, toplamları bağımsız hesaplanan değerlerle karşılaştır, aynı veriyi ikinci kez yükleyip çift kayıt olmadığını gör, kalem seçmeyi ve kural eklemeyi dene, Excel çıktısını aç. Neyi denediğini ve neyi deneyemediğini ayrı ayrı raporla.

**Çıktı.** `index.html`, `README.md` ve bu prompt günlüğü.

### Bu prompt'ta kullanılan teknikler

| Teknik | Prompt'taki karşılığı |
|---|---|
| Bağlam ve hedef kullanıcı verme | "Küçük işletme sahibi, muhasebe bilgisi sınırlı…" |
| Görevi numaralı gereksinimlere bölme | 1–6 numaralı maddeler |
| Açık kısıtlar | Sunucu yok, tek dosya, Türkçe, kurgusal veri |
| Doğrulama şartı | "Bitirmeden önce gerçek tarayıcıda çalıştır… raporla" |
| Çıktı biçimini belirtme | Üretilecek dosyaların listesi |

## 3. Test sonrası yapılan düzeltmeler

Uygulama başsız bir tarayıcıda (Chrome) denendi. Bulunanlar ve yapılan değişiklikler:

| Bulgu | Değişiklik |
|---|---|
| Kütüphaneler dış adresten (CDN) yükleniyordu; internet kısıtlı bir ortamda sayfa çalışmadı | SheetJS ve Chart.js depoya (`lib/`) eklendi. "Tek HTML dosyası" kısıtı "kurulum gerektirmeyen statik site" olarak gevşetildi |
| Telefon genişliğinde (390 px) sayfa yatayda 182 px taşıyordu | Grafik ve kart sütunlarına `min-width:0` verildi; taşma 0 px oldu |
| Tarayıcı simgesi (favicon) olmadığı için konsolda 404 hatası vardı | Sayfa içine gömülü bir simge eklendi |

Doğrulanan sonuçlar (kurgusal örnek veriyle): 39 hareket okundu; toplam gelir 3.835.400,00 TL, toplam gider 2.654.510,00 TL, net 1.180.890,00 TL. Aynı veri ikinci kez yüklendiğinde 39 hareketin tamamı atlandı. Elle kalem seçme, kural ekleme, kuralları sıfırlama ve Excel'e aktarma çalıştı.

Denenemeyenler: gerçek bir bankanın ekstre dosyası (yalnızca kurgusal örnek dosya denendi) ve Chrome dışındaki tarayıcılar.

## 4. Sonraki istekler

Bu bölüme, uygulama denendikten sonra istenen değişiklikler ve her birinin sonucu eklenecek.
