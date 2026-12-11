# 🛰️ Afet Rota Sistemi

> 🏆 **TUA (Türkiye Uzay Ajansı) Hackathonu 2025-2026 — İl İkinciliği**

Deprem sonrası **uydu ve drone görüntülerinden yapay zeka ile yıkılan binaların enkazlarını tespit eden**, bu enkazların kapattığı veya tehlikeli hale getirdiği yolları belirleyen ve **ambulans, itfaiye, AFAD ekipleri gibi acil yardım araçlarının** hedeflerine **en kısa ve en güvenli** yoldan ulaşmasını sağlayan web tabanlı komuta merkezi.

## 🎯 Problem ve Çözüm

**Problem:** Büyük depremlerden sonra (ör. 6 Şubat 2023 Kahramanmaraş merkezli depremler) yıkılan binaların enkazları sokakları kapatır, yollar hasar görür. Acil yardım ekipleri hangi yolun açık olduğunu bilmeden yola çıkar; kapalı bir sokağa girip geri dönmek, hayat kurtarmak için kritik olan ilk saatlerde ciddi zaman kaybettirir.

**Çözüm:** Afet Rota Sistemi;

1. Afet bölgesinin **uydu (veya drone/helikopter) görüntüsünü** alır,
2. Yapay zeka ile görüntüdeki **yıkılmış / hasarlı binaları ve enkaz alanlarını** tespit eder,
3. Her enkaz için büyüklüğüne göre bir **tehlike yarıçapı** hesaplar ve bu yarıçaptaki yolları **kapalı / riskli** olarak işaretler,
4. Sahadan gelen **vatandaş / ekip enkaz ihbarlarını** da hesaba katar,
5. Gerçek sokak ağı (OpenStreetMap) üzerinde, enkazlı yollardan kaçınan **en kestirme ve en güvenilir rotayı** ve bir **alternatif rotayı** acil yardım aracına sunar.

## 🚀 Özellikler

### Enkaz / Yol Hasarı Tespiti
- **AI Enkaz Tespiti**: Roboflow üzerinde eğitilmiş deprem hasar modeli (`earthquake-damage-detection`) ile yıkılmış (`collapsed`) ve hasarlı (`damaged`) yapıların otomatik algılanması
- **SAHI (Slicing Aided Hyper Inference)**: Büyük uydu görüntüsü %20 örtüşmeli 640×640 parçalara bölünerek taranır; küçük enkazlar da yakalanır, çift tespitler **NMS** ile birleştirilir
- **Görüntü Ön-İşleme**: CLAHE kontrast iyileştirme ve keskinleştirme
- **Piksel → GPS Dönüşümü**: Tespit edilen her enkaz gerçek koordinata çevrilip haritaya işlenir

### Güvenli Rota Hesaplama
- **Tehlike Bölgesi Analizi**: Enkaz alanına göre dinamik tehlike yarıçapı (en az 50 m, en fazla 200 m) ve sınıfa göre risk puanı
- **Ağırlıklı En Kısa Yol**: Tehlike bölgesinden geçen yol parçalarının maliyeti artırılır / yol kapatılır; rota bu yollardan kaçınır
- **Alternatif Rota**: Ana rotaya ek olarak karşılaştırma için ikinci bir güvenli rota
- **Çevrimdışı Yol Ağı**: Antakya yol ağı (`antakya_graph.graphml`) projeyle birlikte gelir

### Saha ve Komuta Özellikleri
- **Drone / Helikopter Modu**: Drone veya helikopterden çekilen bir görüntü yüklenerek aynı enkaz tespiti ve rota hesaplaması yapılır, rota görüntünün üzerine çizilir
- **Enkaz Bildir / Ekle**: Haritadan, otomatik konumdan veya GPS ile enkaz ihbarı (göçük oranı, kişi sayısı, sağlık durumu, iletişim bilgisi). İhbarlar rota hesabına **manuel enkaz** olarak dahil edilir
- **Bulut + Çevrimdışı Kayıt**: İhbarlar Firebase Firestore'a kaydedilir; internet yoksa cihazda saklanır ve **bağlantı gelince otomatik olarak buluta senkronize edilir**
- **Anlık Depremler**: Kandilli Rasathanesi verisiyle Türkiye geneli canlı deprem listesi
- **Hava Durumu**: Afet bölgesi için anlık hava durumu (Open-Meteo)
- **Acil Durum Numaraları**: Önemli kurumların telefonları
- **Uydu Haritası**: Leaflet.js + Esri World Imagery, açık/koyu tema

## 📋 Kurulum ve Çalıştırma

### Hızlı Başlangıç (önerilen)

```bash
# Linux / macOS
./start.sh
```

Windows için `start.bat` dosyasını çalıştırın. Betik sanal ortamı (venv) oluşturur, bağımlılıkları kurar, `.env.example` dosyasından `.env` oluşturur ve sunucuyu başlatır.

### Elle Kurulum

```bash
# 1. Bağımlılıkları yükle (sadece ilk seferde)
pip install -r requirements.txt

# 2. Ortam değişkenlerini hazırla ve ROBOFLOW_API_KEY değerini gir
cp .env.example .env

# 3. Sunucuyu başlat (harita tarayıcıda otomatik açılır)
python -m backend.app
```

Uygulama `http://<HOST>:<PORT>/static/index.html` adresinde açılır. `.env` yoksa varsayılan adres `http://127.0.0.1:8000/static/index.html`'dir; `.env.example` kullanıldıysa port `10000`'dir.

*(Not: Yol ağı dosyası (~14 MB) RAM'e yüklenirken açılış 3-5 saniye sürebilir.)*

### Firebase (isteğe bağlı)

Enkaz ihbarlarının bulutta tutulması için `frontend/firebase-config.js` içindeki adımları izleyerek kendi Firebase projenizin bilgilerini girin. Firebase ayarlanmazsa ihbarlar tarayıcıda yerel olarak saklanır.

## 🗺️ Harita ve Rota Motoru

Proje, Antakya bölgesi için önceden indirilmiş bir araç yol ağı (`antakya_graph.graphml`) ile birlikte gelir. Böylece ilk açılışta internetten harita indirme beklemesi yaşanmaz ve "nokta bulunamadı" hataları önlenir. Başka bir şehir için yol ağını `download_graph.py` ile indirip `.env` içindeki `DEFAULT_CITY` değerini değiştirebilirsiniz.

## 🔧 Nasıl Çalışır?

1. Haritada **A** (acil yardım aracının çıkış noktası, ör. hastane / itfaiye) ve **B** (hedef, ör. enkaz altındaki kişi) noktalarını seçin
2. Bölgeye yakınlaşın
3. **"Analiz Başlat"** butonuna tıklayın
4. Sistem:
   - Görünen bölgenin uydu görüntüsünü yakalar
   - Görüntüyü AI modeline gönderip enkazları tespit eder
   - Enkaz bölgelerini ve sahadan gelen ihbarları haritada işaretler
   - Tehlike yarıçaplarını hesaplayıp etkilenen yolları belirler
   - Enkazlı yollardan kaçınan güvenli ana rotayı ve alternatif rotayı çizer

## 🔌 API

| Uç Nokta | Açıklama |
|----------|----------|
| `POST /api/otonom-analiz` | Uydu ekran görüntüsü + A/B noktaları → enkaz tespiti ve güvenli rota |
| `POST /api/goruntu-analiz` | Yalnızca görüntüden enkaz tespiti |
| `POST /api/drone-analiz` | Drone/helikopter görüntüsü → enkaz tespiti ve görüntü üzerinde rota |
| `GET /api/health` | Sunucu ve yol ağı durumu |

FastAPI'nin otomatik dokümantasyonu `/docs` adresindedir.

## 🗂️ Proje Yapısı

```
afet-rota-sistemi/
├── backend/
│   ├── app.py               # FastAPI sunucu ve API uç noktaları
│   ├── ai_engine.py         # AI enkaz tespit motoru (SAHI + NMS)
│   ├── drone_engine.py      # Drone/helikopter görüntü analizi
│   ├── routing_engine.py    # Güvenli rota hesaplama motoru
│   └── config.py            # Merkezi konfigürasyon (.env)
├── frontend/
│   ├── index.html           # Komuta merkezi arayüzü
│   ├── style2.css           # Açık / koyu tema
│   ├── application.js       # Frontend kontrolcüsü
│   └── firebase-config.js   # Firebase ayarları
├── antakya_graph.graphml    # Antakya yol ağı (OpenStreetMap)
├── download_graph.py        # Yol ağı indirme betiği
├── test_ui.py               # Playwright arayüz testi
├── start.sh / start.bat     # Tek komutla kurulum ve başlatma
├── .env.example             # Örnek ortam değişkenleri
├── requirements.txt         # Python bağımlılıkları
└── README.md
```

## ⚙️ Teknoloji Yığını

| Katman | Teknoloji |
|--------|-----------|
| Backend | Python, FastAPI, Uvicorn |
| AI Modeli | Roboflow (Earthquake Damage Detection), SAHI, NMS |
| Görüntü İşleme | OpenCV, CLAHE |
| Harita / Rota | OSMnx, NetworkX, OpenStreetMap |
| Frontend | Leaflet.js, Esri World Imagery, html2canvas, SweetAlert2 |
| Veri | Firebase Firestore, localStorage (çevrimdışı) |
| Dış Veriler | Kandilli Rasathanesi (depremler), Open-Meteo (hava durumu) |

## 🔭 Geliştirme Planı

- Yol yüzeyindeki çatlak / çökme gibi **doğrudan yol hasarlarının** ayrı bir modelle tespiti
- Deprem öncesi / sonrası uydu görüntülerinin karşılaştırılmasıyla değişim analizi
- Göktürk, İMECE gibi yerli uydu görüntüleriyle entegrasyon
- Araçların canlı konum takibi ve rotanın anlık güncellenmesi
