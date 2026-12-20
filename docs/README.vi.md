# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · **Tiếng Việt** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.0.1** là trình đọc tin tức và trung tâm thông tin tất cả trong một. Tập hợp các đăng ký của bạn vào một nguồn cấp dữ liệu, tải xuống bài viết kèm hình ảnh và đọc ngoại tuyến. RSSrd không yêu cầu tài khoản hay máy chủ tự lưu trữ.

## Bắt đầu nhanh

1. Mở menu bên và chọn **Nguồn → + Thêm nguồn**.
2. Chọn loại nguồn:
    1. RSS, Atom và JSON Feed, hỗ trợ tự động phát hiện
    2. JSON Feed
    3. Trang web không có RSS
    4. Theo dõi thay đổi trang
    5. Google News
3. Nhập địa chỉ trang web, nguồn cấp dữ liệu hoặc kênh. Bạn có thể chỉ định tên và thư mục nếu muốn.
4. Chọn có tải xuống toàn văn bài viết, hình ảnh và bản dịch hay không. Lưu đăng ký.
5. Quay lại nguồn cấp dữ liệu và nhấn nút làm mới. Tab **Tất cả** hiển thị bài viết từ tất cả các nguồn đã bật. Nhấn biểu tượng nguồn để mở nguồn cấp dữ liệu riêng của nguồn đó.

Để chuyển đăng ký từ trình đọc khác, nhập tệp OPML trong mục **Nguồn**.

## Nguồn

| Loại | Ví dụ | Nội dung có sẵn |
| --- | --- | --- |
| RSS và Atom | URL nguồn cấp dữ liệu hoặc trang web | Tin tức, bài đăng blog và liên kết tới bài viết gốc |
| JSON Feed | `https://www.jsonfeed.org/feed.json` | Bài đăng ở định dạng JSON Feed 1 và 1.1 |
| Telegram | `@telegram` hoặc `https://t.me/s/telegram` | Văn bản và hình ảnh đầu tiên có sẵn từ bản xem trước công khai của kênh |
| Trang web không có RSS | `https://www.python.org/blogs/` | Bài viết mới được phát hiện thông qua các liên kết trên trang |
| Thay đổi trang | URL trang và bộ chọn CSS tùy chọn | Bản chụp văn bản với liên kết có thể nhấp |
| Google News | `khám phá không gian` hoặc URL nguồn cấp Google News | Tiêu đề, mô tả và liên kết theo chủ đề hoặc khu vực |

### Trang web không có RSS hoặc theo dõi thay đổi trang

Chọn **Trang web không có RSS** nếu một trang thường xuyên chứa liên kết đến bài viết mới. Ví dụ, bộ chọn `.news a` giới hạn tìm kiếm vào các liên kết bên trong phần tử có lớp `news`.

Chọn **Thay đổi trang** nếu bạn muốn theo dõi các thay đổi tại cùng một URL. Trong lần kiểm tra đầu tiên, RSSrd lưu phiên bản ban đầu. Trong các lần kiểm tra tiếp theo, bạn nhận được thẻ mới nếu văn bản hoặc URL của liên kết thay đổi. Phiên bản trước vẫn có sẵn cho đến khi dọn dẹp. Nhấn vào liên kết trong bản chụp để mở trong trình duyệt mặc định.

Để theo dõi giá sản phẩm, bạn có thể chỉ định `#price` hoặc `.product .price` nếu trang web sử dụng kiểu đánh dấu đó. Để nhận cảnh báo, bật thông báo trong cài đặt nguồn và cấp quyền thông báo trong Android.

## Ảnh chụp màn hình

| Chế độ xem tiêu chuẩn | Chế độ xem thu gọn |
| --- | --- |
| <img src="../images/rssrd.webp" width="270" alt="Chế độ xem tiêu chuẩn RSSrd"> | <img src="../images/rssrd_02.webp" width="270" alt="Chế độ xem thu gọn RSSrd"> |

| Chế độ xem mở rộng | Cài đặt chủ đề và ngôn ngữ |
| --- | --- |
| <img src="../images/rssrd_03.webp" width="270" alt="Chế độ xem mở rộng RSSrd"> | <img src="../images/rssrd_04.webp" width="270" alt="Cài đặt chủ đề và ngôn ngữ RSSrd"> |

| Chủ đề sáng |  |
| --- | --- |
| <img src="../images/rssrd_05.webp" width="270" alt="Chủ đề sáng RSSrd"> |  |

## Tính năng

### Nguồn cấp dữ liệu và đọc

- Chuyển đổi giữa các nguồn bằng biểu tượng có bộ đếm bài viết chưa đọc.
- Sắp xếp đăng ký vào thư mục, tìm kiếm bài viết và sắp xếp từ mới nhất đến cũ nhất hoặc ngược lại.
- Định cấu hình bộ lọc từ khóa và loại trừ bài viết trùng lặp.
- Vuốt để chuyển giữa các bài viết. Khi mở lại bài viết, tiếp tục đọc từ vị trí đã lưu.
- Tùy chỉnh kích thước phông chữ, căn chỉnh văn bản, chủ đề và màu nhấn. Giao diện hỗ trợ 21 ngôn ngữ (tiếng Anh, Đức, Tây Ban Nha, Pháp, Ý, Bồ Đào Nha, Hà Lan, Ba Lan, Ukraina, Thổ Nhĩ Kỳ, Ả Rập, Nga, Ba Tư, Do Thái, Hindi, Indonesia, Nhật Bản, Hàn Quốc, Thái, Việt và Trung Quốc) và 22 biến thể bản địa hóa, bao gồm tiếng Trung giản thể và phồn thể.
- Sử dụng dấu trang và lịch sử đọc, đồng thời mở bài viết gốc trong trình duyệt.

### Đọc ngoại tuyến

Bật tải xuống toàn văn và hình ảnh trước khi làm mới nguồn cấp dữ liệu. Sau khi tải xuống hoàn tất, bạn có thể đọc nội dung đã lưu ngoại tuyến. Lượng văn bản có sẵn phụ thuộc vào nội dung mà nhà xuất bản cho phép khách truy cập trang web tiếp cận.

Để lưu một bài viết riêng lẻ mà không đăng ký nguồn, hãy mở bài viết trong trình duyệt và chọn **Chia sẻ → RSSrd**. Tìm nội dung đã lưu trong mục **Bài viết riêng lẻ**.

### Dịch

Trong **Cài đặt → Dịch**, chọn ngôn ngữ đích và thời điểm bắt đầu dịch. Có ba chế độ: theo yêu cầu, khi mở và khi tải xuống. Bạn có thể chọn chế độ dịch riêng cho từng đăng ký.

RSSrd sử dụng Google ML Kit để phát hiện ngôn ngữ và dịch trên thiết bị. Theo mặc định, ứng dụng tải xuống mô hình ngôn ngữ lần đầu qua Wi-Fi. Sau đó, bản dịch có thể thực hiện ngoại tuyến. Bạn có thể quay lại bản gốc hoặc hiển thị cả hai phiên bản. Trong mục **Bộ nhớ**, bạn có thể xóa riêng bản dịch đã lưu và mô hình ngôn ngữ đã tải xuống.

### Cập nhật và thông báo

- Làm mới nguồn cấp dữ liệu theo cách thủ công, theo lịch, theo khoảng thời gian đều đặn hoặc khi mở ứng dụng nếu khoảng thời gian đã chỉ định đã trôi qua.
- Chọn Wi-Fi, dữ liệu di động hoặc cả hai loại kết nối cho các bản cập nhật nền.
- Chỉ bật thông báo cho các đăng ký cần thiết.
- Nếu một nguồn không cập nhật được, nhà cung cấp dịch vụ Internet của bạn có thể đã áp dụng hạn chế.

## Dữ liệu và bản sao lưu

RSSrd lưu trữ thư viện của bạn cục bộ. Khi làm mới, ứng dụng kết nối với các trang web đã chọn và máy chủ hình ảnh. Tải xuống mô hình ngôn ngữ yêu cầu quyền truy cập dịch vụ Google.

| Nội dung cần sao lưu | Vị trí |
| --- | --- |
| Đăng ký và thư mục ở định dạng OPML | Nguồn |
| Cài đặt ứng dụng | Cài đặt → Sao lưu cài đặt |
| Bài viết, đăng ký, dấu trang và lịch sử đọc | Bộ nhớ → Xuất nội dung |
| Sao lưu hằng ngày | Cài đặt → Sao lưu hằng ngày |

Trước khi cài đặt lại ứng dụng, hãy xuất cài đặt và nội dung sang thư mục bên ngoài ứng dụng. Việc nhập sẽ thay thế dữ liệu hiện có tương ứng. OPML phù hợp để chuyển đăng ký nhưng không chứa chính các bài viết. Bạn sẽ cần tải lại mô hình ngôn ngữ.

Trong **Bộ nhớ**, bạn có thể kiểm tra dung lượng mà nội dung đã đọc và chưa đọc chiếm, định cấu hình thời hạn lưu giữ và xem bài viết nào đủ điều kiện dọn dẹp.

## Hạn chế

- Kênh Telegram phải công khai. Kênh riêng tư và đăng nhập bằng tài khoản không được hỗ trợ.
- Đối với trang web không có RSS và việc theo dõi thay đổi trang, RSSrd xử lý HTML do máy chủ trả về. Nội dung chỉ xuất hiện sau khi thực thi JavaScript có thể không khả dụng.
- Theo dõi thay đổi trang hỗ trợ các bộ chọn CSS đơn giản. Bộ đếm, đồng hồ và khối quảng cáo có thể kích hoạt các bản cập nhật không cần thiết. Giới hạn khu vực theo dõi vào phần tử có liên quan.
- RSSrd truy xuất tối đa 60 mục từ một nguồn cấp dữ liệu cho mỗi yêu cầu.

## Xác minh APK

Vào ngày 20 tháng 12 năm 2026, không có công cụ nào trong số 67 công cụ đánh dấu tệp là độc hại (0/67).

- [VirusTotal – 0/67](https://www.virustotal.com/gui/file/d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a?nocache=1)
- APK: `RSSrd v1.0.1.apk` · 71.053.011 byte
- SHA-256: `d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a`


## Có gì mới

[Bản phát hành trên GitHub](https://github.com/ipbatman/RSSrd/releases) · [Báo cáo lỗi](https://github.com/ipbatman/RSSrd/issues) · [❤️ Hỗ trợ dự án](https://boosty.to/ipbatman/donate)
