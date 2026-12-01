# RDP Studio — macOS sürümleri

RDP Studio, EU RDP’nin yeni adıdır.

Apple Silicon için yerel macOS uzak masaüstü istemcisi. **macOS 27 veya üzeri** gerekir.

Bu depo yalnızca kurulum paketlerini, imzalı güncelleme akışını ve sürüm notlarını içerir. Uygulamanın kaynak kodu ayrı bir private depoda tutulur.

## Kurulum

[Son sürümden](https://github.com/erhanulas/RDP-Studio-Releases/releases/latest) kurulum dosyasını indirin. `.pkg` dosyasını macOS Installer ile açın. `.dmg` dosyası için uygulamayı Uygulamalar klasörüne sürükleyin. RDP Studio, `/Applications/RDP Studio.app` konumuna kurulur. 0.4.81 geçiş paketi yönetici onayı ister ve kapalı durumdaki eski EU RDP kopyasını arşivler.

Uygulama Developer ID ile imzalanır ve Apple noter onayından geçer. SHA-256 özeti her sürümle birlikte yayımlanır. Uygulama içi güncelleme akışı ve indirmeler ayrıca Ed25519 imzasıyla doğrulanır.

## Güncelleme

RDP Studio → Güncellemeleri Denetle veya Ayarlar → Güncellemeler. Otomatik denetim varsayılan olarak açıktır ve ayarlardan kapatılabilir. Kurulum kullanıcı onayıyla yapılır; açık RDP bağlantıları kapanır. Windows oturumu kapatılmaz.

## Özellikler

- Klasörler, alt klasörler, renkler ve simgeler
- Tek pencerede sürüklenebilir RDP sekmeleri
- Retina görüntü ve otomatik çözünürlük
- Ortak hesaplar ve macOS Anahtar Zinciri’nde parolalar
- JSON ve Windows `.rdp` içe ve dışa aktarma
- Aydınlık, karanlık ve sistem teması
- Bağlantı geçmişi ve süreler
- Command → Ctrl eşlemesi ve aktif RDP oturumuyla çift yönlü metin, görsel ve dosya panosu

Geliştirme sürümüdür. Uzun süreli bağlantı ve farklı Windows sürümleriyle kabul testleri devam eder.
