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

## 4. İkinci tur: kredi kartı ekstresi ve PDF

### 4.1 İstek

İlk sürüm yayımlandıktan sonra gelen istek (yazım düzeltilerek):

> Biraz daha detaylandır: yalnızca banka ekstresi olmasın, kredi kartı ekstresini de okusun, PDF biçiminde; bunu ayırmasını sağlasın. Buna uygun profesyonel bir prompt yaz, uygula ve testlerini yap.

Bu istek de birkaç soruyu açık bırakıyordu:

- "Ayırmak" ne demek: dosyanın banka mı kart mı olduğunu tanımak mı, hareketleri hesaba göre ayrı göstermek mi?
- Karta yapılan ödeme gelir mi, gider mi? Aynı ödeme hem banka hem kart ekstresinde görünürse ne olacak?
- PDF düzeni bankadan bankaya değişir; hangi düzenler okunacak? Şifreli ya da taranmış PDF gelirse ne olacak?

İlk turdaki gibi, bu soruları cevaplayan ayrıntılı tanımı yapay zekâ yazdı; kod o tanıma göre değiştirildi.

### 4.2 Yapılandırılmış prompt (yapay zekânın yazdığı)

**Bağlam.** Ekstre Özeti şu an yalnızca banka hesabı ekstresini Excel ya da CSV olarak okuyor. Kullanıcı işletme harcamalarının bir kısmını şirket kredi kartıyla yapıyor; kart ekstresi bankadan çoğunlukla PDF olarak geliyor. Banka ekstresinde bu harcamalar tek satırlık "kredi kartı ödemesi" olarak görünüyor, paranın nereye gittiği anlaşılmıyor.

**Görev.** Uygulamayı, banka hesabı ve kredi kartı ekstrelerini Excel, CSV ya da PDF olarak okuyacak ve ikisini birbirinden ayıracak şekilde genişlet. Mevcut davranışı bozma.

**"Ayırmak"ın tanımı.** İki şey: (a) yüklenen dosyanın banka hesabı ekstresi mi kredi kartı ekstresi mi olduğunu kendiliğinden tanımak; (b) hareketleri hesaba göre ayrı gösterebilmek ve gideri "banka hesabından" ve "kredi kartıyla" diye ayrı toplamak.

**Gereksinimler.**
1. PDF'ten metin tarayıcıda çıkarılsın. Hareket satırı, tarihle başlayıp tutarla biten satırdır. Tabloda başlık satırı varsa sütunlar (Tutar, Borç, Alacak, Bakiye, Döviz Tutarı) başlığın yatay konumundan tanınsın; başlık yoksa satırdaki son tutar esas alınsın.
2. Dosya türü, tablonun üstündeki bilgi alanından ve başlıktan tanınsın (kart no, hesap kesim tarihi, son ödeme tarihi, limit → kart; IBAN, hesap no, bakiye sütunu → banka). Tanıma yanlışsa kullanıcı türü dosya listesinden değiştirebilsin.
3. Kart ekstresinde harcama gider sayılsın. Harcamaların artı mı eksi mi yazıldığı bankaya göre değiştiği için yön, ödeme dışındaki satırların çoğunluğundan çıkarılsın; ödemeyi "+" ile gösteren düzen de tanınsın.
4. Kart harcamaları için kalemler ve varsayılan kurallar eklensin (akaryakıt, yemek-market, seyahat-konaklama, yazılım-abonelik, kart ücreti).
5. Hareket listesinde hesap sütunu ve hesaba göre süzgeç olsun; kalem grafiği banka ve kartı ayrı renkle göstersin; özet tablosunda giderin banka ve kart payı ayrıca yazsın.
6. Dosya listesi görünsün: ad, biçim, tür, hareket sayısı; dosya tek tek kaldırılabilsin.

**Muhasebe kuralları.**
- Karta yapılan ödeme gelir değildir; özete katılmaz ("aktarım").
- Aynı ödeme banka ekstresinde de görünüyorsa (tutar aynı, tarih farkı en çok 5 gün) iki satır eşleştirilsin ve banka tarafı da özete katılmasın. Yoksa harcama bir kez kart ekstresinden, bir kez de banka ödemesinden olmak üzere iki kez gider yazılır.
- Kart ekstresi yüklenmemişse bankadaki kart ödemesi eskisi gibi gider kalır.
- İade, ödeme değildir; ayrı bir gelir kalemi olarak gösterilsin.
- Dövizli harcamada TL karşılığı alınsın; döviz tutarı TL sanılmasın.

**Kenar durumları.**
- Şifreli PDF: şifre tarayıcıda sorulsun, hiçbir yere gönderilmesin; yanlış şifrede yeniden sorulsun, vazgeçilirse anlaşılır bir ileti verilsin.
- Taranmış (yalnızca görüntü) PDF ve PDF olmayan dosya: anlaşılır ileti.
- Açıklaması alt satıra taşan hareketler tek hareket olarak okunsun.
- Önceki dönem borcu, toplam satırı ve dönem özeti kutusu hareket sayılmasın.
- Aynı gün aynı tutarda iki ayrı harcama, "çift kayıt" sanılıp teke düşürülmesin; aynı dosyanın ikinci kez yüklenmesi ise yine atlanmalı.
- Banka açıklamaları çoğu zaman büyük harf ve Türkçe karaktersizdir ("MIGROS", "ODEME"); kurallar buna takılmamalı.

**Kısıtlar.** Öncekiler geçerli: sunucu yok, veri tarayıcıdan çıkmaz, kurulum yok, Türkçe, kurgusal örnek veri. Sayfa, internet olmadan dosyadan açıldığında da çalışmalı. Gerçek bir bankanın logosu ya da adı kullanılmasın.

**Doğrulama.** En az üç farklı kart düzeni ve iki farklı banka düzeniyle kurgusal PDF üret. Her birinde okunan tarih ve tutarları kaynak veriyle satır satır karşılaştır. Toplamları uygulamanın kodundan bağımsız hesapla. İlk sürümün sonuçlarının (39 hareket; gelir 3.835.400,00 TL; gider 2.654.510,00 TL) değişmediğini göster. Neyi deneyemediğini ayrıca yaz.

**Çıktı.** Güncellenmiş `index.html`, kurgusal `ornek-kart-ekstresi.pdf` ve `ornek-banka-ekstresi.pdf`, güncel README ve bu günlük.

### 4.3 Bu prompt'ta ilk turdan farklı kullanılan teknikler

| Teknik | Prompt'taki karşılığı |
|---|---|
| Belirsiz sözcüğü tanımlama | "Ayırmak"ın iki anlamı ayrı ayrı yazıldı |
| Alan bilgisini kural olarak verme | Kart ödemesi gelir değildir; eşleşen ödeme iki kez gider yazılmaz |
| Kenar durumlarını önceden sayma | Şifreli ve taranmış PDF, taşan açıklama, aynı tutarda iki harcama |
| Mevcut davranışı koruma şartı | "İlk sürümün sonuçlarının değişmediğini göster" |
| Ölçülebilir doğrulama | Kaç düzen deneneceği ve neyle karşılaştırılacağı belirtildi |

### 4.4 Geliştirme ve test sırasında bulunanlar

| Bulgu | Nasıl bulundu | Değişiklik |
|---|---|---|
| "MIGROS" Türkçe küçük harfe çevrilince "mıgros" olur ve "migros" kuralına uymaz | Kurallar yazılırken | Karşılaştırmadan önce iki taraf da sadeleştiriliyor (küçük harf, ı→i, ş→s, ğ→g, ü→u, ö→o, ç→c) |
| Kart ekstresinin üstündeki özet kutusu (hesap kesim tarihi, son ödeme tarihi, dönem borcu) tarihle başlayıp tutarla bittiği için hareket sayılacaktı | Deneme PDF'i hazırlanırken | Tablo başlığından önceki satırlar hareket sayılmıyor, yalnızca tür tanımada kullanılıyor |
| Hücresi dikeyde ortalanmış, üç satıra taşan açıklamada ilk satır tarihin üstünde kalıyor; açıklamanın başı ("MAAŞ ÖDEMESİ…") kaybolup hareket yanlış kaleme gidecekti | Deneme PDF'inin görüntüsüne bakılırken | Tarihsiz satırlar, iki hareket arasındaki en büyük dikey boşluktan bölünüp üstteki ya da alttaki harekete bağlanıyor |
| Aynı gün aynı işyerinde aynı tutarda iki harcama, çift kayıt kuralına göre teke düşecekti | Kurgusal veri hazırlanırken | Çift kayıt anahtarına dosya içindeki sıra numarası eklendi |
| pdf.js'in resmî dağıtımı yalnızca modül biçiminde; dosyadan açılan sayfada modül yüklenemiyor | Kütüphane seçilirken | Resmî dosyalar esbuild ile klasik betiğe çevrilip `lib/` klasörüne kondu (komutlar README'de) |
| Kalem grafiğinde kalem sayısı 13'e çıkınca her ikinci kalemin adı gizlendi | Ekran görüntüsünde | Grafik yüksekliği kalem sayısıyla artıyor, bütün adlar yazılıyor |
| "Kart" etiketi, sayfadaki kutuların stil sınıfıyla aynı adı aldığı için satırda yukarı kaymıştı | Ekran görüntüsünde | Etiketin sınıf adı değiştirildi |

### 4.5 Doğrulanan sonuçlar

Başsız Chrome'da 51 kontrol hem yerel sunucudan hem doğrudan dosyadan açılan sayfada çalıştırıldı; 51'i de geçti. Hepsi kurgusal veriyle yapıldı.

| Deneme | Sonuç |
|---|---|
| Yalnızca banka Excel'i (ilk sürümle aynı dosya) | 39 hareket; gelir 3.835.400,00, gider 2.654.510,00, net 1.180.890,00; 3 bekleyen. İlk sürümle aynı |
| Banka Excel'i + kart PDF'i | 80 hareket; gelir 3.836.600,00, gider 2.654.340,67, net 1.182.259,33; 9 bekleyen. Bağımsız hesapla aynı |
| Kart ödemeleri | 3 ödeme (96.640,00 TL) banka ekstresindeki karşılığıyla eşleşti; iki tarafta da özete katılmadı |
| Kart PDF'inden okunan 41 hareket | Tarih, tutar, yön ve açıklamalar (Türkçe harfler dahil) kaynakla birebir; 19,99 USD tutarı TL sanılmadı |
| Aynı gün aynı tutarda iki harcama | Üç ayda 6 satırın 6'sı da korundu |
| Aynı PDF ikinci kez | 41 hareketin tamamı atlandı |
| Banka PDF'i (Borç / Alacak / Bakiye sütunlu) | 39 hareket, tutar ve bakiyeler Excel'dekiyle birebir; ardından Excel yüklenince 39'u da atlandı |
| Kart düzeni C: iki tarih sütunu, "TL" ekli tutar, ödemede "+", özet kutusu, iki sayfa, taşan açıklama | 41 hareket doğru; özet kutusu, önceki dönem borcu ve toplam satırı atlandı |
| Kart düzeni D: başlıksız, GG/AA/YYYY, harcamalar eksi | 41 hareket doğru; yön çoğunluktan çıkarıldı |
| Banka düzeni E: tarih ve saat, işaretli tek tutar, dikeyde ortalanmış üç satırlık açıklama | 39 hareket doğru; açıklamalar baştan sona birleşti, kalemler değişmedi |
| Excel biçiminde kart ekstresi | Kart olarak tanındı, tutarlar doğru |
| Şifreli PDF | Yanlış şifrede yeniden sordu; doğru şifreyle okudu; vazgeçince ileti verdi |
| Taranmış PDF ve PDF olmayan dosya | Anlaşılır ileti; veri eklenmedi |
| Türü elle değiştirme, dosya kaldırma, hesap süzgeci, arama, elle kalem, kural ekleme, Excel'e aktarma | Çalıştı |
| Telefon genişliği (390 px), tarayıcı konsolu | Yatay taşma yok; hata yok |

**Denenemeyenler.** Gerçek bir bankanın ürettiği PDF (yalnızca burada üretilen beş kurgusal düzen denendi; gerçek ekstrelerde düzen farklıysa satırlar okunmayabilir). Chrome dışındaki tarayıcılar. Kısmi kart ödemesi ve birden çok kart.

## 5. Sonraki istekler

Yeni istekler geldikçe bu dosyaya eklenecek.
