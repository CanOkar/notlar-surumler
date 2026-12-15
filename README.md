<p align="center"><img src="logo.png" width="128" height="128" alt="Notlar"></p>

<h1 align="center">Notlar</h1>

Notlar, notları bilgisayarındaki bir klasörde düz Markdown dosyaları olarak tutan, Windows ve macOS için
bir masaüstü not defteri uygulamasıdır. Notların kendi dosyaların olarak kalır; uygulama olmadan da her
metin düzenleyicisiyle açılabilir.

Bu depo yalnızca uygulamanın **yayımlanmış sürümlerini** (kurulum paketleri ve sürüm notları) barındırır;
kaynak kodu burada değildir.

## Öne çıkanlar

- **Üç panelli düzen:** solda iç içe defterler, ortada not listesi, sağda not.
- **Canlı düzenleme:** Markdown işaretleri görünmeden biçimli yazma; tablolar, resimler, kod blokları,
  açılır listeler, kontrol listeleri, katlanabilir başlıklar.
- **Sekmeler ve hızlı açma:** birden çok not yan yana, geçmişte geri/ileri, tüm notlarda tam metin arama.
- **Şifreli defterler:** seçtiğin defterler parolayla şifrelenir; Touch ID / Windows Hello ile açılabilir.
- **Şifre kasaları:** KeePass (.kdbx) uyumlu kasalar, tek kullanımlık kodlar (TOTP) ve tarayıcı eklentisi desteği.
- **Eşitleme:** Google Drive ya da eşitlenen bir klasör (ör. Drive masaüstü) üzerinden bilgisayarlar arasında.
- **Yedekleme ve geçmiş:** zamanlanmış (istenirse şifreli) yedekler, her notun eski sürümleri, çöp kutusu.
- **İçe / dışa aktarma:** .enex ve OneNote (.one) defterleri, Markdown / metin / HTML dosyaları;
  PDF, Markdown ve ZIP olarak dışa aktarma.
- **Web Clipper:** tarayıcı eklentisiyle web sayfalarını resimleriyle birlikte nota kaydetme.
- **Türkçe ve İngilizce arayüz**, açık ve koyu tema.

## İndirme ve kurulum

En son sürüm: **[Releases](../../releases/latest)** sayfasından.

| Sistem | Dosya | Gereksinim |
| --- | --- | --- |
| Windows | `Notlar-v<sürüm>-setup.exe` | Windows 10 / 11, 64 bit |
| macOS | `Notlar-v<sürüm>-mac-arm64.dmg` | macOS 11 Big Sur ve sonrası, Apple Silicon (M1 ve sonrası) |
| macOS (Intel) | `Notlar-v<sürüm>-mac-x64.dmg` | macOS 11 Big Sur ve sonrası, Intel işlemcili Mac (3.66.0 ve sonrası) |

**Windows:** `setup.exe`yi çalıştır. Yönetici izni istemez; Notlar kullanıcı klasörüne kurulur, masaüstü ve
Başlat menüsü kısayolu oluşturulur. Paket imzalı olmadığı için Windows "bilgisayarınız korundu" uyarısı
verebilir: **Ek bilgi > Yine de çalıştır**.

**macOS:** dmg'yi aç, Notlar'ı **Uygulamalar** klasörüne sürükle ve oradan çalıştır. Uygulama Apple
geliştirici imzası taşımadığı için ilk açılışta macOS uyarı verebilir: Notlar'a sağ tıklayıp **Aç** de ya da
**Sistem Ayarları > Gizlilik ve Güvenlik** bölümünden izin ver. Mac'inin işlemcisini  > Bu Mac Hakkında bölümünden öğrenebilirsin: "Apple M…" yazıyorsa mac-arm64, "Intel" yazıyorsa mac-x64 paketini indir. Yanlış paket açılmaz, simgenin üstünde çizgi görünür.

## Güncellemeler

Kurulu Notlar yeni sürümleri bu depodan kendisi bulur: açıldıktan kısa süre sonra ve birkaç saatte bir
bakar, yeni sürüm varsa yeniliklerle birlikte sorar (**Güncelle / Sonra**). Onaylayınca paket iner,
bütünlüğü (SHA-512) denetlenir, Notlar notları kaydedip kapanır ve yeni sürümle yeniden açılır.
Otomatik denetim **Ayarlar > Güncellemeler** bölümünden kapatılabilir; **Yardım > Güncellemeleri Denetle**
ile elle de bakılabilir.

Her sürümde üç dosya bulunur: iki kurulum paketi ve uygulamanın okuduğu `notlar-surum.json`
(sürüm, tarih, yenilikler, paketlerin boyutu ve SHA-512 özeti).

## Verilerin nerede?

- **Notlar:** seçtiğin kasa klasöründe, Markdown dosyaları olarak.
- **Ayarlar:** Windows'ta `%APPDATA%\notlar`, macOS'ta `~/Library/Application Support/Notlar`.

Uygulamayı kaldırmak notlarına ve ayarlarına dokunmaz.
