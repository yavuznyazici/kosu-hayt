# Spor Hayat

Koşuya başlamak, koşu-yürüyüş antrenmanlarını düzenli yapmak ve gelişimi takip etmek için **Türkçe, çevrimdışı çalışan, yeşil temalı** Flutter/Android uygulaması.

## Özellikler (kısa)
- Profil (yaş, boy, kilo, günlük adım, deneyim, hedefler, haftalık antrenman günleri), BMI, tarih bazlı kilo geçmişi ve grafiği
- 13 haftalık (39 antrenman ≈ 90 gün) **adaptif** koşu-yürüyüş programı; 90 günden sonra sürekli yeni "Gelişim" antrenmanları
- Antrenman öncesi hazırlık değerlendirmesi (his, enerji, ağrı, hazır mısın) ve sonrası geri bildirim (kolay/normal/zor, ağrı, enerji, not)
- Interval zamanlayıcı: **Normal mod** ve **Alarmlı mod** (onay gelene kadar bekler, bekleme süresi sonraki bölümden düşülmez)
- Aylık takvim (tamamlanan / yarım / kaçırılan / dinlenme / yüzme / planlı), gün detayı
- İstatistikler ve grafikler, rozetler, antrenman serisi
- Günlük hatırlatma (varsayılan 19:00, ayarlanabilir), haftalık özet bildirimi
- JSON yedekleme / geri yükleme (geri yüklemede mevcut verinin üzerine yazılacağı uyarılır)
- Açık/koyu tema, yerel SQLite veri tabanı (internet gerekmez)

## Adaptif plan nasıl çalışır?
İlerleme takvime değil **performansa** bağlıdır. Plan bir "ilerleme noktası" tutar:

| Durum | Sonraki antrenman |
|---|---|
| Normal tamamlandı | 1 adım ilerler |
| Kolay tamamlandı | 1 adım ilerler; üst üste kolay gelirse 2 adım |
| Zor tamamlandı | 1 adım **geri** (hafifletilir) |
| Ağrı bildirildi | İlerleme olmaz (zor + ağrı ise geri) |
| Düşük enerji (sonrası) | İlerleme olmaz |
| Yarım kaldı / geri bildirim yok | Aynı antrenman tekrarlanır |
| Kaçırılan gün | Program otomatik atlamaz; aynı antrenman sürer |
| Ara verme (son koşudan) | 4-7 gün: 1 adım, 8-14: 2, 15-30: 3, 30+: 4 adım geri + o gün yoğunluk düşük |
| Haftada 3'ten fazla koşu | Fazladan antrenmanlar ilerleme sağlamaz (aşırı yüklenmeyi önler) |

Antrenman günü hazırlık: ağrı/hazır değil → koşu önerilmez (20 dk hafif yürüyüş veya dinlenme seçeneği); düşük enerji → koşu bölümleri ~%30, orta-düşük → ~%10 kısalır.
Başlangıç noktası deneyime göre seçilir (yeni: hafta 1, daha önce koştu: hafta 2, düzenli sporcu: hafta 3).
Yüzme isteğe bağlıdır (varsayılan öneri günü Cumartesi); "koşu yerine" veya ek aktivite olarak kaydedilir ve plan ilerlemesini değiştirmez.

## Gerekli sürümler
- Flutter **3.24.5** (stable), Dart 3.5.x
- Java **17**
- Android SDK platform 35 (+34), minSdk 21

## Bilgisayarda çalıştırma
```bash
flutter create --platforms=android --org com.sporhayat --project-name spor_hayat .   # eksik Android dosyalarını tamamlar, mevcutları ezmez
flutter pub get
flutter analyze
flutter test
flutter run            # bağlı telefonda
flutter build apk --release
```
APK: `build/app/outputs/flutter-apk/app-release.apk`

## GitHub'a yükleme ve APK oluşturma
1. GitHub'da boş bir depo oluştur (ör. `spor-hayat`).
2. ZIP'i aç; klasörün **içindekileri** (üst klasörü değil) depoya yükle. Komut satırıyla:
   ```bash
   git init && git add . && git commit -m "Spor Hayat"
   git branch -M main
   git remote add origin https://github.com/KULLANICI/spor-hayat.git
   git push -u origin main
   ```
   (Web arayüzünden sürükle-bırak da olur; `.github` gizli klasörünün yüklendiğinden emin ol.)
3. `main`'e push edince **Actions → "Spor Hayat APK"** otomatik çalışır. Elle başlatmak için: Actions → Spor Hayat APK → **Run workflow**.
4. Bitince çalıştırmanın sayfasında en altta **Artifacts → `spor-hayat-apk`** indirilir (ZIP içinde `app-release.apk`).
5. APK'yı telefona aktar, "bilinmeyen kaynaklardan yükleme" iznini ver ve yükle.

Workflow adımları: Java 17 → Flutter 3.24.5 → Android SDK → `flutter create` (eksikleri tamamla) → Android yapılandırma doğrulaması (desugaring bağımlılığı, ikon, wrapper) → `pub get` → `analyze` → `test` → `build apk --release` → artifact.
`analyze` komutunda `--no-fatal-infos --no-fatal-warnings` kullanılır: **hatalar** yine derlemeyi durdurur; sadece bilgi/uyarı seviyesi bulgular durdurmaz.

### İmza ve güncelleme (önemli)
Güncellemelerde verilerin kaybolmaması için APK her derlemede **aynı anahtarla** imzalanmalıdır. Projede `android/app/sporhayat-release.jks` (şifre: `sporhayat123`) bulunur ve her derleme bununla imzalanır. Bu anahtar depoda olduğu için **depoyu özel (private) tut**. Kendi anahtarını kullanmak istersen GitHub → Settings → Secrets bölümüne `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` ekle; workflow otomatik kullanır. Anahtar değişirse telefondaki eski sürümün üzerine yüklenemez (önce **JSON yedeği** al).

## Uygulama izinleri
| İzin | Neden |
|---|---|
| Bildirimler (POST_NOTIFICATIONS) | Günlük hatırlatma, haftalık özet, zamanlayıcı uyarıları |
| Tam zamanlı alarm (SCHEDULE_EXACT_ALARM) | Interval geçişlerinin saniyesinde bildirilmesi (verilmezse yaklaşık zamanlı çalışır) |
| Titreşim, WAKE_LOCK | Uyarı titreşimi, antrenman sırasında ekranı açık tutma |
| RECEIVE_BOOT_COMPLETED | Telefon yeniden başlayınca günlük hatırlatmanın yeniden kurulması |

İnternet izni **yoktur**; konum/GPS kullanılmaz.

## Zamanlayıcı ve ekran kilidi — gerçek davranış ve sınırlar
- Zamanlayıcı **zaman damgalarına** dayanır; uygulama arka plana alınsa ya da süreç kapansa kalan süre doğru hesaplanır, durum veri tabanına yazılır.
- Ekran kilitliyken ses/titreşim, geçişler için **önceden planlanan Android alarm bildirimleriyle** verilir (normal modda tüm geçişler, alarmlı modda mevcut bölümün sonu + 20/40/60 sn sonra hatırlatma).
- **Foreground service kullanılmaz.** Bu yüzden: (a) üretici pil kısıtlamaları bildirimleri geciktirebilir (gerekirse Spor Hayat için pil kısıtlamasını kapat), (b) alarmlı modda DEVAM ET onayı için uygulamanın açılması gerekir (bildirimden onay verilemez), (c) ekran kilitliyken geri sayım ekranı canlı güncellenmez; uyarılar bildirimle gelir.
- Bildirim izni verilmezse uygulama açıkken sistem sesi + titreşim yedeği kullanılır; kilitli ekranda uyarı **çalışmaz**.
- Antrenman tamamlanmadan uygulamadan çıkılırsa: 3 saat içinde dönersen kaldığın yerden devam edersin; daha uzun sürerse "yarım kaldı" olarak otomatik kaydedilir.
- Mesafe ve kalori **ölçülmez** (GPS yok) ve uydurulmaz; istatistiklerde "Ölçülmüyor" yazar.
- Bildirim saatleri cihazın saat dilimine göre planlanır. Haftalık özet metni, uygulama en son açıldığındaki verilere göre hazırlanır.

## Veri yedekleme ve geri yükleme
- **Ayarlar → Yedek oluştur**: tüm veri (profil, kilo geçmişi, antrenmanlar, ilerleme, ayarlar) `spor_hayat_yedek_YYYY-AA-GG.json` olarak paylaşım menüsüne gelir (Drive, e-posta, Dosyalar...).
- **Ayarlar → Yedekten geri yükle**: `.json` dosyasını seç; dosya doğrulanır, mevcut verilerin **üzerine yazılacağı** onay penceresinde belirtilir.
- Veriler yalnızca cihazdadır; uygulama güncellenince (aynı imza) silinmez. Uygulamayı kaldırırsan veriler de silinir — önce yedek al.

## Mimari
```
lib/
  main.dart
  app/        MaterialApp, açılış kapısı, alt navigasyon
  models/     profil, kilo, antrenman planı/kaydı, ayarlar
  database/   sqflite (kv, weight_entries, workout_logs; onUpgrade hazır)
  services/   plan_engine, timer_engine (saf mantık), notification, backup, stats
  providers/  AppState, TimerController (provider)
  screens/    ana sayfa, takvim, istatistik, profil, ayarlar, antrenman akışı
  widgets/    kartlar, grafikler (paketsiz CustomPainter), diyaloglar
  theme/ utils/
test/         plan, zamanlayıcı, yedek/istatistik, widget testleri
```
