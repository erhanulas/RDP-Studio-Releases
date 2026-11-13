# EU RDP — macOS sürümleri

Apple Silicon için yerel macOS uzak masaüstü istemcisi. **macOS 27 veya üzeri** gerekir.

Bu depo yalnızca kurulum paketlerini, imzalı güncelleme akışını ve sürüm notlarını içerir. Uygulamanın kaynak kodu ayrı bir private depoda tutulur.

## Kurulum

[Son sürümden](https://github.com/erhanulas/EU-RDP-Releases/releases/latest) `.pkg` dosyasını indirin ve macOS Installer ile açın. Uygulama `/Applications/EU RDP.app` konumuna kurulur. Kurulum yönetici yetkisi isteyebilir. Eski `~/Applications` kopyası yerine bu konumdaki uygulamayı açın.

Uygulama kalıcı yerel sertifikayla imzalanmıştır. Apple Developer ID ile imzalanmış veya Apple tarafından noter onaylı değildir; macOS ilk açılışta güven onayı isteyebilir. Kurulum paketinin SHA-256 özeti her sürümle birlikte yayımlanır. Uygulama içi güncelleme akışı ve indirmeler ayrıca Ed25519 imzasıyla doğrulanır.

## Güncelleme

EU RDP → Güncellemeleri Denetle veya Ayarlar → Güncellemeler. Otomatik denetim varsayılan olarak açıktır ve ayarlardan kapatılabilir. Kurulum kullanıcı onayıyla yapılır; açık RDP bağlantıları kapanır. Windows oturumu kapatılmaz.

## Özellikler

- Klasörler, alt klasörler, renkler ve simgeler
- Tek pencerede sürüklenebilir RDP sekmeleri
- Retina görüntü ve otomatik çözünürlük
- Ortak hesaplar ve macOS Anahtar Zinciri’nde parolalar
- Parolasız JSON / Windows `.rdp` içe ve dışa aktarma
- Aydınlık, karanlık ve sistem teması
- Bağlantı geçmişi ve süreler
- Command → Ctrl eşlemesi ve aktif RDP oturumuyla çift yönlü metin, görsel ve dosya panosu

Geliştirme sürümüdür. Uzun süreli bağlantı ve farklı Windows sürümleriyle kabul testleri devam eder.
