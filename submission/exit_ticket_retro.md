# Exit ticket và retro · Day 20

## Tự chấm (7 điểm)

### `@vanhvuuu2006-bit`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** F1 gộp (micro) trên overlap clip `c09` tăng từ **0,49** lên **0,98**; đồng thời `traffic_sign.group` tăng kappa từ **0,00** lên **1,00** và Krippendorff α từ **-0,217** (CI `[-0,352; -0,106]`) lên **1,000** (CI `[1,000; 1,000]`).
2. **Quy tắc hoặc ca biên khó xử lý nhất:** Quy tắc **R-LIGHT-01 / CR-03** (phân biệt đèn tín hiệu điều tiết chiều xe đang đi với đèn hông cột hoặc đèn phụ, minh họa tại `c09 f15`) và ca hộp đèn đếm ngược **EC-01 / CR-01** tại `c03 f01`.
3. **Quyết định của nhóm:** **⏸ Hold**. Trên mẫu kiểm **64 nhãn** (≥ 60, 8 nhãn/clip trên 8 clip video hợp lệ), có **0** lỗi nặng, **2** lỗi chính (**3,1%** ≤ 5%), **3** lỗi nhẹ, nhưng còn **2** ca mơ hồ chờ duyệt (`CR-01` ở `c03 f1` và `CR-02` ở `c08 f1`) nên chưa thể Release.

### `@hoanghamhok`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** F1 của hai lớp hình học `lane` và `road_curb` tăng từ **0,00** lên **1,00**, kéo F1 micro chung từ **0,49** lên **0,98**; riêng `traffic_light` tăng từ **0,48** lên **1,00** (giảm 96 FP ở v0 xuống 0 FP ở v1).
2. **Quy tắc hoặc ca biên khó xử lý nhất:** **R-LIGHT-01 / CR-01** (`c03 f01`, `c04 f15`) về hộp đèn đếm ngược gắn cạnh đèn tín hiệu chính và hiện tượng lóa sáng xanh ban đêm **EC-03** tại `c09 f01–f15`.
3. **Quyết định của nhóm:** **⏸ Hold**. Cỡ mẫu QC đạt **64 nhãn** với **0** lỗi nặng và **2** lỗi chính (**3,1%** ≤ 5%), đạt ngưỡng chất lượng nhưng bị chặn bởi **2** ca mơ hồ chờ Coach duyệt (`CR-01`, `CR-02`).

### `@Ngunhcho7654`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** Krippendorff α của `traffic_sign.group` chuyển từ mức không dùng được **-0,217** sang tin dùng **1,000**, và F1 micro tăng mạnh từ **0,49** lên **0,98** (khi so với `team-gold` cả hai annotator đều đạt F1 **0,99** → **15,0/15** điểm).
2. **Quy tắc hoặc ca biên khó xử lý nhất:** **R-TRK-02 / CR-02** (`c08 f01–f15`) khi có 4 biển cấm xếp sát nhau trên cùng một cột và biển bị che khuất một phần, dễ gây gộp nhầm box hoặc tạo track ngắn `< 3` frame (`QCV-24` tại `c08 f0`).
3. **Quyết định của nhóm:** **⏸ Hold**. Mẫu kiểm **64 nhãn** (0 lỗi nặng, 2 lỗi chính = **3,1%**, 3 lỗi nhẹ, 2 ca mơ hồ chờ duyệt); cần chờ phản hồi cho `CR-01` và `CR-02` trước khi chốt Release.

### `@quangkebg123`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** F1 gộp trên `c09` tăng gấp đôi từ **0,49** lên **0,98**; `traffic_sign.group` tăng kappa từ **0,00** lên **1,00** và `traffic_light` tăng F1 từ **0,48** lên **1,00** sau khi cập nhật Guideline v1.
2. **Quy tắc hoặc ca biên khó xử lý nhất:** **R-TRK-02** ở hẻm ban đêm không có vạch làn/bó vỉa rõ (**EC-04**, `c07 f01–f15`) và việc xuất đúng định dạng CVAT for video 1.1 để giữ nguyên track xuyên suốt 20 frame.
3. **Quyết định của nhóm:** **⏸ Hold** dựa trên báo cáo Gold với **64 nhãn** kiểm định (0 lỗi nặng, lỗi chính **2/64 = 3,1%** ≤ 5%, còn **2** ca mơ hồ chờ duyệt theo `CR-01` và `CR-02`).

## Retro nhóm (3 điểm)

1. **Bước muốn giữ lại:** Chạy `svmlab.iaa_video` ngay sau vòng v0 và họp rà soát từng bất đồng cụ thể trên overlap clip `c09` trước khi gán v1. Nhờ đối chiếu số liệu cụ thể (F1 `lane`/`road_curb` `0,00`, `traffic_light` `96 FP`, `traffic_sign.group` kappa `0,00`), nhóm sửa đúng điểm nghẽn và đẩy F1 micro lên `0,98` mà không có ID switch (`0,00 / 100 track-frame`).
2. **Bước mất thời gian hoặc bất đồng nhiều nhất:** Thống nhất phạm vi gán `traffic_light` và `traffic_sign` ở vòng v0 trên `c09` (tách từng bóng đèn con, đèn hông cột `f15`, và phân nhóm biển `prohibitory` vs `information`), cộng thêm khâu kiểm tra định dạng export CVAT khi hai clip `c07`, `c10` bị xuất nhầm sang *CVAT for images* thay vì *CVAT for video 1.1*.
3. **Thay đổi cho lần sau và người phụ trách:** Bổ sung bước kiểm tra tự động (`check_tracks` và kiểm định dạng XML video) ngay khi mỗi thành viên xuất xong clip đầu tiên trước khi gán tiếp các clip sau; `@Ngunhcho7654` (QA) phụ trách chạy kiểm tra đầu vào còn `@quangkebg123` (Data lead) phụ trách chốt checklist xuất CVAT for video 1.1 cho cả nhóm.
