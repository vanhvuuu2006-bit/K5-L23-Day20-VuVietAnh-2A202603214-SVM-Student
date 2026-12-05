# Changelog guideline v0 → v1

Mỗi dòng trỏ tới một đề xuất (CR) đã được duyệt. Các đề xuất `CR-01` và `CR-02` hiện giữ nguyên trạng thái `chờ duyệt` trong `submission/cr_form.csv` và tiếp tục áp dụng quy tắc hiện hành từ v0.

| Rule ID | Thay đổi (thêm / sửa / bỏ) | CR | Lý do (có số liệu) |
|---|---|---|---|
| R-LIGHT-01 | sửa | CR-03 | Trên overlap clip `c09` (tại `f15`), có 1 đèn đỏ nhỏ gắn bên hông cột bên trái không điều tiết chiều lưu thông của xe camera; bổ sung quy tắc chỉ gán `traffic_light` điều tiết chiều lưu thông được quan sát để tránh gán thừa và thống nhất giữa các annotator (0/4 track `traffic_light` bị phải sửa lại trên `03214_c09_hoang.xml`, 0 clip riêng bị ảnh hưởng). |
