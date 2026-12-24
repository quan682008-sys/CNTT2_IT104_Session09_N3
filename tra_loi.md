# N2 – Thẻ món Cơm cá kho tộ

## Số đo ở khung 390 px

Bốn dòng đầu dùng cỡ chữ Trung bình (16 px). Dòng cuối dùng cỡ chữ Lớn (20 px) sau khi tải lại trang.

| Đo trên thẻ “Cơm cá kho tộ” | Số đo |
| --- | ---: |
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | 27 px mỗi bên |
| Chiều cao tính đến viền | 176 px |
| Bề rộng tính đến viền khi chọn cỡ chữ Lớn | 400 px |

## Giải thích

1. Khi bỏ quy tắc `box-sizing`, thẻ rộng **367 px** ở cỡ chữ Trung bình vì `content-box` chỉ tính 320 px cho nội dung, sau đó cộng thêm đệm trái và phải (20 + 20 px) cùng viền trái và phải (6 + 1 px).
2. Khi chọn cỡ chữ Lớn, `1rem` bằng 20 px nên thẻ rộng `20rem` tương ứng **400 px**, vượt chiều rộng khung 390 px đúng 10 px.
