# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · **Türkçe** · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.1.1** bir haber okuyucu ve hepsi bir arada bilgi merkezidir. Aboneliklerinizi tek bir akışta birleştirin, makaleleri görsellerle birlikte indirin ve çevrimdışı okuyun. RSSrd hesap veya kendi barındırdığınız bir sunucu gerektirmez.

Uygulama yerel Android arayüzünü kullanır ve çevrimdışı makine çevirisini, yerel veri depolamayı ve otomatik yedeklemeleri destekler. RSSrd kayıt olmayı veya kendi sunucunuzu gerektirmez.

## Hızlı başlangıç

1. Yan menüyü açın ve **Kaynaklar → + Kaynak ekle** seçeneğini seçin.
2. Kaynak türünü seçin:
    1. Otomatik algılamalı RSS, Atom ve JSON Feed
    2. JSON Feed
    3. RSS olmayan web sitesi
    4. Sayfa değişikliği izleme
    5. Google News
    6. Herkese açık Telegram kanalları
3. Web sitesi, akış veya kanal adresini girin. İsteğe bağlı olarak bir ad ve klasör belirtin.
4. Makalelerin tam metnini, görselleri ve çevirileri indirip indirmeyeceğinizi seçin. Aboneliği kaydedin.
5. Akışa dönün ve yenileme düğmesine dokunun. **Tümü** sekmesi tüm etkin kaynakların makalelerini görüntüler. Bir kaynağın kendi akışını açmak için simgesine dokunun.

Başka bir okuyucudan abonelikleri aktarmak için **Kaynaklar** bölümünde bir OPML dosyası içe aktarın.

## Kaynaklar

| Tür | Örnek | Kullanılabilir içerik |
| --- | --- | --- |
| RSS ve Atom | Akış veya web sitesi URL'si | Haberler, blog yazıları ve özgün makalelere bağlantılar |
| JSON Feed | `https://www.jsonfeed.org/feed.json` | JSON Feed 1 ve 1.1 biçimindeki gönderiler |
| Telegram | `@telegram` veya `https://t.me/s/telegram` | Herkese açık kanal önizlemesinden metin ve mevcut ilk görsel |
| RSS olmayan web sitesi | `https://www.python.org/blogs/` | Sayfadaki bağlantılar aracılığıyla bulunan yeni makaleler |
| Sayfa değişiklikleri | Sayfa URL'si ve isteğe bağlı CSS seçici | Tıklanabilir bağlantılar içeren metin anlık görüntüleri |
| Google News | `uzay araştırmaları` veya bir Google News akış URL'si | Konuya veya bölgeye göre başlıklar, açıklamalar ve bağlantılar |

### RSS olmayan web siteleri veya sayfa değişikliği izleme

Bir sayfada düzenli olarak yeni makalelere bağlantılar bulunuyorsa **RSS olmayan web sitesi** seçeneğini seçin. Örneğin, `.news a` seçicisi aramayı `news` sınıfına sahip bir öğenin içindeki bağlantılarla sınırlar.

Aynı URL'deki değişiklikleri takip etmek istiyorsanız **Sayfa değişiklikleri** seçeneğini seçin. İlk kontrolde RSSrd başlangıç sürümünü kaydeder. Sonraki kontrollerde metin veya bir bağlantının URL'si değişirse yeni bir kart alırsınız. Önceki sürüm temizliğe kadar kullanılabilir kalır. Anlık görüntüdeki bir bağlantıyı varsayılan tarayıcınızda açmak için bağlantıya dokunun.

Bir ürün fiyatını takip etmek için web sitesi bu işaretlemeyi kullanıyorsa `#price` veya `.product .price` belirtebilirsiniz. Uyarı almak için kaynak ayarlarında bildirimleri etkinleştirin ve Android'de bildirim izni verin.

## Ekran görüntüleri

| Standart görünüm | Kompakt görünüm |
| --- | --- |
| <img src="../images/rssrd.webp" width="270" alt="Standart görünüm RSSrd"> | <img src="../images/rssrd_02.webp" width="270" alt="Kompakt görünüm RSSrd"> |

| Genişletilmiş görünüm | Tema ve dil ayarları |
| --- | --- |
| <img src="../images/rssrd_03.webp" width="270" alt="Genişletilmiş görünüm RSSrd"> | <img src="../images/rssrd_04.webp" width="270" alt="Tema ve dil ayarları RSSrd"> |

| Açık tema |  |
| --- | --- |
| <img src="../images/rssrd_05.webp" width="270" alt="Açık tema RSSrd"> |  |

## Özellikler

### Akış ve okuma

- Okunmamış makale sayaçları bulunan simgelerle kaynaklar arasında geçiş yapın.
- Abonelikleri klasörler halinde düzenleyin, makaleleri arayın ve yeniden eskiye veya eskiden yeniye sıralayın.
- Anahtar kelime filtrelerini yapılandırın ve yinelenen makaleleri hariç tutun.
- Kaydırarak makaleler arasında geçiş yapın. Bir makaleyi yeniden açtığınızda kayıtlı konumdan okumaya devam edin.
- Yazı tipi boyutunu, metin hizalamasını, temayı ve vurgu rengini özelleştirin. Arayüz 21 dili (İngilizce, Almanca, İspanyolca, Fransızca, İtalyanca, Portekizce, Felemenkçe, Lehçe, Ukraynaca, Türkçe, Arapça, Rusça, Farsça, İbranice, Hintçe, Endonezce, Japonca, Korece, Tayca, Vietnamca ve Çince) ve Basitleştirilmiş ve Geleneksel Çince dahil 22 yerelleştirme varyantını destekler.
- Yer işaretlerini ve okuma geçmişini kullanın, özgün makaleleri tarayıcınızda açın.
- Yerel makale görüntüleyici.
- Tam ekran görüntü görüntüleme.

### Çevrimdışı okuma

Akışı yenilemeden önce tam metin ve görsel indirmelerini etkinleştirin. İndirmeler tamamlandığında kayıtlı içerikleri çevrimdışı okuyabilirsiniz. Kullanılabilir metnin miktarı, yayıncının web sitesi ziyaretçilerine sunduğu içeriğe bağlıdır.

Bir kaynağa abone olmadan tek bir makaleyi kaydetmek için makaleyi tarayıcınızda açın ve **Paylaş → RSSrd** seçeneğini seçin. Kayıtlı içeriği **Tekil makaleler** bölümünde bulabilirsiniz.

### Çeviri

**Ayarlar → Çeviri** bölümünde hedef dili ve çevirinin ne zaman başlayacağını seçin. Üç mod vardır: isteğe bağlı, açarken ve indirirken. Her abonelik için ayrı bir çeviri modu seçebilirsiniz.

RSSrd dil algılama ve cihaz üzerinde çeviri için Google ML Kit kullanır. Varsayılan olarak dil modellerini ilk kez Wi-Fi üzerinden indirir. Ardından çeviri çevrimdışı kullanılabilir. Özgün metne dönebilir veya iki sürümü birden görüntüleyebilirsiniz. **Depolama** bölümünde kayıtlı çevirileri ve indirilen dil modellerini ayrı ayrı silebilirsiniz. İnternet bağlantısı varsa çevrimiçi çeviri kullanılır.

### Güncellemeler ve bildirimler

- Akışı manuel olarak, zamanlamaya göre, düzenli aralıklarla veya belirtilen süre dolmuşsa uygulamayı açarken yenileyin.
- Arka plan güncellemeleri için Wi-Fi, mobil veri veya her iki bağlantı türünü seçin.
- Bildirimleri yalnızca ihtiyaç duyduğunuz abonelikler için etkinleştirin.
- Paralel güncellemeler.
- Bir kaynak güncellenmiyorsa sağlayıcının uyguladığı bazı kısıtlamalar vardır.

## Veriler ve yedeklemeler

RSSrd kitaplığınızı yerel olarak SQLite veritabanında saklar. Kaydedilen makaleler, görseller, çeviriler, yer imleri ve okuma geçmişi çevrimdışı kullanılabilir.

| Neler yedeklenebilir | Nerede bulunur |
| --- | --- |
| OPML biçiminde abonelikler ve klasörler | Depolama → OPML |
| Uygulama ayarları | Depolama → Ayarlar |
| Makaleler, abonelikler, yer işaretleri ve okuma geçmişi | Depolama → İçerik |
| Günlük yedekleme | Depolama → Günlük yedekleme |

Uygulamayı yeniden yüklemeden önce ayarlarınızı ve içeriğinizi uygulama dışındaki bir klasöre aktarın. İçe aktarma, ilgili mevcut verilerin yerine geçer. OPML abonelikleri aktarmak için uygundur ancak makalelerin kendisini içermez. Dil modellerini yeniden indirmeniz gerekir.

**Depolama** bölümünde okunmuş ve okunmamış içeriğin ne kadar yer kapladığını kontrol edebilir, saklama sürelerini ayarlayabilir ve hangi makalelerin temizlemeye uygun olduğunu görebilirsiniz.

## Sınırlamalar

- Telegram kanallarının erişilebilir, herkese açık bir önizlemesi olmalıdır. Özel kanallar ve Telegram hesabıyla kimlik doğrulama desteklenmez.
- RSS olmayan web siteleri ve sayfa değişikliği izlemede RSSrd, sunucunun döndürdüğü HTML'yi işler. Yalnızca JavaScript çalıştırıldıktan sonra görünen içerikler kullanılamayabilir.
- İndirilen makalelerin eksiksizliği, özgün içeriğin erişilebilirliğine ve yayıncının kısıtlamalarına bağlıdır.
- Bir RSS veya Atom kaynağı ilk kez eklendiğinde uygulama en fazla 60 makale indirir. Sonraki güncellemeler, kaynak ilgili bağlantıları sağlıyorsa sayfalamayı destekler.
- Kaynakların erişilebilirliği internet bağlantısına, bölgesel kısıtlamalara ve VPN ayarlarına bağlıdır.
- Çevrimdışı çeviri için dil modelleri önceden indirilmelidir.
- Android pil gücünü korumak için arka plan güncellemelerini ve yedeklemeleri erteleyebilir.
- Desteklenen en düşük işletim sistemi sürümü Android 8.0'dır.

## 1.0.31'e kıyasla 1.1.1 sürümündeki yenilikler

- Yeni sosyal medya kaynakları: X, Truth Social
- Kullanıcı tanımlı içerik ayrıştırma şablonları: JSON, CSS seçicileri
- Şablonları GitHub üzerinden merkezi olarak indirme
- Kaliteleri yetersiz olduğu için yerel çeviriciler kaldırıldı, yalnızca API anahtarı gerektirmeyen Google Translate bırakıldı
- Video desteği: Telegram ve web sayfaları
- Çok sayıda görsel düzenleme

## 1.0.1'e kıyasla 1.0.31 sürümündeki yenilikler

### Arayüz ve okuma

- Kotlin ile yerel Android arayüzü.
- WebView ve JavaScript arayüzünün tamamen kaldırılması.
- Yeniden tasarlanan makale görüntüleyici.
- Makaleler arasında akıcı geçiş animasyonları.
- Başlıkların, paragrafların, listelerin, alıntıların, tabloların ve kaynak kodun daha iyi görüntülenmesi.
- Hareketlerle görselleri yakınlaştırma.
- Çevrimdışı görüntüleme için özgün görsellerin kaydedilmesi.
- Makale başlıkları ve gövde metninin yazı tipi boyutunun eş zamanlı ayarlanması.
- Makaleleri okundu olarak işaretleme mekanizmalarının geliştirilmesi.
- Yeniden tasarlanan Kaynaklar, Ayarlar ve Depolama bölümleri.

### Performans

- Uygulamanın çok daha hızlı soğuk başlatılması.
- Akış kartlarının sayfalı yüklenmesi.
- Makaleleri görüntülemek için RecyclerView kullanımı.
- Optimize edilmiş RAM ve grafik belleği kullanımı.
- Bileşenlerin ertelenmiş başlatılması.
- Optimize edilmiş görsel önbellekleme ve kod çözme.
- Uygulamanın ana iş parçacığındaki yükün azaltılması.

### Ağ

- Paralel kaynak güncellemeleri.
- Uyarlanabilir ağ zaman aşımları.
- VPN kullanımında iyileştirilmiş çalışma.
- Geçici TLS hatalarının işlenmesi.
- Etkisiz bağlantı tekrar denemelerinin sınırlandırılması.
- RSS ve Atom sayfalama desteği.
- Herkese açık Telegram kanallarının daha iyi işlenmesi.
- İndirilen metinlerin azami boyutunun artırılması.
- Tekrarlanan indirmelerin ve internet trafiğinin azaltılması.

### Veri depolama

- Kitaplığın SQLite üzerinde yerel olarak depolanmasına geçiş.
- Kaydedilen makalelerde tam metin arama.
- Optimize edilmiş veri okuma ve yazma.
- Yinelenen görsellerin tekilleştirilmesi.
- Çevrimdışı okuma için arka planda görsel indirme.
- Büyük kitaplıkların akış halinde içe ve dışa aktarılması.
- Uygulama güncellemelerinde geliştirilmiş veri koruması.
- Makalelerin toplu silinmesine karşı koruma.
- Otomatik temizleme önizlemesi.
- Görselleri içeren depolama kullanımı grafiği.
- Geliştirilmiş günlük yedeklemeler.

### Çeviri

- Makale dili algılamasının optimize edilmesi.
- Geliştirilmiş çeviri önbellekleme.
- Optimize edilmiş Google ML Kit kullanımı.
- Ek bir çevrimiçi çevirmen desteği.
- Çevrimdışı çeviri özelliğinin korunması.

### Uygulama boyutu

- R8 ile kod optimizasyonu.
- Kullanılmayan kaynakların kaldırılması.
- Yerel kitaplıkların sıkıştırılması.
- ARM64, ARM32, x86 ve x86_64 için ayrı kurulum dosyalarının desteklenmesi.
- Evrensel kurulum dosyasının korunması.

### Kararlılık ve tanılama

- Genişletilmiş ağ bağlantısı tanılaması.
- Uygulama başlatma ve makale açma hızlarının ölçülmesi.
- RAM ve grafik belleği kullanımının izlenmesi.
- Arayüz ve animasyon akıcılığının ölçülmesi.
- Akış, metin ve görsel trafiğinin ayrı ayrı hesaplanması.
- Büyük kitaplıkların yük testleri.
- Veri geçişinin ve yedekten geri yüklemenin doğrulanması.
- Android 8 ve Android 15 ile otomatik uyumluluk testleri.

## APK doğrulaması

1 Ocak 2027'de 68 motorun hiçbiri dosyayı zararlı olarak işaretlemedi (0/68).

- [VirusTotal – 0/68](https://www.virustotal.com/gui/file/11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91?nocache=1)
- APK: `RSSrd v1.1.1.apk` · 3.712.003 bayt
- SHA-256: `11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91`


## Yenilikler

[GitHub sürümleri](https://github.com/ipbatman/RSSrd/releases) · [Hata bildir](https://github.com/ipbatman/RSSrd/issues) · [❤️ Projeyi destekle](https://boosty.to/ipbatman/donate)
