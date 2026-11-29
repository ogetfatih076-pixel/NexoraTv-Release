# NexoraTv — Android TV & Mobil IPTV Oynatıcı

**NexoraTv**, Android TV, Google TV ve Android mobil cihazlar için modern arayüzle geliştirilmiş yüksek performanslı bir IPTV oynatıcıdır. Xtream Codes, M3U ve Stalker Portal kaynaklarını destekler; canlı TV, EPG yayın akışı, film/dizi (VOD) arşivi ve Spor Merkezi özelliklerini tek bir uygulamada sunar.

---

## Doğrudan APK İndirme Bağlantıları

| Platform | Güncel Sürüm | İndirme Bağlantısı |
| :--- | :---: | :--- |
| **Android TV / Google TV** | `v1.1.0` | [NexoraTv-1.1.0-release.apk](https://github.com/ogetfatih076-pixel/NexoraTv-Release/releases/latest/download/NexoraTv-1.1.0-release.apk) |
| **Android Mobil (Telefon / Tablet)** | Güncel | [IptvPro-Mobile.apk](https://github.com/ogetfatih076-pixel/NexoraTv-Release/releases/latest/download/IptvPro-Mobile.apk) |

- **Tüm Sürümler ve Önceki Yayınlar:** [NexoraTv-Release / Releases](https://github.com/ogetfatih076-pixel/NexoraTv-Release/releases)

---

## Android TV'ye Kurulum Adımları

### Yöntem 1: Downloader Uygulaması ile Kurulum (Önerilen)

1. Android TV veya Google TV cihazınızda **Google Play Store**'dan **Downloader** (AFTVnews) uygulamasını yükleyin.
2. TV ayarlarından **Ayarlar → Uygulamalar → Güvenlik ve Kısıtlamalar → Bilinmeyen Uygulamaları Yükle** bölümüne girin ve **Downloader** uygulamasına izin verin.
3. **Downloader** uygulamasını açın ve adres çubuğuna doğrudan TV APK bağlantısını yazın:
   `https://github.com/ogetfatih076-pixel/NexoraTv-Release/releases/latest/download/NexoraTv-1.1.0-release.apk`
4. İndirme tamamlandığında **Yükle (Install)** butonuna basarak kurulumu tamamlayın.

### Yöntem 2: USB Bellek ile Kurulum

1. Yukarıdaki bağlantıdan `NexoraTv-1.1.0-release.apk` dosyasını bilgisayarınıza veya telefonunuza indirin ve bir USB belleğe kopyalayın.
2. USB belleği Android TV cihazınıza takın.
3. TV'nizdeki bir dosya yöneticisi (ör. **Nexora Files** veya başka bir dosya yöneticisi) üzerinden USB bellekteki APK dosyasını açın.
4. Gerekirse dosya yöneticisi için **Bilinmeyen Uygulamaları Yükle** iznini onaylayın ve kurulumu tamamlayın.

---

## Güncel Sürüm Notları (`v1.1.0`)

- **Evrensel Arama Ekranı İzolasyonu & D-Pad İyileştirmeleri:** Arama ekranı tam ekran `Dialog` penceresi içinde izole edildi; sesli aramadan dönüşte TV oynatıcının araya girmesi ve OSD çakışmaları giderildi, raf içi/raflar arası D-Pad odak akışı düzeltildi
- **GitHub Releases Otomatik Güncelleyici:** Açılışta ve `Ayarlar > Hakkında` altından yeni sürüm kontrolü, indirme ilerleme çubuğu ve doğrudan APK kurulum desteği eklendi
- Android TV ve Google TV arayüzünde D-Pad kumanda gezinme ve odak akışı iyileştirmeleri
- Media3 / ExoPlayer ve FFmpeg ses çözücü (AC3, E-AC3, DTS) desteği
- VOD (Film & Dizi) arşivi, kaldığı yerden devam etme ve Spor Merkezi entegrasyonu