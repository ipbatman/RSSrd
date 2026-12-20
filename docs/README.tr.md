# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · **Türkçe** · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.0.1** bir haber okuyucu ve hepsi bir arada bilgi merkezidir. Aboneliklerinizi tek bir akışta birleştirin, makaleleri görsellerle birlikte indirin ve çevrimdışı okuyun. RSSrd hesap veya kendi barındırdığınız bir sunucu gerektirmez.

## Hızlı başlangıç

1. Yan menüyü açın ve **Kaynaklar → + Kaynak ekle** seçeneğini seçin.
2. Kaynak türünü seçin:
    1. Otomatik algılamalı RSS, Atom ve JSON Feed
    2. JSON Feed
    3. RSS olmayan web sitesi
    4. Sayfa değişikliği izleme
    5. Google News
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

### Çevrimdışı okuma

Akışı yenilemeden önce tam metin ve görsel indirmelerini etkinleştirin. İndirmeler tamamlandığında kayıtlı içerikleri çevrimdışı okuyabilirsiniz. Kullanılabilir metnin miktarı, yayıncının web sitesi ziyaretçilerine sunduğu içeriğe bağlıdır.

Bir kaynağa abone olmadan tek bir makaleyi kaydetmek için makaleyi tarayıcınızda açın ve **Paylaş → RSSrd** seçeneğini seçin. Kayıtlı içeriği **Tekil makaleler** bölümünde bulabilirsiniz.

### Çeviri

**Ayarlar → Çeviri** bölümünde hedef dili ve çevirinin ne zaman başlayacağını seçin. Üç mod vardır: isteğe bağlı, açarken ve indirirken. Her abonelik için ayrı bir çeviri modu seçebilirsiniz.

RSSrd dil algılama ve cihaz üzerinde çeviri için Google ML Kit kullanır. Varsayılan olarak dil modellerini ilk kez Wi-Fi üzerinden indirir. Ardından çeviri çevrimdışı kullanılabilir. Özgün metne dönebilir veya iki sürümü birden görüntüleyebilirsiniz. **Depolama** bölümünde kayıtlı çevirileri ve indirilen dil modellerini ayrı ayrı silebilirsiniz.

### Güncellemeler ve bildirimler

- Akışı manuel olarak, zamanlamaya göre, düzenli aralıklarla veya belirtilen süre dolmuşsa uygulamayı açarken yenileyin.
- Arka plan güncellemeleri için Wi-Fi, mobil veri veya her iki bağlantı türünü seçin.
- Bildirimleri yalnızca ihtiyaç duyduğunuz abonelikler için etkinleştirin.
- Bir kaynak güncellenmiyorsa internet servis sağlayıcınızın uyguladığı kısıtlamalar olabilir.

## Veriler ve yedeklemeler

RSSrd kitaplığınızı yerel olarak depolar. Yenileme sırasında uygulama seçili web sitelerine ve görsel sunucularına bağlanır. Dil modellerini indirmek için Google hizmetlerine erişim gerekir.

| Neler yedeklenebilir | Nerede bulunur |
| --- | --- |
| OPML biçiminde abonelikler ve klasörler | Kaynaklar |
| Uygulama ayarları | Ayarlar → Ayarları yedekle |
| Makaleler, abonelikler, yer işaretleri ve okuma geçmişi | Depolama → İçeriği dışa aktar |
| Günlük yedekleme | Ayarlar → Günlük yedekleme |

Uygulamayı yeniden yüklemeden önce ayarlarınızı ve içeriğinizi uygulama dışındaki bir klasöre aktarın. İçe aktarma, ilgili mevcut verilerin yerine geçer. OPML abonelikleri aktarmak için uygundur ancak makalelerin kendisini içermez. Dil modellerini yeniden indirmeniz gerekir.

**Depolama** bölümünde okunmuş ve okunmamış içeriğin ne kadar yer kapladığını kontrol edebilir, saklama sürelerini ayarlayabilir ve hangi makalelerin temizlemeye uygun olduğunu görebilirsiniz.

## Sınırlamalar

- Telegram kanalları herkese açık olmalıdır. Özel kanallar ve hesapla oturum açma desteklenmez.
- RSS olmayan web siteleri ve sayfa değişikliği izlemede RSSrd, sunucunun döndürdüğü HTML'yi işler. Yalnızca JavaScript çalıştırıldıktan sonra görünen içerikler kullanılamayabilir.
- Sayfa değişikliği izleme basit CSS seçicilerini destekler. Sayaçlar, saatler ve reklam blokları gereksiz güncellemeleri tetikleyebilir. İzlenen alanı ilgili öğeyle sınırlayın.
- RSSrd her istek başına tek bir akıştan en fazla 60 kayıt alır.

## APK doğrulaması

20 Aralık 2026'da 67 motorun hiçbiri dosyayı zararlı olarak işaretlemedi (0/67).

- [VirusTotal – 0/67](https://www.virustotal.com/gui/file/d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a?nocache=1)
- APK: `RSSrd v1.0.1.apk` · 71.053.011 bayt
- SHA-256: `d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a`


## Yenilikler

[GitHub sürümleri](https://github.com/ipbatman/RSSrd/releases) · [Hata bildir](https://github.com/ipbatman/RSSrd/issues) · [❤️ Projeyi destekle](https://boosty.to/ipbatman/donate)
