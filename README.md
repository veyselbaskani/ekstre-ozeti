# Ekstre Özeti

Banka hesabı ve kredi kartı ekstresinden gelir-gider özeti çıkaran, tarayıcıda çalışan küçük bir web uygulaması.

**Canlı adres:** https://veyselbaskani.github.io/ekstre-ozeti/

## Ne işe yarar

Küçük işletme sahipleri bankadan indirdikleri hesap hareketlerine bakıp "para nereye gitti?" sorusuna hızlıca cevap bulamaz. Kredi kartıyla yapılan harcamalar ise banka ekstresinde tek satırlık "kredi kartı ödemesi" olarak görünür; ayrıntısı kart ekstresindedir.

Ekstre Özeti, banka hesabı ve kredi kartı ekstrelerini (Excel, CSV ya da PDF) okur, dosyanın hangi tür olduğunu kendisi tanır, her hareketi açıklamasına göre bir kaleme (maaş, kira, vergi, akaryakıt, yemek…) ayırır ve aylık gelir-gider tablosu ile grafiklerini çıkarır.

Dosya tarayıcıdan çıkmaz: uygulamanın sunucusu yoktur, veri hiçbir yere gönderilmez.

## Nasıl kullanılır

1. Canlı adresi açın.
2. **Dosya seç** ile ekstrelerinizi (`.xlsx`, `.xls`, `.csv`, `.pdf`) yükleyin; birden çok dosya birlikte seçilebilir. Ya da **Örnek veriyle dene** düğmesine basın.
3. Özet rakamlara, grafiklere ve **Özet tablosu**'na bakın. **Hareketler** sekmesinde sarı satırlar kalem seçmenizi bekleyen hareketlerdir.

Depodaki örnek dosyalar kurgusaldır:

| Dosya | İçerik |
|---|---|
| `ornek-ekstre.xlsx` | Banka hesabı ekstresi, Excel (39 hareket) |
| `ornek-banka-ekstresi.pdf` | Aynı 39 hareketin PDF hâli (Borç / Alacak / Bakiye sütunlu) |
| `ornek-kart-ekstresi.pdf` | Kredi kartı ekstresi, PDF (41 hareket) |

Örnek ekstrelerdeki işlemler kurgusaldır; işyeri adları yalnızca kalem kurallarını göstermek için kullanılmıştır.

## Özellikler

- **Excel, CSV ve PDF okur.** Excel ve CSV'de başlık satırını kendisi bulur (Tarih, Açıklama, Tutar ya da Borç / Alacak, Bakiye). PDF'te tarihle başlayıp tutarla biten satırları hareket olarak okur; sütunları tablo başlığının konumundan tanır.
- **Banka ve kartı ayırır.** Dosyanın banka hesabı mı kredi kartı ekstresi mi olduğunu üstündeki bilgilerden tanır; yanlış tanırsa tür dosya listesinden değiştirilir. Hareketler hesaba göre süzülür, giderin ne kadarının banka hesabından ne kadarının kartla yapıldığı ayrıca gösterilir.
- **Kart ödemesini iki kez saymaz.** Ayrıntı aşağıda.
- Anahtar kelime kurallarıyla kalemlere ayırır; kurallar **Kurallar** sekmesinden eklenip silinir ve tarayıcıda saklanır. Büyük-küçük harf ve Türkçe karakter farkı gözetmez ("MIGROS" ile "migros" aynıdır).
- Kurala uymayan hareketleri işaretler; kalem elle seçilebilir.
- Aynı dosya ikinci kez yüklenirse çift kayıt oluşturmaz; aynı gün aynı tutarda iki ayrı harcamayı ise korur.
- Şifreli PDF'in şifresini tarayıcıda sorar; şifre hiçbir yere gönderilmez ve saklanmaz.
- Özeti Excel'e aktarır ve yazdırır. Telefonda da kullanılabilir.

## Kart ödemeleri nasıl sayılır

- Kart ekstresindeki **harcama** giderdir.
- Karta yapılan **ödeme** gelir ya da gider değildir; "Aktarım (özet dışı)" kalemine alınır.
- Aynı ödeme banka ekstresinde de görünüyorsa (tutar aynı, tarih farkı en çok 5 gün) iki satır eşleştirilir ve banka tarafı da özete katılmaz. Böylece harcama yalnızca bir kez, kart ekstresinden sayılır.
- Kart ekstresi yüklenmemişse bankadaki kart ödemesi "Kredi Kartı Ödemesi" kalemiyle gider kalır.
- **İade** ayrı bir gelir kalemi ("Kart İadesi") olarak gösterilir.
- Dövizli harcamada TL karşılığı alınır.

## Sınırlar

- Yalnızca kurgusal dosyalarla ve Chrome'da denendi. PDF okuma, bu depo için üretilen beş farklı kurgusal düzenle sınandı; gerçek bir bankanın PDF'inde düzen farklıysa satırlar okunmayabilir.
- Taranmış (yalnızca görüntü) PDF okunmaz; bankanın internet şubesinden indirilen özgün PDF gerekir.
- Tür tanıma anahtar kelimeye dayanır; yanılabilir. Dosya listesindeki tür kutusundan düzeltilir.
- Kart ödemesi eşleştirmesi tutarın birebir aynı olmasına bakar; kısmi ödemeler eşleşmez. Bir ödeme, önceki dönemin harcamalarına aittir: o dönemin kart ekstresi yüklenmemişse harcamaları özette görünmez. Doğru sonuç için ilgili bütün dönemlerin ekstresini yükleyin.
- Taksitli alışverişte ekstrede yazan taksit tutarı sayılır.
- Kalemlere ayırma basit anahtar kelime eşleşmesidir; açıklaması belirsiz hareketleri kullanıcının işaretlemesi gerekir.
- Hareketler sayfa kapatılınca silinir; yalnızca kurallar saklanır.
- Muhasebe ya da vergi danışmanlığı yerine geçmez.

## Nasıl geliştirildi

Bu proje, Üretken Yapay Zeka ve Prompt Mühendisliği dersi ödevi için Aralık 2026'da Claude (Anthropic) ile sohbet edilerek geliştirildi. Kodun tamamını yapay zekâ yazdı ve tarayıcıda kendisi test etti. İki tur prompt, kullanılan teknikler, geliştirme sırasında bulunan sorunlar ve test sonuçları [PROMPTS.md](PROMPTS.md) dosyasındadır.

## Kendi bilgisayarınızda çalıştırma

Kurulum gerekmez. Depoyu indirip `index.html` dosyasını tarayıcıda açmanız yeterlidir; PDF okuma da bu şekilde çalışır.

## Kullanılan kütüphaneler

- [SheetJS Community Edition](https://sheetjs.com) 0.18.5 (Apache-2.0): Excel ve CSV okuma, yazma
- [Chart.js](https://www.chartjs.org) 4.4.4 (MIT): grafikler
- [PDF.js](https://mozilla.github.io/pdf.js/) 6.5.438 (Apache-2.0, Mozilla): PDF'ten metin çıkarma. Lisans metni `lib/pdfjs-LICENSE.txt` dosyasındadır.

Hepsi `lib/` klasöründe depoyla birlikte gelir; sayfa dış adresten dosya yüklemez. PDF.js yalnızca ilk PDF seçildiğinde yüklenir.

PDF.js'in resmî dağıtımı modül biçimindedir ve dosyadan açılan sayfada yüklenemez. Bu yüzden resmî dosyalar [esbuild](https://esbuild.github.io) ile tek parça klasik betiğe çevrilmiştir; kaynak kodda elle değişiklik yapılmamıştır:

```
npm pack pdfjs-dist@6.5.438 && tar xzf pdfjs-dist-6.5.438.tgz
npx esbuild package/legacy/build/pdf.min.mjs --bundle --minify --format=iife --global-name=pdfjsLib --outfile=lib/pdf.min.js
npx esbuild package/legacy/build/pdf.worker.min.mjs --bundle --minify --format=iife --global-name=pdfjsWorker --outfile=lib/pdf.worker.min.js
```
