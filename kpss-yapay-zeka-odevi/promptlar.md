# Promptlar

Her prompt için önce basit hâlini, sonra geliştirilmiş hâlini yazdım.

## Prompt 1 – Ders programı

**İlk prompt:**
> KPSS için ders programı hazırla.

**Geliştirilmiş prompt:**
> Ben KPSS lisans GY-GK'ya hazırlanan bir adayım. Günde 5 saat çalışabiliyorum. Haftalık programı gün, saat ve ders olarak tablo hâlinde hazırla. Hafta sonu deneme ve yanlış analizi ekle. Zayıf olduğum konu matematik.

**Neden geliştirdim:** Sınav düzeyi, çalışma süresi, çıktı biçimi ve zayıf ders eklendi.

## Prompt 2 – Konu analizi

**İlk prompt:**
> Hangi konulardan soru çıkıyor?

**Geliştirilmiş prompt:**
> Son 5 yılın KPSS GY-GK sorularına göre her dersin en sık çıkan 5 konusunu yaz. Soru sayısı dağılımını ver. Emin olmadığın bilgiyi ayrıca işaretle.

**Neden geliştirdim:** Zaman aralığı, konu sayısı ve "emin değilsen belirt" kuralı eklendi. Bu kural uydurma bilgi riskini azaltır.

## Prompt 3 – Soru havuzunu daraltma

**İlk prompt:**
> Soru havuzunu azalt.

**Geliştirilmiş prompt:**
> Aşağıdaki 100 soruyu konuya göre grupla, aynı bilgiyi ölçen soruları tespit et, her gruptan en öğretici 1-2 soruyu bırak, elenenlerin nedenini yaz.

**Neden geliştirdim:** Hangi ölçütle eleme yapılacağı ve gerekçe istenmesi eklendi.

## Prompt 4 – Konu özeti

**İlk prompt:**
> Matematik özeti yaz.

**Geliştirilmiş prompt:**
> KPSS matematikte en çok çıkan 5 konu için her biri 10 satırı geçmeyen özet, 2 formül ve 1 örnek soru hazırla. Dil sade olsun.

**Neden geliştirdim:** Uzunluk sınırı, içerik yapısı ve dil seviyesi belirtildi.

## Prompt 5 – Deneme sorusu

**İlk prompt:**
> Deneme sorusu yaz.

**Geliştirilmiş prompt:**
> Tarih dersi, Osmanlı kültür ve medeniyeti konusundan 10 soruluk, 5 şıklı, ÖSYM üslubunda test hazırla. Cevap anahtarı ve her cevabın kısa gerekçesini ekle.

**Neden geliştirdim:** Ders, konu, soru sayısı, şık sayısı, üslup ve cevap gerekçesi eklendi.

## İki araçta denenen ortak prompt

> KPSS lisans GY-GK için günde 5 saatlik haftalık ders programı hazırla, tablo olarak ver.

Sonuçlar `karsilastirma.md` dosyasında.

## Prompt geliştirme ilkeleri

1. Rolümü ve sınav düzeyimi belirttim.
2. Süre ve zayıf ders gibi kısıtları ekledim.
3. Çıktı biçimini (tablo, madde sayısı, uzunluk) istedim.
4. Emin olmadığı yerleri işaretlemesini söyledim.
