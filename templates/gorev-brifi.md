# GÖREV BRİFİ

> Her yeni veri seti için bu dosyayı doldurup Orkestratör'e verin. Boş bırakılan zorunlu alanlar için Orkestratör analize başlamadan soru sorar.

## 1. Proje *(zorunlu)*
- **Proje adı:**
- **Tarih:**
- **Sahibi / iletişim:**

## 2. Amaç *(zorunlu)*
Bu analizden ne öğrenmek istiyorsunuz? Tek cümleyle:

> Örn. "Birleşme sonrası devralınan üç sistemin verilerinin birbiriyle nasıl ilişkili olduğunu ve ortak müşterileri ortaya çıkarmak."

**Özellikle cevaplanmasını istediğiniz sorular** (varsa):
1.
2.
3.

**Kapsam dışı olanlar** (bakılmasını istemediğiniz şeyler):
-

## 3. Veri *(zorunlu)*
- **Konum:** `workspace/raw/` altına kopyalandı mı? [ ] Evet
- **Yaklaşık boyut:** (GB / satır sayısı biliniyorsa)
- **Kaynağı biliniyor mu?** (hangi sistem, hangi dönem)
- **Bilinen bağlam:** (kolon anlamları, iş kuralları, sözlük — varsa ekleyin; yoksa "bilinmiyor" yazın)

## 4. Gizlilik ve Uyum *(zorunlu)*
- [ ] Veride kişisel veri (PII) var / olabilir
- **Özel kısıtlar:** (KVKK/GDPR, veri yurt dışına çıkamaz, belirli kolonlar hiç okunmamalı vb.)
- **Rapora girebilecek en ayrıntılı düzey:** [ ] Yalnızca toplu istatistik [ ] Maskeli örnek kayıt [ ] Tam örnek kayıt

## 5. Kaynaklar ve Sınırlar
- **Hesaplama ortamı:** (CPU, RAM, disk)
- **Süre sınırı:**
- **Tek sorgu zaman/bellek sınırı:** (varsayılan: 10 dk / RAM'in %70'i)
- **Maliyetli işlemlerden önce onay:** [ ] Evet, sor [ ] Hayır, devam et

## 6. Eşik Tercihleri *(opsiyonel — boş bırakılırsa protokol varsayılanları)*
| Parametre | Varsayılan | Bu proje için |
|---|---|---|
| FK kapsama eşiği | 0.99 güçlü / 0.90 aday | |
| Korelasyon (Spearman) | 0.3 dikkat / 0.5 güçlü | |
| FDR q-değeri | 0.01 | |
| Varlık eşleştirme kesinliği | ≥ %95 | |
| Örneklem boyutu (keşif) | 1M satır | |
| Ek doğrulama turu | en fazla 2 | |

## 7. Beklenen Çıktı
- [ ] Tam analiz raporu (`reports/analiz-raporu.md`)
- [ ] Yönetici özeti
- [ ] Bulgu tablosu (CSV)
- [ ] Varlık grafı dosyaları (nodes/edges)
- [ ] Temiz katman VIEW tanımları
- **Rapor dili:** Türkçe / İngilizce
- **Okuyucu kitlesi:** (yönetici / teknik ekip / ikisi)
