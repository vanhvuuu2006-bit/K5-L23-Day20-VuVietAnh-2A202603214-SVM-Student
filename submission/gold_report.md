# So với team-gold và quyết định

Team-gold: `03214_c09_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| 03214_c09_hoang | 0,99 | 15,0 | 0 | 0,00 |
| 03214_c09_vietanh | 0,99 | 15,0 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| 03214_c09_hoang | drivable | 20 | 0 | 0 | 1,00 |
| 03214_c09_hoang | lane | 13 | 0 | 0 | 1,00 |
| 03214_c09_hoang | road_curb | 39 | 0 | 0 | 1,00 |
| 03214_c09_hoang | traffic_light | 70 | 0 | 0 | 1,00 |
| 03214_c09_hoang | traffic_sign | 50 | 1 | 1 | 0,98 |
| 03214_c09_vietanh | drivable | 20 | 0 | 0 | 1,00 |
| 03214_c09_vietanh | lane | 13 | 0 | 0 | 1,00 |
| 03214_c09_vietanh | road_curb | 39 | 0 | 0 | 1,00 |
| 03214_c09_vietanh | traffic_light | 70 | 0 | 0 | 1,00 |
| 03214_c09_vietanh | traffic_sign | 48 | 1 | 3 | 0,96 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| 03214_c09_hoang | traffic_light.color | 70 | — |
| 03214_c09_hoang | lane.style | 13 | — |
| 03214_c09_hoang | lane.color | 13 | — |
| 03214_c09_hoang | traffic_sign.group | 50 | 1,00 |
| 03214_c09_vietanh | traffic_light.color | 70 | — |
| 03214_c09_vietanh | lane.style | 13 | — |
| 03214_c09_vietanh | lane.color | 13 | — |
| 03214_c09_vietanh | traffic_sign.group | 48 | 1,00 |

## Phiếu QC 2

Mẫu kiểm: 64 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 2 (3,1%) · lỗi nhẹ: 3 · ca mơ hồ chờ duyệt: 2

**Quyết định: ⏸ Hold** — lý do: còn 2 ca mơ hồ chưa được duyệt.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| c01 | 8 | 276 | Đã lấy mẫu |
| c02 | 8 | 136 | Đã lấy mẫu |
| c03 | 8 | 225 | Đã lấy mẫu |
| c04 | 8 | 145 | Đã lấy mẫu |
| c05 | 8 | 154 | Đã lấy mẫu |
| c06 | 8 | 160 | Đã lấy mẫu |
| c08 | 8 | 222 | Đã lấy mẫu |
| c09 | 8 | 193 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `03214_c01_khanh.xml` · `1bfbacbde73384daf3b0d0683c4b4a1b4606d59d7fb5c06eb3447e827defbd74`
- `03214_c02_vietanh.xml` · `d819772396dbdb32f48911e5b3e868983d3b478ee23dfbc12a319d74a700d61f`
- `03214_c03_vietanh.xml` · `1d7b7dbf0c9a9b67fed1433cb9bf789a5931c2030c35d88f5fe3767e83e3167e`
- `03214_c04_hoang.xml` · `285f59ef33aa05efb664c553b295c65c0f5250941063d28247f8e939ada96f63`
- `03214_c05_hoang.xml` · `8a55fadb479fca02206ca81a608ad7d76e9afe6f64f4b0c98922a3729a23af19`
- `03214_c06_khanh.xml` · `a29dd08388e867656987dbd9c598e4061c165b62ddd94abca73d0fa206980427`
- `03214_c08_khanh.xml` · `210ecb06a436f2cab0509ab137609054f8c97274c85ac66c8b421247210df31d`
- `03214_c09_hoang.xml` · `1aa939f4b3418c4ac495f02cf6c2d2e23a27f772d795e4fe380c5300bdc3843d`
- `03214_c09_team-gold.xml` · `ea56741ca5dbd2cda14b0944d6ebdd949fec265a8a420cab3c31dac55e6b0caf`
- `03214_c09_vietanh.xml` · `29156840a282212a83f3f5ef8ec28a103c54c828cb2484fdd34825fdbc9c736f`
- `qc2_sheet.csv` · `792958a91396f8bf273aecbcf3b68e1776ddea43c0476a1d8352c927eb782a02`
