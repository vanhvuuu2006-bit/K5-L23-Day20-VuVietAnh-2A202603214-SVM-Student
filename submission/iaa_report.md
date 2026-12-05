# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: 03214_c09_hoang.xml, 03214_c09_vietanh.xml
- Frame dùng: tất cả 20
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### hoang ↔ vietanh

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 20 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |
| lane | polyline | 0 | 0 | 19 | 0,00 | 0,00 | 0,00 | — | — |
| road_curb | polyline | 0 | 0 | 39 | 0,00 | 0,00 | 0,00 | — | — |
| traffic_light | rectangle | 53 | 96 | 17 | 0,36 | 0,76 | 0,48 | — | — |
| traffic_sign | rectangle | 37 | 43 | 14 | 0,46 | 0,73 | 0,56 | — | — |

F1 gộp (micro): **0,49**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 53 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 37 | 0,00 | cần sửa quy tắc (< 0,6) |

ID switch: **0** trên 110 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 53 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 37 | 2 | 62,2% | -0,217 | [-0,352; -0,106] | không dùng (< 0,667) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| hoang | 0 | 199 | — |
| vietanh | 0 | 249 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `03214_c09_hoang.xml` · `ebfb9cb7b1d88821d900f3837aa8b4fa354959a1ad0e5bab587e0c2c1a54906f`
- `03214_c09_vietanh.xml` · `5cf68b74757765c01db1d671be8b6e991191e6c54c82126e381f0bb9255141ca`

## IAA v1

- File: 03214_c09_hoang.xml, 03214_c09_vietanh.xml
- Frame dùng: tất cả 20
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### hoang ↔ vietanh

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 20 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |
| lane | polyline | 13 | 0 | 0 | 1,00 | 1,00 | 1,00 | 0,0 | 1,00 |
| road_curb | polyline | 39 | 0 | 0 | 1,00 | 1,00 | 1,00 | 0,0 | 1,00 |
| traffic_light | rectangle | 70 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |
| traffic_sign | rectangle | 46 | 3 | 5 | 0,94 | 0,90 | 0,92 | — | — |

F1 gộp (micro): **0,98**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 70 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 13 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 13 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 46 | 1,00 | tốt (≥ 0,8) |

ID switch: **0** trên 188 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 70 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 13 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.color | 13 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 46 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| hoang | 0 | 193 | — |
| vietanh | 0 | 191 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `03214_c09_hoang.xml` · `1aa939f4b3418c4ac495f02cf6c2d2e23a27f772d795e4fe380c5300bdc3843d`
- `03214_c09_vietanh.xml` · `29156840a282212a83f3f5ef8ec28a103c54c828cb2484fdd34825fdbc9c736f`

## Phân tích bất đồng

1. **Bỏ sót lớp `lane` và `road_curb` (`c09`, `f0–f19`):** Ở vòng v0, `hoang` gán đủ 2 track `road_curb` (39 track-frame) và 2 track `lane` (19 track-frame), còn `vietanh` chưa gán hai lớp này nên F1 v0 của cả `lane` và `road_curb` đều là `0,00`. Sau khi rà soát lại danh mục 5 lớp cốt lõi trước vòng v1, cả hai annotator đạt F1 `1,00` (lệch trung bình `0,0 px`).
2. **Gán thừa hộp đèn phụ và đèn không điều tiết chiều xe (`c09`, `f0–f19`, nổi bật tại `f15`):** Ở vòng v0, `vietanh` vẽ 9 track `traffic_light` (149 track-frame, tách bóng con và gán cả đèn không thuộc chiều lưu thông) so với 4 track của `hoang` (70 track-frame), tạo ra `96 FP` và F1 chỉ đạt `0,48`. Sau khi áp dụng **CR-03 (`R-LIGHT-01`)** ở Guideline v1, hai bản v1 khớp hoàn toàn (`70 TP`, `0 FP`, `0 FN`, F1 `1,00`).
3. **Thuộc tính `traffic_sign.group` và khung biên xuất hiện (`c09`, `f0–f19`, đặc biệt `f8` và `f12`):** Ở vòng v0, `vietanh` gán toàn bộ biển là `prohibitory` trong khi `hoang` phân tách biển chỉ dẫn `information` (track 10), làm `traffic_sign.group` chỉ đạt kappa `0,00` và Krippendorff α `-0,217` (62,2% thô). Sang v1, sau khi thống nhất thuộc tính `group`, kappa và α cùng tăng lên `1,000`; chỉ còn chênh 1 frame ở điểm kết thúc/bắt đầu của 2 biển cấm (track 9 tại `f8`, track 11 tại `f12`) và sai lệch box nhỏ nên F1 `traffic_sign` đạt `0,92`.


