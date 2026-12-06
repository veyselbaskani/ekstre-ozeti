# Ekstre Özeti

Banka ekstresinden gelir-gider özeti çıkaran, tarayıcıda çalışan küçük bir web uygulaması.

**Canlı adres:** https://veyselbaskani.github.io/ekstre-ozeti/

## Ne işe yarar

Küçük işletme sahipleri bankadan indirdikleri hesap hareketlerine bakıp "para nereye gitti?" sorusuna hızlıca cevap bulamaz. Ekstre Özeti, Excel ekstresini okur, her hareketi açıklamasına göre bir kaleme (maaş, kira, vergi, tedarikçi…) ayırır ve aylık gelir-gider tablosu ile grafiklerini çıkarır.

Dosya tarayıcıdan çıkmaz: uygulamanın sunucusu yoktur, veri hiçbir yere gönderilmez.

## Nasıl kullanılır

1. Canlı adresi açın.
2. **Dosya seç** ile ekstrenizi (`.xlsx`, `.xls`, `.csv`) yükleyin ya da **Örnek veriyle dene** düğmesine basın. Depodaki `ornek-ekstre.xlsx` kurgusal bir örnek dosyadır.
3. Özet rakamlara, grafiklere ve **Özet tablosu**'na bakın. **Hareketler** sekmesinde sarı satırlar kalem seçmenizi bekleyen hareketlerdir.

## Özellikler

- Başlık satırını kendisi bulur (Tarih, Açıklama, Tutar ya da Borç / Alacak, Bakiye); üstteki banka bilgisi satırlarını atlar.
- Anahtar kelime kurallarıyla kalemlere ayırır; kurallar **Kurallar** sekmesinden eklenip silinir ve tarayıcıda saklanır.
- Kurala uymayan hareketleri (örneğin nakit çekim) işaretler; kalem elle seçilebilir.
- Aynı dosya ikinci kez yüklenirse çift kayıt oluşturmaz.
- Özeti Excel'e aktarır ve yazdırır.
- Telefonda da kullanılabilir.

## Sınırlar

- Yalnızca kurgusal örnek dosyayla ve Chrome'da denendi; gerçek banka ekstrelerinde sütun adları farklıysa dosya okunmayabilir.
- Kalemlere ayırma basit anahtar kelime eşleşmesidir; açıklaması belirsiz hareketleri kullanıcının işaretlemesi gerekir.
- Hareketler sayfa kapatılınca silinir; yalnızca kurallar saklanır.
- Muhasebe ya da vergi danışmanlığı yerine geçmez.

## Nasıl geliştirildi

Bu proje, Üretken Yapay Zeka ve Prompt Mühendisliği dersi ödevi için Aralık 2026'da Claude (Anthropic) ile sohbet edilerek geliştirildi. Kodun tamamını yapay zekâ yazdı ve tarayıcıda kendisi test etti. Kullanılan prompt'lar, teknikler ve test sonrası yapılan düzeltmeler [PROMPTS.md](PROMPTS.md) dosyasındadır.

## Kendi bilgisayarınızda çalıştırma

Kurulum gerekmez. Depoyu indirip `index.html` dosyasını tarayıcıda açmanız yeterlidir.

## Kullanılan kütüphaneler

- [SheetJS Community Edition](https://sheetjs.com) 0.18.5 (Apache-2.0): Excel ve CSV okuma, yazma
- [Chart.js](https://www.chartjs.org) 4.4.4 (MIT): grafikler

İkisi de `lib/` klasöründe depoyla birlikte gelir; sayfa dış adresten dosya yüklemez.
