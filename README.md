# Çekirdek

Bilim tabanlı alışkanlık takibi + Kalibrasyon (aylık hedef ve aksiyon değerlendirme). Tek HTML dosyası — build yok, npm yok.

## Sekmeler

- **Bugün** — günlük alışkanlıkları işaretle, momentum gör
- **Çekirdek** — tüm alışkanlıkların listesi
- **Kalibrasyon** — Rüstem Temriyev'in Aylık Hedef ve Aksiyon Değerlendirme Sistemi
- **İstatistik** — bileşik etki, seriler, haftalık örüntü

## Kalibrasyon nedir

Çekirdek günlük katmanı tutar; Kalibrasyon onun üstüne aylık stratejik katmanı koyar. Rüstem'in framework'ünü birebir izler:

- **META hedef** (Yalom — mezar taşına yazılacak unvan)
- **10 aylık yıl** çerçevesi (Ocak-Mayıs, Haziran-Ekim üretim; Kasım-Aralık yedek alan)
- **Aylık plan**: Mindset (Dweck growth mindset), Protokoller (Gollwitzer implementation intentions), Action Set (Sabit Geometrik / Değişken Geometrik / Lineer), Yenilenme (Walker uyku, Kaplan ART doğa teması)
- **Haftalık mini-ritüel** (Pazar düşüncesi — PDCA / kaizen)
- **Ay sonu ritüeli**: Mekan seç → 5 soruyla yazarak düşün (Pennebaker expressive writing) → düşüş haritası → AI Coach analizi → yeni protokoller → yeni ay action set'i
- **Grafiksel analiz**: Lineer/Geometrik dengesi, düşüş etiketleri frekansı, aylık tamamlama trendi

## GitHub Pages'e Yükleme (5 dakika)

### 1. Yeni repo oluştur

[github.com/new](https://github.com/new) → ad: `cekirdek` → **Public** seç → **Create repository**

### 2. Dosyaları yükle

Repo sayfasında **"uploading an existing file"** linkine tıkla. Şu 4 dosyayı sürükle bırak:

- `index.html`
- `manifest.json`
- `sw.js`
- `icon.svg`

**Commit changes** bas.

### 3. Pages'i aç

**Settings** sekmesi → sol menüden **Pages** → **Source** altında **Deploy from a branch** seç → **Branch**: `main`, klasör: `/ (root)` → **Save**

1-2 dakika bekle. URL şu olacak:

```
https://KULLANICI_ADIN.github.io/cekirdek/
```

### 4. Telefonda kur

Telefonda **Chrome** ile o URL'i aç → sağ üst (⋮) → **"Ana ekrana ekle"** veya **"Uygulamayı yükle"**.

iPhone'da Safari'de paylaş ikonu → **"Ana Ekrana Ekle"**.

## Güncelleme

`index.html` dosyasını GitHub'da düzenle → commit. 1-2 dakikada canlıya geçer. Telefondaki uygulama bir sonraki açılışta yeni sürümü çeker.

Önemli: `sw.js` içindeki `CACHE` versiyonunu da bump et (`cekirdek-v2` → `v3` gibi) ki tarayıcı eski önbelleği atsın.

## Veri taşıma

Veri her cihazda ayrı saklanır (tarayıcı localStorage). Cihazlar arası geçiş için:

- Ayarlar → **JSON olarak dışa aktar**
- Diğer cihazda → Ayarlar → **JSON'dan içe aktar**

Kalibrasyon verileri (META, protokoller, aylık planlar, ritüel cevapları) aynı JSON içinde `calibration` alanında saklanır.

## AI Koç

Ayarlar → **AI Koç** bölümüne [console.anthropic.com](https://console.anthropic.com/settings/keys)'tan aldığın API anahtarını yapıştır → Kaydet.

İki yerden çalışır:
- Sağ üstteki ✨ butonu — alışkanlıklar üzerinde haftalık/pattern/stuck/encourage/identity koçluğu
- Kalibrasyon → Ay Sonu Ritüeli → Adım 4 — aylık değerlendirmen üzerinden protokol önerileri

API anahtarı sadece senin tarayıcında saklanır.

## Bilimsel altyapı

Çekirdek katmanı: Atomic Habits (Clear), Tiny Habits (BJ Fogg), How to Change (Milkman), Self-Compassion (Neff), Fresh Start Effect (Dai & Milkman 2014).

Kalibrasyon katmanı: Implementation intentions (Gollwitzer 1999, d=0.65), Growth mindset (Dweck), Expressive writing (Pennebaker), Attention restoration theory (Kaplan), Antifragility (Taleb), Reflective practice (Schön), Ritual psychology (Norton & Gino 2014), Why We Sleep (Walker).
