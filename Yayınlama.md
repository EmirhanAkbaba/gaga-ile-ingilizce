# Gaga ile İngilizce · App Store ve Google Play yayınlama rehberi

Bu klasör, uygulamanın hazır **Capacitor 9** projesi. İçinde iOS (Xcode) ve Android (Android Studio) projeleri, simgeler, açılış ekranları ve bütün resim ve ses dosyaları var. Sadece aşağıdaki adımları izlemen yeterli.

- Uygulama kimliği (Bundle ID / Application ID): `com.emirhanakbaba.gagaileingilizce`
- Sürüm: 1.0 (yapı numarası 1)

> Bundle ID'yi değiştirmek istersen **ilk yüklemeden önce** değiştir. Sonradan değiştirilemez. Değiştirmen gereken yerler: `capacitor.config.json` (`appId`), Xcode'da Signing ekranı, `android/app/build.gradle` (`applicationId` ve `namespace`) ve `android/app/src/main/res/values/strings.xml`.

---

## 0. Gerekenler

| Araç | Not |
|---|---|
| Mac | iOS derlemesi için şart |
| Xcode 16 veya üstü | App Store'dan, en güncel sürüm önerilir |
| Node.js 24 veya üstü | nodejs.org. Capacitor 9 komut satırı Node 24 istiyor |
| Android Studio | En güncel sürüm. İçindeki Java 21 yeterli |
| Apple Developer hesabı | Var |
| Google Play Console hesabı | Tek seferlik 25 dolar |

## 1. Projeyi hazırla (bir kere)

Terminalde bu klasöre gir:

```bash
npm install
npx cap sync
```

`npx cap sync`, `www/` klasöründeki uygulamayı iOS ve Android projelerine kopyalar ve eklentileri bağlar.

---

## 2. iOS → App Store

### 2.1 Xcode'da aç ve imzala
```bash
npx cap open ios
```
1. Sol tarafta **App** projesini, ardından **App** hedefini seç → **Signing & Capabilities**.
2. **Automatically manage signing** açık olsun. **Team** olarak geliştirici hesabını seç.
3. Bundle Identifier `com.emirhanakbaba.gagaileingilizce` görünmeli.

### 2.2 Gerçek telefonda dene (önemli)
iPhone'u kabloyla bağla, üstten cihazı seç ve ▶ ile çalıştır. Kontrol listesi:
- [ ] Telefon **sessiz moddayken** de ses geliyor (bunun için ses ayarı eklendi)
- [ ] Üstteki saat ve çentik alanı içeriğin üstüne binmiyor
- [ ] Uçak modunda her şey çalışıyor
- [ ] Uygulamayı kapatıp açınca oyuncular ve yıldızlar duruyor
- [ ] Karanlık modda okunuyor

### 2.3 App Store Connect'te uygulamayı oluştur
appstoreconnect.apple.com → **Apps → + → New App**
- Platform: iOS · Ad: **Gaga ile İngilizce** · Ana dil: **Türkçe** (başka dil ekleme)
- Bundle ID: listeden `com.emirhanakbaba.gagaileingilizce` (Xcode imzalama yaptıysa listede çıkar, çıkmazsa developer.apple.com → Identifiers'tan ekle)
- SKU: `gagaileingilizce`

### 2.4 Yükle
Xcode'da üstten cihaz olarak **Any iOS Device (arm64)** seç → **Product → Archive** → açılan pencerede **Distribute App → App Store Connect → Upload**.
Yükleme 10-30 dakika içinde App Store Connect'te **TestFlight** sekmesinde görünür. İstersen önce TestFlight'ta aile üyeleriyle dene.

### 2.5 Mağaza sayfasını doldur ve incelemeye gönder
`gaga-ile-ingilizce-magaza/MAGAZA_METINLERI.md` (ayrı zip) dosyasındaki metinleri ve form cevaplarını kopyala:
- Ekran görüntüleri: `gaga-ile-ingilizce-magaza/screenshots/iphone-6.9`, `iphone-6.3` ve `ipad-13`
- **App Privacy → Data Not Collected**
- **Age Rating** anketi: hepsi "None" → 4+
- Fiyat: Ücretsiz · Kategori: Eğitim
- Gizlilik ve destek adresi: `gaga-ile-ingilizce-magaza/web/` içindeki iki sayfayı kişisel sitene yükleyip adreslerini gir
- Yapıyı (build) seç → **Add for Review → Submit**

İnceleme genelde 1-3 gün sürer.

---

## 3. Android → Google Play

### 3.1 Android Studio'da aç
```bash
npx cap open android
```
İlk açılışta Gradle senkronizasyonu birkaç dakika sürer, bitmesini bekle.

### 3.2 Telefonda dene
Android telefonu USB ile bağla (Geliştirici seçenekleri → USB hata ayıklama açık) → ▶ Run. Kontrol listesi:
- [ ] Telefonun **geri tuşu/hareketi** bir önceki ekrana dönüyor, haritada uygulamadan çıkıyor
- [ ] Alttaki gezinme çubuğu ve üstteki durum çubuğu içeriğe binmiyor
- [ ] Ses, uçak modu, kapat-aç sonrası ilerleme

### 3.3 İmzalı paket (AAB) üret
**Build → Generate Signed App Bundle or APK → Android App Bundle**
- **Create new** ile yeni bir anahtar (keystore) oluştur. Dosyayı ve şifreleri **güvenli bir yere yedekle**. Bu anahtar olmadan güncelleme yükleyemezsin.
- Build variant: **release** → Finish
- Çıktı: `android/app/release/app-release.aab`

### 3.4 Play Console
play.google.com/console → **Uygulama oluştur**
- Ad: Gaga ile İngilizce · Varsayılan dil: Türkçe · Uygulama · **Ücretsiz**
- **Uygulama içeriği** bölümündeki formları `MAGAZA_METINLERI.md`'deki cevaplarla doldur (gizlilik politikası, reklam yok, içerik derecelendirmesi, hedef kitle, veri güvenliği)
- **Ana mağaza girişi:** metinler, `google-play-icon-512.png`, `google-play-feature-1024x500.png`, `screenshots/android-phone/`

### 3.5 Kapalı test (yeni kişisel hesaplar için zorunlu)
Kişisel Play hesabın 13 Kasım 2023'ten sonra açıldıysa, yayına çıkmadan önce **en az 12 test kullanıcısıyla 14 gün kesintisiz kapalı test** yapman gerekiyor.
1. **Test → Kapalı test → Kanal oluştur** → AAB'yi yükle
2. Test kullanıcısı olarak en az 12 Gmail adresi ekle (aile, arkadaşlar)
3. Herkes katılım linkine tıklayıp uygulamayı **Play Store'dan** kursun ve 14 gün boyunca testte kalsın
4. 14 gün sonra **Üretime erişim başvurusu** yap, ardından **Üretim** kanalına yayınla

İpucu: Test süresince yeni sürüm yüklemekten kaçın, testçilerin uygulamayı arada bir açmasını iste.

---

## 4. Güncelleme yaparken

1. İçerik ya da tasarım değişikliği `www/index.html` içinde yapılır. Resimler `www/img`, sesler `www/audio` klasöründe.
2. `npx cap sync`
3. Sürüm numaralarını artır:
   - iOS: Xcode → App hedefi → General → **Version** (ör. 1.1) ve **Build** (ör. 2)
   - Android: `android/app/build.gradle` → `versionName "1.1"` ve `versionCode 2`
4. Yukarıdaki yükleme adımlarını tekrarla.

---

## Bu projede uygulamaya özel yapılanlar

- Yazı tipi uygulamanın içine gömüldü. Uygulama hiçbir dış sunucuya bağlanmıyor.
- İlerleme cihazın kalıcı depolamasında tutuluyor (iOS UserDefaults, Android SharedPreferences). Android'in otomatik yedeklemesi açık, telefon değişince ilerleme Google yedeğiyle taşınabilir.
- iOS'ta ses "playback" moduna alındı, sessiz düğmesine takılmıyor (`ios/App/App/AppDelegate.swift`).
- Android geri tuşu uygulamanın içinde geri gidiyor.
- Çentik, Dynamic Island ve Android kenardan kenara ekranlar için güvenli alan boşlukları var.
- Telefonda yalnızca dikey kullanım. iPad'de her yön açık.
- Yakınlaştırma, metin seçme ve uzun basma menüleri kapatıldı.
- Apple'ın istediği gizlilik dosyası eklendi (`ios/App/App/PrivacyInfo.xcprivacy`): takip yok, veri toplama yok.
- Şifreleme sorusu için `ITSAppUsesNonExemptEncryption = NO` ayarlandı.
- Profil ekranında **ℹ️ Hakkında** sayfası var: gizlilik notu ve lisanslar (Fluent Emoji: MIT, Baloo 2: OFL, ses: Piper "Joe", CC0).
