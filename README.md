# ProffGymIA — Akıllı Spor Salonu Ekosistemi

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-3.38+-02569B?logo=flutter&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-masa%C3%BCst%C3%BC-41CD52?logo=qt&logoColor=white)
![Durum](https://img.shields.io/badge/durum-geli%C5%9Ftiriliyor-orange)

Salon sahibini, personal trainer'ı (PT) ve üyeyi tek sistemde buluşturan, yapay zekâ destekli spor salonu yönetim uygulaması.

Telefon, masaüstü panel, web paneli ve turnike aynı merkezi API'ye bağlanır ve aynı veriyi canlı paylaşır. PT'nin masaüstünde
yazdığı antrenman üyenin telefonuna, üyenin çektiği yemek fotoğrafı PT'nin ekranına anında düşer.

---

## İçindekiler

- [Öne çıkanlar](#öne-çıkanlar)
- [Özellikler](#özellikler)
- [Mimari](#mimari)
- [Klasör yapısı](#klasör-yapısı)
- [Hızlı başlangıç](#hızlı-başlangıç)
- [Ayarlar](#ayarlar-proffgymiabackendenv)
- [Örnek hesaplar](#örnek-hesaplar)
- [API özeti](#api-özeti)
- [Hesaplama yöntemi](#hesaplama-yöntemi)
- [Güvenlik ve gizlilik](#güvenlik-ve-gizlilik)
- [Testler](#testler)
- [Bilinen sınırlar](#bilinen-sınırlar)
- [Kullanılan teknolojiler](#kullanılan-teknolojiler)

---

## Öne çıkanlar

- **Tek API, dört istemci:** Flutter mobil uygulama, PyQt6 masaüstü panel, tarayıcıdan açılan web paneli ve turnike ekranı.
- **Üç farklı yapay zekâ kullanımı:** canlı form analizi (vücut noktaları), fotoğraftan kalori hesabı (Gemini / Claude) ve yüz tanımalı turnike.
- **Rol bazlı yetki:** yönetici, PT ve üye aynı uygulamada farklı ekranlar görür; kurallar sunucu tarafında uygulanır.
- **İnternetsiz de çalışır:** yapay zekâ anahtarı yoksa demo moduna geçer, yazılan öğünler yerel besin tablosuyla hesaplanır.

## Özellikler

### Üye (mobil uygulama ve web)

| Alan | Neler var |
|---|---|
| **Giriş ve üyelik** | Alt menünün ortasından tek dokunuşla tam ekran turnike QR'ı (60 sn'de yenilenir, ekran parlaklığı en üste çıkar). Kalan gün satırı: bitişe 7 gün kala sarı, 3 gün kala kırmızı. |
| **Salon doluluğu** | "Salon şu an" kartı: son bir saatteki girişler, saatlik yoğunluk ve günün en sakin saati. |
| **Beslenme** | **Tabağı çek** ile fotoğraftan kalori ve makro; sonradan Yarım / Az / Normal / Fazla / Bol ile porsiyon düzeltme. Yazılan öğünden internetsiz hesap ("2 yumurta, 1 dilim ekmek"). Son 7 günün kalori grafiği, geçmiş günlere öğün ekleme, Türk mutfağı besin listeli diyet defteri. |
| **Vücut takibi** | Kilo grafiği, su takibi, BMR / günlük harcama / makro ve su hedefi. **Gelişim fotoğrafları:** ilk ve son fotoğraf yan yana, aradaki gün ve kilo farkıyla. |
| **Antrenman** | PT'nin 14 günlük programı; her set tekrar ve kiloyla kaydedilir, son set geri alınır, set sonrası dinlenme sayacı (+15 sn / Geç). |
| **Canlı form analizi** | Squat, biceps curl ve omuz press: kamera vücudu takip eder, tekrar sayar, hatalı harekette Türkçe sesli uyarı verir. |
| **Dersler** | Grup derslerine ve PT'nin açtığı özel ders saatlerine yer ayırtma; ders başlayana kadar iptal. |
| **Paket satın alma** | Uygulamadan paket alma (deneme modu, yalnızca test kartları; ayrıntı aşağıda). |
| **PT ile mesajlaşma** | Okunmamış mesaj sayısıyla PT'ye yazma. |
| **Motivasyon** | Antrenman serisi ve rozetler: salona gelinen, antrenman veya form analizi yapılan günlerden hesaplanır. |
| **Takviyeler** | Hatırlatma saatleri, "Aldım" ile stoktan düşme. |
| **Bildirimler** | Takviye hatırlatmaları; üyelik bitişine 7, 3, 1 gün kala ve son gün sabah 10:00'da yerel bildirim. |
| **Görünüm** | Sistem / Açık / Koyu tema. |

### Personal trainer (masaüstü ve web)

- Danışan listesi ve **uyarı listesi** (ilgilenilmesi gereken danışanlar)
- Danışan detayı: kilo grafiği, metabolizma, günlük makrolar, öğün fotoğrafları, form geçmişi, set kayıtları, seri ve rozetler
- Antrenman programı tanımlama ve **kopyalama** (anında üyenin telefonuna düşer)
- Özel ders saatleri açma, danışanlarla mesajlaşma
- Tek tıkla aylık **PDF gelişim karnesi**

### Salon yöneticisi (masaüstü ve web)

- **Bugün** ekranı: aktif üye, bugünkü girişler (reddedilenler dahil), saatlik doluluk grafiği, haftalık giriş grafiği, aylık satış
- Üye kaydı, paket satışı, üyelik uzatma, PT atama, rol değiştirme (üye ↔ PT)
- Üyeliği 7 / 15 / 30 gün içinde bitecekleri filtreleme ve bitenlere hızlı iletişim
- Paket ve ders yönetimi
- Yüz tanımalı veya QR ile turnike, geçiş kayıtları

## Mimari

```
 Telefon (Flutter) ─┐                         ┌─ Gemini / Claude          (yemek fotoğrafı)
 Masaüstü (PyQt6) ──┼── HTTP/JSON ── Backend ─┤
 Web paneli ────────┤               (FastAPI) └─ OpenCV YuNet + SFace     (yüz tanıma)
 Turnike ekranı ────┘                   │
                                  SQLite / PostgreSQL
```

Yapay zekâ üç yerde, üç farklı yöntemle kullanılır:

| Görev | Yöntem | Nerede çalışır |
|---|---|---|
| Form analizi | 33 vücut noktası tespiti + eklem açısı hesabı + durum makinesi | Cihazda (telefonda ML Kit, masaüstünde MediaPipe) |
| Yemek analizi | Çok modlu dil modeli (Gemini / Claude) | Sunucu üzerinden |
| Turnike | Yüz tespiti (YuNet) + 128 boyutlu yüz vektörü (SFace), kosinüs benzerliği | Sunucuda |

Form analizinde görüntü cihazdan çıkmaz; sunucuya yalnızca "12 tekrar, 10 doğru" gibi sonuç gider.

## Klasör yapısı

```
.
├── ProffGymIA/
│   ├── backend/     FastAPI + SQLAlchemy merkezi API, web paneli, PDF karne, yüz tanıma
│   ├── desktop/     PyQt6 masaüstü panel (yönetici + PT), turnike ekranı, form analizi
│   └── mobile/      Flutter üye uygulaması (Android / iOS)
├── ortak/           ProffGymIA ve Kepçe'nin paylaştığı kod (beslenme analizi, giriş denemesi sınırı)
├── Kepce/           Diyet defterinin bağımsız sürümü (ayrı sunucu, port 8001)
└── JURI_NOTLARI.md  Sunum akışı ve olası sorular
```

> `ortak/` klasörü `ProffGymIA/` ile aynı üst klasörde durmalıdır; backend onu `requirements.txt` üzerinden paket olarak kurar.
> Bu yüzden depo bir bütün olarak klonlanmalıdır.

Her bileşenin ayrıntılı belgesi kendi klasöründe:
[backend](ProffGymIA/backend/README.md) · [mobil](ProffGymIA/mobile/README.md) · [ortak](ortak/README.md) · [Kepçe](Kepce/README.md)

## Hızlı başlangıç

**Gerekenler:** Python 3.11+ (kurarken "Add Python to PATH" işaretli), mobil için Flutter 3.38+, turnike ve form analizi için webcam.

```powershell
git clone <depo-adresi>
cd <depo-klasörü>
```

| Adım | Bileşen | Nasıl |
|---|---|---|
| 1 | Sunucu | `ProffGymIA/backend/baslat.bat` dosyasına çift tıkla (macOS / Linux: `./baslat.sh`). İlk açılışta paketleri kurar, gizli anahtarı üretir ve örnek veriyi yükler. Pencere açık kalmalı. |
| 2 | Masaüstü panel | `ProffGymIA/desktop/baslat_masaustu.bat` dosyasına çift tıkla. |
| 3 | Mobil uygulama | `ProffGymIA/mobile` klasöründe bir kez `python kurulum.py`, sonra `flutter run`. |

Sunucu açıldığında:

- Web paneli: <http://127.0.0.1:8000/>
- API dokümantasyonu (Swagger): <http://127.0.0.1:8000/docs>

### Elle kurulum (sunucu)

```bash
cd ProffGymIA/backend
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt     # ../../ortak klasöründeki ortak kodu da kurar
cp .env.example .env                # Windows: copy .env.example .env
python -m app.anahtar               # token imza anahtarını üretir (yoksa sunucu açılmaz)
python seed.py                      # örnek veri (isteğe bağlı)
uvicorn app.main:app --reload --host 0.0.0.0
```

### Telefonu bağlamak

Telefon ve bilgisayar aynı Wi-Fi ağında olmalı. `baslat.bat` penceresinde `http://192.168.x.x:8000` gibi bir adres yazar;
uygulamanın giriş ekranındaki **Sunucu adresi** alanına onu gir.

- Android emülatörü: `http://10.0.2.2:8000`
- Windows güvenlik duvarı izin sorarsa **Özel ağ** için izin ver.
- Form analizi için gerçek telefon önerilir (emülatör kamerası vücut algılamada zayıftır).

### Tarayıcıda hızlı deneme (telefon olmadan)

1. Klasör yolunda Türkçe karakter varsa (ör. `Tüm`) `ProffGymIA/mobile` klasörünü `C:\proffgymia_mobile` gibi bir yere kopyala.
2. `ProffGymIA/backend/.env` dosyasına `PROFFGYMIA_CORS_ORIGINS=http://localhost:5000` ekle ve sunucuyu başlat.
3. Kopyalanan klasörde:

   ```bash
   flutter create --platforms web --project-name proffgymia .
   flutter run -d chrome --web-port 5000
   ```

4. Sunucu adresini `http://localhost:8000` yap ve **Örnek hesapla dene**'ye bas.

Kamera, bildirim ve titreşim tarayıcıda çalışmaz.

## Ayarlar (`ProffGymIA/backend/.env`)

İlk açılışta `.env.example` dosyasından otomatik oluşturulur.

| Ayar | Açıklama |
|---|---|
| `GEMINI_API_KEY` | Yemek fotoğrafı analizi (ücretsiz anahtar: <https://aistudio.google.com/apikey>) |
| `ANTHROPIC_API_KEY` | Gemini yerine Claude kullanmak için |
| `PROFFGYMIA_AI_PROVIDER` | `gemini`, `claude` veya `demo`. Boşsa anahtarı olan ilk sağlayıcı, hiçbiri yoksa `demo`. |
| `PROFFGYMIA_SECRET_KEY` | Token imza anahtarı. Boş bırak; `baslat.bat` kendisi üretir. Eksik veya zayıfsa sunucu açılmaz. |
| `PROFFGYMIA_CORS_ORIGINS` | Ayrı bir adresten sunulan ön yüz varsa izin verilen siteler (virgülle). Normal kullanımda boş kalır. |
| `PROFFGYMIA_DATABASE_URL` | PostgreSQL için, ör. `postgresql+psycopg://kullanici:sifre@localhost:5432/proffgymia` (`pip install "psycopg[binary]"`) |
| `PROFFGYMIA_FACE_THRESHOLD` | Yüz eşleşme eşiği (varsayılan `0.40`, önerilen aralık 0.36–0.50) |

Yüz tanıma modelleri (~37 MB) ilk yüz kaydında `backend/models/` klasörüne otomatik iner.
Sunucu her açılışta eksik tabloları ve sütunları kendisi ekler; eski veritabanı silinmeden çalışır.

## Örnek hesaplar

`seed.py` aşağıdaki deneme hesaplarını oluşturur:

| Rol | E-posta | Şifre | Not |
|---|---|---|---|
| Yönetici | `admin@proffgymia.com` | `admin123` | Masaüstü + web |
| PT | `pt@proffgymia.com` | `pt1234` | Ayşe ve Can'ın eğitmeni |
| Üye | `ayse@proffgymia.com` | `uye1234` | Aktif üyelik, kilo veriyor |
| Üye | `can@proffgymia.com` | `uye1234` | Aktif üyelik, kilo alıyor |
| Üye (süresi bitmiş) | `eski@proffgymia.com` | `uye1234` | Turnike reddini göstermek için |

- Giriş ekranındaki **Kayıt ol** her zaman üye hesabı açar. Bir üyeyi PT yapma yetkisi yalnızca yöneticidedir.
- Veritabanında hiç yönetici yoksa ilk açılan hesap yönetici olur (*İlk kurulum*).

### Paket satın alma (deneme modu)

Karttan para çekilmez ve kart numarası sunucuya gönderilmez (yalnızca son 4 hane). Yalnızca test kartları kabul edilir:

| Kart | Sonuç |
|---|---|
| `4242 4242 4242 4242` | Onaylanır |
| `4000 0000 0000 0002` | Reddedilir |

Gerçek ödeme için bir ödeme sağlayıcısı (iyzico, Stripe vb.) bağlanmalıdır.

## API özeti

Tüm uçlar ve şemalar için sunucu açıkken <http://127.0.0.1:8000/docs> adresine bak (sağ üstteki **Authorize** ile giriş yapılır).

| Grup | Yol | Başlıca işlemler |
|---|---|---|
| Giriş / kayıt | `/auth` | Kayıt, giriş (JWT), ilk yönetici kurulumu |
| Kullanıcılar | `/users` | Profil, metabolizma, profil fotoğrafı, üye listesi, PT atama, rol ve aktiflik, yüz kaydı |
| Paketler / üyelik | `/packages`, `/memberships` | Paket listesi, üyelik durumu, paket satışı, uygulamadan satın alma |
| Takip | `/weights`, `/water`, `/meals` | Kilo, su, öğün (fotoğraf, porsiyon düzeltme, günlük özet, 7 günlük grafik) |
| Yapay zekâ | `/ai` | Fotoğraftan ve yazılan öğünden besin analizi, sağlayıcı durumu |
| Antrenman | `/workouts` | Program tanımlama, set kaydı, tamamlama, kopyalama |
| Form analizi | `/form-sessions` | Set sonuçları (tekrar, doğru tekrar, uyarılar) |
| Dersler | `/classes` | Ders açma, rezervasyon, iptal |
| Mesajlar | `/messages` | Üye ↔ PT yazışması, okunmamış sayısı |
| Gelişim | `/progress`, `/progress-photos` | Seri, rozetler, gelişim fotoğrafları |
| Takviyeler | `/supplements` | Takviye, hatırlatma saati, stok, "Aldım" |
| Turnike | `/checkin` | QR token, QR / yüz doğrulama, doluluk, geçiş kayıtları |
| Panel özetleri | `/overview` | Günlük istatistikler, üye özetleri, PT uyarıları |
| Raporlar | `/reports/monthly` | Aylık PDF gelişim karnesi |

**Yetki kuralları:** üye yalnızca kendi verisini görür; PT yalnızca kendisine atanmış danışanları görür (`?user_id=`);
yönetici herkesi görür ve yönetir.

## Hesaplama yöntemi

- **BMR (Mifflin-St Jeor):** Erkek `10·kg + 6.25·cm − 5·yaş + 5`, kadın `… − 161`
- **TDEE** = BMR × aktivite çarpanı (1.2 / 1.375 / 1.55 / 1.725 / 1.9)
- **Hedef kalori:** kilo ver −500, koru 0, kilo al +300 (alt sınır: kadın 1200, erkek 1500)
- **Protein:** kilo ver 2.0, koru 1.6, kilo al 1.8 g/kg · **Yağ:** kalorinin %25'i · **Karbonhidrat:** kalan
- **Su:** 35 ml/kg
- **Tutarlılık kontrolü:** yapay zekânın verdiği kalori, makrolardan hesaplananla (P×4 + K×4 + Y×9) karşılaştırılır.

## Güvenlik ve gizlilik

- Şifreler bcrypt ile saklanır; oturumlar JWT ile yönetilir.
- Aynı hesaba 15 dakikada 5 hatalı girişte hesap 5 dakika kilitlenir.
- Turnike QR kodu imzalıdır ve 60 saniyede geçersiz olur; ekran görüntüsüyle paylaşılamaz.
- Yüz fotoğrafı saklanmaz, yalnızca 128 sayılık yüz vektörü saklanır.
- Yüklenen fotoğraflar yalnızca imzalı ve süreli bağlantıyla açılır.
- PT yalnızca kendisine atanmış danışanların verisini görebilir (sunucu tarafında kontrol edilir).
- Ödeme deneme modundadır; kart numarasının tamamı hiçbir zaman sunucuya gönderilmez.
- `.env`, veritabanı, yüklenen dosyalar ve indirilen modeller `.gitignore` ile depo dışında tutulur.

## Testler

```powershell
cd ProffGymIA/backend
.venv\Scripts\python -m pytest
```

```powershell
cd ProffGymIA/desktop
.venv\Scripts\python tests\test_form_logic.py
```

- Backend testleri geçici bir veritabanı kullanır, gerçek veriye dokunmaz. Kayıt, yetki, üyelik, QR, dersler, ödeme,
  mesajlaşma, set kayıtları, beslenme, metabolizma ve güvenlik kurallarını kapsar.
- Form kuralları kamera gerektirmeden sentetik iskeletlerle test edilir.

## Bilinen sınırlar

- Yüz tanımada canlılık (liveness) testi yok; fotoğrafla kandırılabilir. Bu yüzden QR ile giriş de var.
- Fotoğraftan kalori tahmini porsiyon algısına bağlıdır, yaklaşık bir değerdir; kullanıcı değerleri düzeltebilir.
- Form analizi tek kamerayla 2B çalışır; bazı hatalar önden, bazıları yandan daha iyi görülür.
- Ödeme yalnızca deneme modundadır; gerçek ödeme sağlayıcısı bağlı değildir.
- Bildirimler telefonda planlanır; uygulama hiç açılmadan eklenen takviye için hatırlatma kurulmaz.
- Varsayılan veritabanı SQLite'tır; çok kullanıcılı gerçek kurulum için PostgreSQL önerilir.

## Kullanılan teknolojiler

| Katman | Teknolojiler |
|---|---|
| **Backend** | Python, FastAPI, SQLAlchemy, SQLite / PostgreSQL, PyJWT, bcrypt, OpenCV, ReportLab, Pillow, httpx |
| **Masaüstü** | PyQt6, pyqtgraph, MediaPipe, OpenCV, pyttsx3 |
| **Mobil** | Flutter (Dart), Google ML Kit Pose Detection, camera, fl_chart, qr_flutter, flutter_tts, flutter_local_notifications |
| **Yapay zekâ** | Google Gemini, Anthropic Claude, OpenCV YuNet + SFace, MediaPipe Pose / ML Kit Pose |

---

> Proje geliştirilmeye devam ediyor. Öneri ve hata bildirimleri için GitHub üzerinden *issue* açabilirsiniz.
