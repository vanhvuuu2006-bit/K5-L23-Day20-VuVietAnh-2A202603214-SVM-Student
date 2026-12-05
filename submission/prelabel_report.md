# Báo cáo pre-label

- Model: YOLOv8
- Pre-label: 03214_c04_model.xml (8 track)
- Đã sửa: 03214_c04_review.xml (8 track)
- Đã review: 8/8 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 1 (12%) | 7 (88%) | 0 (0%) | 0 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

Không có (0 track missed trên phạm vi 5 lớp cốt lõi ở `c04 f0–f19`).

### Giải thích & Nhận xét
- **Về Missed (0 track):** Trong clip `c04` (`f0–f19`), bản pre-label đã phát hiện đủ 8/8 đối tượng thuộc 5 lớp cốt lõi (`drivable`, `road_curb`, `lane`, `traffic_light`, `traffic_sign`) nên nhóm không phải vẽ thêm track mới. Một số phần tử khác xuất hiện trong cảnh như vạch qua đường (`crosswalk` ở `c04 f14–f19`) nằm ngoài 5 lớp cốt lõi của Guideline v0, còn hộp đèn đếm ngược (`c04 f0–f19`) đang được ghi nhận vào ca chưa rõ (`edge_cases.csv`) nên không tính là missed.
- **Về tỷ lệ Edit cao (7/8 track = 88%):** Dù không bỏ sót track, bản pre-label bị lệch hình học ở 6/8 track (`road_curb` #1–#2, `lane` #3, `traffic_light` #4, `traffic_sign` #6–#7) và sai cả hình lẫn thuộc tính ở `traffic_light` #5. Chỉ 1/8 track (`drivable` #0, 12%) đạt `accept`. Do đó, nhóm cần kiểm tra kỹ từng track và chỉnh hình/thuộc tính ở Round 1, không giữ nguyên nhãn pre-label.

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| accept | 0 | 0 | drivable | — | - |
| edit | 1 | 1 | road_curb | hình |Bị lệch 1 chút|
| edit | 2 | 2 | road_curb | hình |Bị lệch 1 chút|
| edit | 3 | 3 | lane | hình |Bị lệch 1 chút|
| edit | 4 | 4 | traffic_light | hình |Bị lệch 1 chút|
| edit | 5 | 5 | traffic_light | hình, thuộc tính |Bị lệch 1 chút và sai màu đèn nhịp đầu tiên|
| edit | 6 | 6 | traffic_sign | hình |Bị lệch 1 chút|
| edit | 7 | 7 | traffic_sign | hình |Bị lệch 1 chút|
