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

Mẫu kiểm: 72 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 2 (2,8%) · lỗi nhẹ: 3 · ca mơ hồ chờ duyệt: 0

**Quyết định: ✓ Release** — lý do: 0 lỗi nặng, lỗi chính 2,8% ≤ 5%, không còn ca mơ hồ chờ.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| c01 | 8 | 276 | Đã lấy mẫu |
| c02 | 8 | 136 | Đã lấy mẫu |
| c03 | 8 | 225 | Đã lấy mẫu |
| c04 | 8 | 145 | Đã lấy mẫu |
| c05 | 8 | 154 | Đã lấy mẫu |
| c06 | 8 | 160 | Đã lấy mẫu |
| c07 | 4 | 5 | Đã lấy mẫu |
| c08 | 8 | 222 | Đã lấy mẫu |
| c09 | 8 | 193 | Đã lấy mẫu |
| c10 | 4 | 15 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `03214_c01_khanh.xml` · `1bfbacbde73384daf3b0d0683c4b4a1b4606d59d7fb5c06eb3447e827defbd74`
- `03214_c02_vietanh.xml` · `4c7efa97f3fbb02bf4353fd0b22361728bcfb42fad072ebf1671f62c864e05f9`
- `03214_c03_vietanh.xml` · `fdfb2b29f4199a9c2feb592d6ad6a4adcc75b22d229b7b53c70c0c21d06c3b41`
- `03214_c04_hoang.xml` · `be478df4b4834016c74599131bc329b5cb807befb115540823b137c6a5922f9f`
- `03214_c05_hoang.xml` · `9723fdcd7887395d6c14ffdac41e64c7ec710519c33137838d4018639f72b976`
- `03214_c06_khanh.xml` · `a29dd08388e867656987dbd9c598e4061c165b62ddd94abca73d0fa206980427`
- `03214_c07_quang.xml` · `b3503e5182b4a3fbafd3e01227d026b85919849b93c8ce0c68236485fee8732f`
- `03214_c08_khanh.xml` · `210ecb06a436f2cab0509ab137609054f8c97274c85ac66c8b421247210df31d`
- `03214_c09_hoang.xml` · `9240b4585fd56d8410ec30fa598c47804b738da33e4eef794b98cd83095c07fb`
- `03214_c09_team-gold.xml` · `ea56741ca5dbd2cda14b0944d6ebdd949fec265a8a420cab3c31dac55e6b0caf`
- `03214_c09_vietanh.xml` · `c667ae69c299d74f474a95bb5371898a36e69cabd7fbb578fd2d87ae249696b5`
- `03214_c10_quang.xml` · `9831071ded92a428fb7b12fc4ac21531100ab24aa67cb29374424ce131cb18d2`
- `qc2_sheet.csv` · `ab7c6011081a725723b768dd3a7fceec37ce18ef68543b337615ba9c4c9d3a6c`
