# POP Restaurant

Lab web PHP về **insecure deserialization** (PHP Object Injection): đăng ký, đăng nhập rồi đặt món. Dữ liệu đơn hàng được đưa vào `unserialize()`.

## Chạy

```bash
bash build_docker.sh
```

Mở http://localhost:1337. Container tự xoá khi dừng (`--rm`).

Mục tiêu: dựng POP chain để đọc flag. File flag nằm ở thư mục `/` và có tên ngẫu nhiên.

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `challenge/order.php` | Nhận đơn hàng, điểm có lỗ hổng |
| `challenge/Models/` | Các class món ăn và SQLite |
| `challenge/Helpers/` | Kiểm tra đăng nhập, `ArrayHelpers` |

> Ứng dụng cố ý có lỗ hổng. Chỉ chạy trong môi trường lab.
