# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · **Tiếng Việt** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.1.1** là trình đọc tin tức và trung tâm thông tin tất cả trong một. Tập hợp các đăng ký của bạn vào một nguồn cấp dữ liệu, tải xuống bài viết kèm hình ảnh và đọc ngoại tuyến. RSSrd không yêu cầu tài khoản hay máy chủ tự lưu trữ.

Ứng dụng sử dụng giao diện Android gốc và hỗ trợ dịch máy ngoại tuyến, lưu trữ dữ liệu cục bộ và sao lưu tự động. RSSrd không yêu cầu đăng ký hay máy chủ riêng.

## Bắt đầu nhanh

1. Mở menu bên và chọn **Nguồn → + Thêm nguồn**.
2. Chọn loại nguồn:
    1. RSS, Atom và JSON Feed, hỗ trợ tự động phát hiện
    2. JSON Feed
    3. Trang web không có RSS
    4. Theo dõi thay đổi trang
    5. Google News
    6. Kênh Telegram công khai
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
- Trình xem bài viết gốc của Android.
- Xem ảnh toàn màn hình.

### Đọc ngoại tuyến

Bật tải xuống toàn văn và hình ảnh trước khi làm mới nguồn cấp dữ liệu. Sau khi tải xuống hoàn tất, bạn có thể đọc nội dung đã lưu ngoại tuyến. Lượng văn bản có sẵn phụ thuộc vào nội dung mà nhà xuất bản cho phép khách truy cập trang web tiếp cận.

Để lưu một bài viết riêng lẻ mà không đăng ký nguồn, hãy mở bài viết trong trình duyệt và chọn **Chia sẻ → RSSrd**. Tìm nội dung đã lưu trong mục **Bài viết riêng lẻ**.

### Dịch

Trong **Cài đặt → Dịch**, chọn ngôn ngữ đích và thời điểm bắt đầu dịch. Có ba chế độ: theo yêu cầu, khi mở và khi tải xuống. Bạn có thể chọn chế độ dịch riêng cho từng đăng ký.

RSSrd sử dụng Google ML Kit để phát hiện ngôn ngữ và dịch trên thiết bị. Theo mặc định, ứng dụng tải xuống mô hình ngôn ngữ lần đầu qua Wi-Fi. Sau đó, bản dịch có thể thực hiện ngoại tuyến. Bạn có thể quay lại bản gốc hoặc hiển thị cả hai phiên bản. Trong mục **Bộ nhớ**, bạn có thể xóa riêng bản dịch đã lưu và mô hình ngôn ngữ đã tải xuống. Khi có kết nối Internet, ứng dụng sử dụng dịch trực tuyến.

### Cập nhật và thông báo

- Làm mới nguồn cấp dữ liệu theo cách thủ công, theo lịch, theo khoảng thời gian đều đặn hoặc khi mở ứng dụng nếu khoảng thời gian đã chỉ định đã trôi qua.
- Chọn Wi-Fi, dữ liệu di động hoặc cả hai loại kết nối cho các bản cập nhật nền.
- Chỉ bật thông báo cho các đăng ký cần thiết.
- Cập nhật song song.
- Nếu một nguồn không cập nhật được, nhà cung cấp đã áp dụng một số hạn chế.

## Dữ liệu và bản sao lưu

RSSrd lưu trữ thư viện của bạn cục bộ trong cơ sở dữ liệu SQLite. Bài viết đã lưu, hình ảnh, bản dịch, dấu trang và lịch sử đọc đều có thể truy cập ngoại tuyến.

| Nội dung cần sao lưu | Vị trí |
| --- | --- |
| Đăng ký và thư mục ở định dạng OPML | Bộ nhớ → OPML |
| Cài đặt ứng dụng | Bộ nhớ → Cài đặt |
| Bài viết, đăng ký, dấu trang và lịch sử đọc | Bộ nhớ → Nội dung |
| Sao lưu hằng ngày | Bộ nhớ → Sao lưu hằng ngày |

Trước khi cài đặt lại ứng dụng, hãy xuất cài đặt và nội dung sang thư mục bên ngoài ứng dụng. Việc nhập sẽ thay thế dữ liệu hiện có tương ứng. OPML phù hợp để chuyển đăng ký nhưng không chứa chính các bài viết. Bạn sẽ cần tải lại mô hình ngôn ngữ.

Trong **Bộ nhớ**, bạn có thể kiểm tra dung lượng mà nội dung đã đọc và chưa đọc chiếm, định cấu hình thời hạn lưu giữ và xem bài viết nào đủ điều kiện dọn dẹp.

## Hạn chế

- Các kênh Telegram phải có bản xem trước công khai có thể truy cập được. Ứng dụng không hỗ trợ kênh riêng tư và xác thực bằng tài khoản Telegram.
- Đối với trang web không có RSS và việc theo dõi thay đổi trang, RSSrd xử lý HTML do máy chủ trả về. Nội dung chỉ xuất hiện sau khi thực thi JavaScript có thể không khả dụng.
- Mức độ đầy đủ của bài viết tải xuống phụ thuộc vào khả năng truy cập nội dung gốc và các hạn chế của nhà xuất bản.
- Khi thêm nguồn RSS hoặc Atom lần đầu, ứng dụng tải tối đa 60 bài viết. Các lần cập nhật tiếp theo hỗ trợ phân trang nếu nguồn cung cấp các liên kết tương ứng.
- Khả năng truy cập từng nguồn phụ thuộc vào kết nối Internet, hạn chế theo khu vực và cài đặt VPN.
- Cần tải trước các mô hình ngôn ngữ để dịch ngoại tuyến.
- Android có thể trì hoãn cập nhật nền và sao lưu để tiết kiệm pin.
- Phiên bản hệ điều hành tối thiểu được hỗ trợ là Android 8.0.

## Điểm mới trong phiên bản 1.1.1 so với 1.0.31

- Nguồn mạng xã hội mới: X, Truth Social
- Mẫu trích xuất nội dung do người dùng định nghĩa: JSON, bộ chọn CSS
- Tải xuống tập trung các mẫu từ GitHub
- Loại bỏ các trình dịch cục bộ do chất lượng không đạt yêu cầu, chỉ giữ lại Google Translate không cần khóa API
- Hỗ trợ video: Telegram và các trang web
- Nhiều thay đổi về giao diện

## Điểm mới trong phiên bản 1.0.31 so với 1.0.1

### Giao diện và đọc

- Giao diện Android gốc viết bằng Kotlin.
- Loại bỏ hoàn toàn WebView và giao diện JavaScript.
- Thiết kế lại trình xem bài viết.
- Hiệu ứng chuyển đổi bài viết mượt mà.
- Cải thiện hiển thị tiêu đề, đoạn văn, danh sách, trích dẫn, bảng và mã nguồn.
- Thu phóng ảnh bằng cử chỉ.
- Lưu ảnh gốc để xem ngoại tuyến.
- Điều chỉnh đồng bộ cỡ chữ của tiêu đề và nội dung bài viết.
- Cải thiện cơ chế đánh dấu bài viết đã đọc.
- Thiết kế lại các mục Nguồn, Cài đặt và Bộ nhớ.

### Hiệu năng

- Khởi động nguội ứng dụng nhanh hơn đáng kể.
- Tải thẻ trong nguồn cấp dữ liệu theo trang.
- Sử dụng RecyclerView để hiển thị bài viết.
- Tối ưu hóa mức sử dụng RAM và bộ nhớ đồ họa.
- Trì hoãn khởi tạo thành phần.
- Tối ưu hóa bộ nhớ đệm và giải mã hình ảnh.
- Giảm tải cho luồng chính của ứng dụng.

### Mạng

- Cập nhật nguồn song song.
- Thời gian chờ mạng thích ứng.
- Cải thiện hoạt động khi sử dụng VPN.
- Xử lý lỗi TLS tạm thời.
- Hạn chế các lần thử kết nối lại không hiệu quả.
- Hỗ trợ phân trang RSS và Atom.
- Cải thiện xử lý các kênh Telegram công khai.
- Tăng kích thước tối đa của văn bản tải xuống.
- Giảm tải xuống lặp lại và lưu lượng Internet.

### Lưu trữ dữ liệu

- Chuyển sang lưu trữ thư viện cục bộ trong SQLite.
- Tìm kiếm toàn văn trong các bài viết đã lưu.
- Tối ưu hóa đọc và ghi dữ liệu.
- Loại bỏ hình ảnh trùng lặp.
- Tải ảnh trong nền để đọc ngoại tuyến.
- Nhập và xuất thư viện lớn theo luồng.
- Cải thiện bảo vệ dữ liệu khi cập nhật ứng dụng.
- Bảo vệ khỏi việc xóa hàng loạt bài viết.
- Xem trước hoạt động dọn dẹp tự động.
- Biểu đồ sử dụng bộ nhớ bao gồm hình ảnh.
- Cải thiện sao lưu hằng ngày.

### Dịch

- Tối ưu hóa phát hiện ngôn ngữ bài viết.
- Cải thiện bộ nhớ đệm bản dịch.
- Tối ưu hóa việc sử dụng Google ML Kit.
- Hỗ trợ thêm một trình dịch trực tuyến.
- Duy trì khả năng dịch ngoại tuyến.

### Kích thước ứng dụng

- Tối ưu hóa mã bằng R8.
- Loại bỏ tài nguyên không sử dụng.
- Nén thư viện gốc.
- Hỗ trợ tệp cài đặt riêng cho ARM64, ARM32, x86 và x86_64.
- Giữ lại tệp cài đặt phổ dụng.

### Độ ổn định và chẩn đoán

- Mở rộng chẩn đoán kết nối mạng.
- Đo tốc độ khởi động ứng dụng và mở bài viết.
- Theo dõi mức sử dụng RAM và bộ nhớ đồ họa.
- Đo độ mượt của giao diện và hiệu ứng động.
- Thống kê riêng lưu lượng nguồn cấp dữ liệu, văn bản và hình ảnh.
- Kiểm thử tải với thư viện lớn.
- Xác minh việc di chuyển dữ liệu và khôi phục bản sao lưu.
- Kiểm thử tương thích tự động với Android 8 và Android 15.

## Xác minh APK

Vào ngày 1 tháng 1 năm 2027, không có công cụ nào trong số 68 công cụ đánh dấu tệp là độc hại (0/68).

- [VirusTotal – 0/68](https://www.virustotal.com/gui/file/11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91?nocache=1)
- APK: `RSSrd v1.1.1.apk` · 3.712.003 byte
- SHA-256: `11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91`


## Có gì mới

[Bản phát hành trên GitHub](https://github.com/ipbatman/RSSrd/releases) · [Báo cáo lỗi](https://github.com/ipbatman/RSSrd/issues) · [❤️ Hỗ trợ dự án](https://boosty.to/ipbatman/donate)
