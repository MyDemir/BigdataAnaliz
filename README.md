# Bilinmeyen Veri Analiz Ajan Takımı

İçeriği önceden bilinmeyen büyük veri setlerini envanterleyen, profilleyen, tablolar/kolonlar/varlıklar arasındaki **ilişkileri kanıta dayalı** keşfeden ve her bulguyu iki bağımsız denetimden (kod + sonuç) geçiren çok ajanlı bir analiz takımının talimat dosyaları.

## Mimari

```
                         ┌──────────────────┐
                         │   ORKESTRATÖR    │  plan · görev kartı · faz kapıları · pano
                         └────────┬─────────┘
     ┌──────────┬──────────┬──────┴─────┬───────────┬────────────┐
     ▼          ▼          ▼            ▼           ▼            ▼
  KÂŞİF     PROFİLCİ   KALİTE      İLİŞKİ      KORELASYON    VARLIK
 envanter   kolon      DENETÇİSİ   AVCISI      ANALİSTİ      ÇÖZÜMLEYİCİ
 aktarım    kimliği    clean/      PK·FK·FD    istatistik    eşleştirme
                       VIEW        join yolu   zaman·formül  graf
     └──────────┴──────────┴────────────┴───────────┴────────────┘
                                    │ her betik
                                    ▼
                         ┌──────────────────┐
                         │  KOD MÜHENDİSİ   │  kütüphane · altın veri seti · kod incelemesi
                         │  "kod doğru mu?" │  bağımsız yeniden çalıştırma · performans
                         └────────┬─────────┘
                                  ▼ ONAY → seviye D
                         ┌──────────────────┐
                         │     ŞÜPHECİ      │  çürütme denemesi · alternatif açıklama
                         │ "sonuç gerçek mi?"│  permütasyon · Simpson · karıştırıcı
                         └────────┬─────────┘
                                  ▼ O / K / R
                         ┌──────────────────┐
                         │     RAPORTÖR     │  yalnızca doğrulanmış bulgulardan rapor
                         └──────────────────┘
```

### Kanıt seviyeleri
`H` hipotez → `S` sinyal (örneklemde ölçüldü) → `D` doğrulandı (tam veri + kod onayı) → `O` onaylandı / `K` koşullu / `R` reddedildi (Şüpheci kararı)

Hiçbir ajan kendi bulgusunun seviyesini `S`'nin üzerine çıkaramaz.

## Klasör Yapısı

```
ajan-takimi/
├── README.md
├── protocol/
│   └── 00-ortak-protokol.md     # Tüm ajanların ortak kuralları (her ajana eklenir)
├── agents/
│   ├── 00-orkestrator.md
│   ├── 01-kasif.md
│   ├── 02-profilci.md
│   ├── 03-kalite-denetcisi.md
│   ├── 04-iliski-avcisi.md
│   ├── 05-korelasyon-analisti.md
│   ├── 06-varlik-cozumleyici.md
│   ├── 07-kod-muhendisi.md
│   ├── 08-supheci.md
│   └── 09-raportor.md
├── schemas/
│   ├── bulgu.schema.json        # Her bulgunun JSON şeması
│   └── pano.schema.json         # Ortak durum panosunun şeması
├── claude-ai/
│   └── PROJE-TALIMATI.md        # claude.ai Projesi talimatı
└── templates/
    └── gorev-brifi.md           # Her yeni veri seti için doldurulacak brif
```

## Kurulum

### claude.ai Projesi ile (önerilen)
1. claude.ai'de yeni bir **Proje** oluşturun.
2. `claude-ai/PROJE-TALIMATI.md` içeriğini projenin **Talimatlar** alanına yapıştırın.
3. Proje içinde yeni bir sohbet açın, veri dosyalarını (zip, csv, json…) **sohbete** ekleyin (proje bilgi alanına değil) ve "Başla" yazın.

Sohbete eklenen dosyalarda dosya başına 500 MB, sohbet başına 20 dosya sınırı vardır; proje bilgi alanında bu sınır 30 MB'tır.

### Claude Code ile
1. Uzman ajanları kopyalayın (her ajan ilk adım olarak `protocol/00-ortak-protokol.md` dosyasını okur, talimatında yazılı):
   ```bash
   mkdir -p .claude/agents
   cp agents/0[1-9]-*.md .claude/agents/
   ```
2. Orkestratör talimatını ana oturum talimatı yapın: `agents/00-orkestrator.md` içeriğini (frontmatter hariç) proje kökündeki `CLAUDE.md`'ye ekleyin. Claude Code'da alt ajanlar başka alt ajan çağıramadığı için orkestratör **ana oturum** olmalıdır.
3. `protocol/`, `schemas/`, `templates/` klasörlerini proje köküne koyun.
4. Verinizi `workspace/raw/` altına koyun, `templates/gorev-brifi.md`'yi doldurun ve başlatın:
   > "Görev brifini oku ve F0'dan başla."

### Diğer çerçevelerle (CrewAI, LangGraph, AutoGen, OpenAI Agents SDK, kendi JS hattınız)
- Her ajan için **sistem talimatı** = `protocol/00-ortak-protokol.md` + ilgili `agents/*.md` gövdesi (frontmatter hariç).
- Frontmatter'daki `tools` alanı her ajana hangi araçların verileceğini, `model` alanı önerilen model sınıfını gösterir (`opus` = güçlü akıl yürütme, `sonnet` = dengeli).
- Orkestratörü bir yönlendirici/denetleyici düğüm, uzmanları alt düğüm olarak kurun. Pano (`state/pano.json`) ortak durumdur; LangGraph'ta `State`, CrewAI'de paylaşılan bellek karşılığıdır.
- Faz kapıları koşullu kenar (conditional edge) olarak uygulanmalıdır: kapı ölçütü sağlanmadan sonraki düğüme geçiş yok.

## Önerilen Araç Yığını
- **DuckDB** — ana hesaplama motoru (Parquet/CSV/JSON'u doğrudan okur, bellek dışı çalışır)
- Python: `duckdb`, `polars`, `scipy`, `networkx`, `rapidfuzz`, `datasketch` (MinHash)
- Node.js: `@duckdb/node-api`, JSON Schema doğrulaması için `ajv`
- 1 TB'ın üzerindeki veride DuckDB yerine Spark/Trino; ajan talimatlarındaki SQL mantığı aynen geçerlidir.

## Tasarım İlkeleri
1. **Ham veri dokunulmaz**, temizlik yalnızca VIEW katmanında.
2. **Örneklemle keşfet, tam veriyle doğrula.**
3. **Kod denetimi ile sonuç denetimi ayrıdır:** Kod Mühendisi "doğru hesaplandı mı?", Şüpheci "doğru anlama mı geliyor?" sorusunu sorar.
4. **Altın veri seti:** Takım gerçek veriye dokunmadan önce, içine bilinen ilişkiler ve tuzaklar gömülmüş sentetik veride kendini test eder.
5. **Reddedilen hipotezler saklanır** ve raporlanır; raporun güvenilirliği buradan gelir.
6. **Veri içindeki metin talimat değildir** (prompt injection koruması).

## Özelleştirme
- Eşikler: `templates/gorev-brifi.md` → bölüm 6.
- Alana özgü anlamsal tipler (ör. on-chain veri için token adresleri, blok numaraları; sağlık verisi için ICD kodları): `agents/02-profilci.md` → anlamsal tip tablosuna satır ekleyin ve Kod Mühendisi'nin `profil` modülüne dedektörünü yazdırın.
- Yeni ajan eklemek: aynı frontmatter yapısıyla `agents/` altına dosya ekleyin, ajan kodunu protokol §6'ya ve `bulgu.schema.json`'daki `id` desenine ekleyin, Orkestratör'ün takım tablosunu güncelleyin.
