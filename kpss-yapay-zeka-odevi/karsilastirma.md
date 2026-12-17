# Çıktı Karşılaştırmaları

## 1. İlk prompt ve geliştirilmiş prompt sonucu

Claude ile yaşadığım gerçek süreç:

- **İlk mesajım** ("soru havuzunu daralt, bana yardımcı ol") genel bir cevap getirdi: yapabileceklerin listesi verildi ve hangi KPSS bölümüne çalıştığım soruldu. Kullanabileceğim somut bir ürün çıkmadı.
- **Ayrıntılı mesajım** (gün, saat, ders programı ve çıkmış soru analizi istemek) tablo hâlinde haftalık program ve konu öncelikleri üretti.

| Ölçüt | İlk prompt | Geliştirilmiş prompt |
|---|---|---|
| Kişiye özel olma | Düşük | Yüksek |
| Kullanılabilir çıktı | Liste, yönlendirme | Tablo, uygulanabilir plan |
| Ek soru gerekliliği | Çok | Az |

**Sonuç:** Prompt ne kadar bağlam, kısıt ve çıktı biçimi içerirse cevap o kadar işe yarıyor.

## 2. Aynı promptun iki araçta denenmesi

**Prompt:** KPSS lisans GY-GK için günde 5 saatlik haftalık ders programı hazırla, tablo olarak ver.

| Ölçüt | Claude | `[DOLDUR: 2. araç]` |
|---|---|---|
| Program düzeni | Gün-saat-ders tablosu verdi, hafta sonu deneme ekledi | `[DOLDUR]` |
| Hoca bilgisi | İsim uydurmadı, boş bıraktı ve bilgi istedi | `[DOLDUR]` |
| Güncel bilgi | Web aramasıyla sınav takvimini kontrol etti | `[DOLDUR]` |
| Dil ve anlaşılırlık | Sade, Türkçe | `[DOLDUR]` |
| Uydurma bilgi var mı? | Fark etmedim | `[DOLDUR]` |

**Değerlendirme:** `[DOLDUR: Hangi araç daha kullanışlıydı, neden?]`

## 3. Bilgilerin doğruluk kontrolü

| Bilgi | Kaynak / yöntem | Sonuç |
|---|---|---|
| KPSS Lisans her yıl, ön lisans ve ortaöğretim 2 yılda bir yapılır; sonraki ön lisans/ortaöğretim 2028'de | Haber siteleri (Dünya, Milli Gazete) ve ÖSYM takvimi | Doğrulandı. Resmî teyit için osym.gov.tr bakılmalı |
| 2026 ön lisans sınavı 4 Ekim, ortaöğretim 25 Ekim | Haber siteleri (NTV, Habertürk, Cumhuriyet) | Doğrulandı |
| Soru dağılımı: Türkçe 30, Matematik 30, Tarih 27, Coğrafya 18, Vatandaşlık 9, Güncel 6 | Yapay zekânın genel bilgisi | `[DOLDUR: ÖSYM kılavuzuyla karşılaştırdım, sonuç:]` |
| En sık çıkan konular | Yapay zekâ analizi | Kesin sayılar için ÖSYM'nin çıkmış soru kitapçıkları gerekli. `[DOLDUR: kontrol sonucu]` |
| Hoca isimleri | Yapay zekânın uydurma riski var | Kendi aldığım kurslardan doldurdum |

**Not:** Yapay zekânın verdiği bilgiyi tek kaynağa dayandırmadım, resmî veya birden fazla kaynakla kontrol ettim.
