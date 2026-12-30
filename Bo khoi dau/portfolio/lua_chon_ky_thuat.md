# Lựa chọn kỹ thuật và lý do

## 1. Cách dựng lưới dự án

Mình dùng Flexbox với `flex-basis` theo phần trăm trừ khoảng `gap`: thẻ dự án chiếm 100% ở điện thoại, gần một nửa ở 768 px, và một phần tư ở 1024 px trở lên. Cách khác là đặt `width` cố định bằng pixel, nhưng cách đó dễ tạo khoảng trống hoặc tràn khung khi nội dung vùng chứa thay đổi. Lý do: phần trăm cộng hệ số `flex: 1` giúp các thẻ cùng hàng luôn bằng nhau và lấp kín hàng; cách này kiểm được qua script ở 390, 768, 1024 và 1280 px.

## 2. Cách đặt điểm ngắt và thứ tự viết

Mình viết quy tắc gốc theo bố cục điện thoại trước, sau đó chỉ thay bố cục cần thiết trong hai khối `@media (min-width: 768px)` và `@media (min-width: 1024px)`. Cách khác là viết riêng một bộ CSS cho từng tên thiết bị, nhưng cách đó lặp lại nhiều và không theo sát điều kiện khung nhìn thực tế. Lý do: thứ tự 768 px và 1024 px theo đúng bản giao, nên các thẻ chuyển 2, 3, 4, 6 cột và menu, ảnh, phần liên hệ thay đổi theo đúng từng mức. Mình kiểm bằng script ở 390, 768, 1024 và 1280 px.

## 3. Cách căn giữa vùng nội dung

Mình dùng `.container` với `max-width: 1152px`, `margin: 0 auto` và đệm 16 px; từ 768 px đệm tăng lên 32 px, còn `img` dùng `max-width: 100%` và `height: auto`. Cách khác là căn bằng giá trị trừ đệm hoặc đặt bề rộng 100vw, nhưng dễ làm sai mép bên hoặc tạo thanh cuộn ngang. Lý do: container giữ phần nội dung thẳng hàng, trong khi nền mỗi vùng vẫn trải hết màn hình. Mình đã kiểm bề rộng đo được là 358 px ở 390 px, 704 px ở 768 px, 960 px ở 1024 px và 1088 px ở 1280 px.
