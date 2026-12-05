# Memo quyết định (5 dòng)

Nhóm: 03214 · Guideline: v1 · Ngày: 2026-12-05
Mẫu kiểm: 72 nhãn (≥ 60, phủ đủ 10/10 clip `c01`–`c10`) · lỗi nặng: 0 · lỗi chính: 2 (2,8%) · lỗi nhẹ: 3 · ca mơ hồ chờ duyệt: 0
Đồng thuận (overlap clip `c09`): F1 0,49 → 0,98, kappa `traffic_sign.group` 0,00 → 1,00, α -0,217 (CI [-0,352; -0,106]) → 1,000 (CI [1,000; 1,000]), ID switch/100 track-frame 0,00 → 0,00; so `team-gold` đạt F1 0,99 (15,0/15 điểm cho cả `hoang` và `vietanh`)
Quyết định: ✓ Release — lý do: 0 lỗi nặng, tỷ lệ lỗi chính 2/72 = 2,8% (≤ 5%), 0 ca mơ hồ chờ duyệt (cả 3/3 đề xuất `CR-01`, `CR-02`, `CR-03` đã được Coach duyệt và áp dụng ở Guideline v1).
Rủi ro còn lại: Dữ liệu lệch phân bố ánh sáng và bối cảnh theo `clip_metadata.csv` (8/10 clip ban ngày, chỉ 1/10 clip ban đêm `c08` và 1/10 clip chạng vạng `c03`; 10/10 đường đô thị, chưa có thời tiết xấu); 2 clip `c07`, `c10` mới có 5/20 frame trong XML v1 và 2 ca biên mở (`EC-03` đèn lóa ban đêm, `EC-04` hẻm tối không bó vỉa) cần tiếp tục giám sát ở dữ liệu mới.
