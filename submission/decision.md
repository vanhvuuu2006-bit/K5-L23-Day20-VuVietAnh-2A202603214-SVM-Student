# Memo quyết định (5 dòng)

Nhóm: 03214 · Guideline: v1 · Ngày: 2026-12-05
Mẫu kiểm: 64 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 2 (3,1%) · lỗi nhẹ: 3 · ca mơ hồ chờ duyệt: 2
Đồng thuận (overlap clip c09): F1 0,49 → 0,98, kappa `traffic_sign.group` 0,00 → 1,00, α -0,217 (CI [-0,352; -0,106]) → 1,000 (CI [1,000; 1,000]), ID switch/100 track-frame 0,00 → 0,00
Quyết định: ⏸ Hold — lý do: 0 lỗi nặng, tỷ lệ lỗi chính 2/64 = 3,1% (≤ 5%), nhưng còn 2 ca mơ hồ đang chờ duyệt quy tắc (`CR-01` tại `c03 f1` và `CR-02` tại `c08 f1`).
Rủi ro còn lại: Dữ liệu lệch phân bố ánh sáng và bối cảnh theo `clip_metadata.csv` (8/10 clip ban ngày, chỉ 1/10 clip ban đêm `c08` và 1/10 clip chạng vạng `c03`; 10/10 đường đô thị, chưa có thời tiết xấu); 2 clip `c07` và `c10` đang ở định dạng CVAT for images cần xuất lại CVAT for video 1.1 để kiểm phủ QC tự động.
