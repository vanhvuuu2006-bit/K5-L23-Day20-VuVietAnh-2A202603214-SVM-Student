# Báo cáo đồng thuận (IAA)

- File: 03214_c09_hoang.xml, 03214_c09_vietanh.xml
- Frame dùng: tất cả 20
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## hoang ↔ vietanh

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

## Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 70 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 13 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.color | 13 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 46 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| hoang | 0 | 193 | — |
| vietanh | 0 | 191 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.
