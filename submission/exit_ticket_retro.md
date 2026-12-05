# Exit ticket và retro · Day 20

## Tự chấm (7 điểm)

### `@vanhvuuu2006-bit`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** F1 gộp (micro) trên overlap clip `c09` tăng từ **0,49** lên **0,98**; đồng thời `traffic_sign.group` tăng kappa từ **0,00** lên **1,00** và Krippendorff α từ **-0,217** (CI `[-0,352; -0,106]`) lên **1,000** (CI `[1,000; 1,000]`).
2. **Quy tắc hoặc ca biên khó xử lý nhất:** Quy tắc **R-LIGHT-01 / CR-03** (phân biệt đèn tín hiệu điều tiết chiều xe đang đi với đèn hông cột hoặc đèn phụ, minh họa tại `c09 f15`) và ca hộp đèn đếm ngược **EC-01 / CR-01** tại `c03 f01`.
3. **Quyết định của nhóm:** **✓ Release**. Trên mẫu kiểm **72 nhãn** (≥ 60, phủ đủ **10/10 clip** `c01`–`c10`), có **0** lỗi nặng, **2** lỗi chính (**2,8%** ≤ 5%), **3** lỗi nhẹ và **0** ca mơ hồ chờ duyệt sau khi cả **3/3** đề xuất (`CR-01`, `CR-02`, `CR-03`) được Coach duyệt.

### `@hoanghamhok`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** F1 của hai lớp hình học `lane` và `road_curb` tăng từ **0,00** lên **1,00**, kéo F1 micro chung từ **0,49** lên **0,98**; riêng `traffic_light` tăng từ **0,48** lên **1,00** (giảm 96 FP ở v0 xuống 0 FP ở v1).
2. **Quy tắc hoặc ca biên khó xử lý nhất:** **R-LIGHT-01 / CR-01** (`c03 f01`, `c04 f15`) về hộp đèn đếm ngược gắn cạnh đèn tín hiệu chính và hiện tượng lóa sáng xanh ban đêm **EC-03** tại `c09 f01–f15`.
3. **Quyết định của nhóm:** **✓ Release**. Cỡ mẫu QC đạt **72 nhãn** trên đủ **10/10 clip**, với **0** lỗi nặng, **2** lỗi chính (**2,8%** ≤ 5%), **3** lỗi nhẹ và **0** ca mơ hồ chờ duyệt vì `CR-01`, `CR-02`, `CR-03` đều đã được duyệt.

### `@Ngunhcho7654`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** Krippendorff α của `traffic_sign.group` chuyển từ mức không dùng được **-0,217** sang tin dùng **1,000**, và F1 micro tăng mạnh từ **0,49** lên **0,98** (khi so với `team-gold` cả hai annotator đều đạt F1 **0,99** → **15,0/15** điểm).
2. **Quy tắc hoặc ca biên khó xử lý nhất:** **R-TRK-02 / CR-02** (`c08 f01–f15`) khi có 4 biển cấm xếp sát nhau trên cùng một cột (`#3`–`#6`, 80 track-frame) và biển bị che khuất một phần, dễ gây gộp nhầm box hoặc phát sinh track ngắn `< 3` frame (`QCV-24` tại `c08 f0`, `R-TRK-04`).
3. **Quyết định của nhóm:** **✓ Release**. Mẫu kiểm **72 nhãn** phủ đủ **10/10 clip** (`c01`–`c10`), **0** lỗi nặng, **2** lỗi chính (**2,8%** ≤ 5%), **3** lỗi nhẹ và **0** ca mơ hồ chờ duyệt sau khi `CR-01` (`c03 f1`) và `CR-02` (`c08 f1–f15`) được Coach duyệt.

### `@quangkebg123`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** F1 gộp trên `c09` tăng gấp đôi từ **0,49** lên **0,98**; `traffic_sign.group` tăng kappa từ **0,00** lên **1,00** và `traffic_light` tăng F1 từ **0,48** lên **1,00** sau khi cập nhật Guideline v1.
2. **Quy tắc hoặc ca biên khó xử lý nhất:** **R-TRK-02** ở hẻm ban đêm không có vạch làn/bó vỉa rõ (**EC-04**, `c07 f01–f15`) và việc xuất đúng định dạng CVAT for video 1.1 kèm tên task khớp mã clip cho `c07`, `c10`.
3. **Quyết định của nhóm:** **✓ Release** dựa trên báo cáo Gold với **72 nhãn** kiểm định phủ đủ **10/10 clip** (**0** lỗi nặng, lỗi chính **2/72 = 2,8%** ≤ 5%, **0** ca mơ hồ chờ duyệt nhờ 3/3 CR đã được duyệt).

## Retro nhóm (3 điểm)

1. **Bước muốn giữ lại:** Chạy `svmlab.iaa_video` ngay sau vòng v0 và họp rà soát từng bất đồng cụ thể trên overlap clip `c09` trước khi gán v1. Nhờ đối chiếu số liệu cụ thể (F1 `lane`/`road_curb` `0,00`, `traffic_light` `96 FP`, `traffic_sign.group` kappa `0,00`), nhóm sửa đúng điểm nghẽn và đẩy F1 micro lên `0,98` mà không có ID switch (`0,00 / 100 track-frame`).
2. **Bước mất thời gian hoặc bất đồng nhiều nhất:** Thống nhất phạm vi gán `traffic_light` và `traffic_sign` ở vòng v0 trên `c09` (tách từng bóng đèn con, đèn hông cột `f15`, và phân nhóm biển `prohibitory` vs `information`), cộng thêm khâu xử lý lại định dạng export CVAT và tên task cho hai clip `c07`, `c10` từ *CVAT for images* sang *CVAT for video 1.1* để chạy kiểm phủ QC tự động.
3. **Thay đổi cho lần sau và người phụ trách:** Bổ sung bước kiểm tra tự động (`check_tracks`, `scrub` và kiểm định dạng XML video + tên task) ngay khi mỗi thành viên xuất xong clip đầu tiên trước khi gán tiếp các clip sau; `@Ngunhcho7654` (QA) phụ trách chạy kiểm tra đầu vào còn `@quangkebg123` (Data lead) phụ trách chốt checklist xuất CVAT for video 1.1 cho cả nhóm.
