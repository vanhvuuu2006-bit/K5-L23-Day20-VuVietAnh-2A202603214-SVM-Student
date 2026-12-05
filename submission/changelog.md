# Changelog guideline v0 → v1

Mỗi dòng trỏ tới một đề xuất (CR) đã được Coach duyệt trong `submission/cr_form.csv` (3/3 đề xuất đã gửi đều được duyệt: `CR-01`, `CR-02`, `CR-03`).

| Rule ID | Thay đổi (thêm / sửa / bỏ) | CR | Lý do (có số liệu) |
|---|---|---|---|
| R-LIGHT-01 | sửa | CR-01 | Tại `c03 f01` (tương tự `c01 f15`, `c04 f15`), hộp đèn đếm ngược đi kèm đèn tín hiệu dễ bị gộp hoặc gán nhầm thành `traffic_light`; quy định chỉ gán box `traffic_light` cho đèn tín hiệu chính và bỏ qua hộp đếm ngược tách biệt, giải tỏa 1 ca mơ hồ QC (`QC-018` tại `c03 f1`) và giữ 0 lỗi gán thừa hộp đếm ngược trên 72 nhãn kiểm mẫu. |
| R-TRK-02 | sửa | CR-02 | Tại `c08 f01–f15` (và biển bị che tại `c10 f15`), có cụm 4 biển cấm xếp dọc sát nhau trên cùng một cột (4 track `#3`–`#6` trong `03214_c08_khanh.xml`, 80 track-frame); quy định gán tách riêng từng box `traffic_sign` và bật `occluded=1` khi bị che thay vì gộp 1 box cụm, giải tỏa 1 ca mơ hồ QC (`QC-050` tại `c08 f1`). |
| R-LIGHT-01 | sửa | CR-03 | Trên overlap clip `c09` (`f0–f19`, nổi bật tại `f15`), có 1 đèn đỏ nhỏ gắn bên hông cột bên trái không điều tiết chiều lưu thông của xe camera; bổ sung quy tắc chỉ gán `traffic_light` điều tiết chiều lưu thông được quan sát, giúp F1 lớp `traffic_light` trên `c09` tăng từ `0,48` (`96 FP` ở v0) lên `1,00` (`70 TP`, `0 FP`, `0 FN` ở v1). |
