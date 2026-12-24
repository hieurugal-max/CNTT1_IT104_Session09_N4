# Trả lời bài S09-N4

## Kích thước ba thẻ số liệu

| Kích thước màn hình | Thẻ | Chiều rộng | Chiều cao |
|---|---|---:|---:|
| 390 px | Thẻ 1 | 171 px | 109.2 px |
| 390 px | Thẻ 2 | 171 px | 109.2 px |
| 390 px | Thẻ 3 | 358 px | 86.8 px |
| 1280 px | Thẻ 1 | 405.3 px | 86.8 px |
| 1280 px | Thẻ 2 | 405.3 px | 86.8 px |
| 1280 px | Thẻ 3 | 405.3 px | 86.8 px |

## Giải thích

`.stats` dùng `display: flex`, `flex-wrap: wrap` và `gap: 1rem` để các thẻ nằm cùng hàng khi đủ chỗ và tự xuống dòng khi không đủ chỗ.

Mỗi `.stat-card` dùng `flex: 1 1 10rem`, nghĩa là thẻ có kích thước cơ sở 10rem và được phép co giãn, đồng thời nhận phần không gian còn thừa. Vì vậy các thẻ trong cùng một hàng có chiều rộng bằng nhau.

Các thẻ cùng hàng cao bằng nhau vì Flexbox mặc định dùng `align-items: stretch` trên trục ngang. Thẻ sẽ tự kéo cao bằng thẻ cao nhất trong cùng hàng, không cần đặt `height`.

`.ticket-box` dùng `flex-direction: column` và `justify-content: space-between` để tiêu đề nằm trên cùng, nút nằm dưới cùng. `align-items: flex-start` giữ nút chỉ rộng theo nội dung.
