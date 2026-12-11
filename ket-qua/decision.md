# Quyết định nghiệm thu QC 5 · Nhóm T12

**Trạng thái hiện tại: Hold.** Ngày 10/12/2026, L5 bắt đầu lại từ pre-label trên task 39, job 42, đúng sáu frame trong lịch. Đã lưu bản T có trợ lý AI hỗ trợ với 84 hộp; còn 8 nhóm ca chờ phân xử và chưa có kiểm độc lập K1/K2. Cần hoàn thành các lượt kiểm, vòng 2 và nghiệm thu trên bộ v1 mới. Các số liệu và quyết định Release bên dưới thuộc hồ sơ trước, chưa áp dụng cho phiên L5 mới. Xem [báo cáo T mới](l5-moi-20261210/T-report.md).

## Hồ sơ quyết định trước khi L5 bắt đầu lại

- **Đầu mối QC 5:** `PDManh23`
- **Bộ snapshot khóa (v1):** `ket-qua/snapshots/r2_L1_K2.csv` .. `r2_L5_K2.csv`
- **Mốc commit / seed lấy mẫu:** `f36c946-v1-locked` / seed `2412`
- **Guideline áp dụng:** `guideline_v1.md`
- **Quyết định lô:** **Release**

## 1. Tổng hợp mẫu cuboid (`qc5.csv`)

| Chỉ số | Giá trị |
| --- | ---: |
| Số cuboid duy nhất đã kiểm | 60 |
| Phân bổ theo phần việc | L1: 14, L2: 11, L3: 10, L4: 13, L5: 12 |
| Lỗi nặng (`nang`) | 0 |
| Lỗi chính (`chinh`) | 0 (0.00%, khoảng tin cậy Wilson 95%: 0.0%–6.0%) |
| Lỗi nhẹ (`nhe`) | 0 |
| Ca chờ phân xử (`ambiguous_pending=yes`) | 0 |

## 2. Tổng hợp quét frame tìm thiếu vật (`qc5-frames.csv`)

| Chỉ số | Giá trị |
| --- | ---: |
| Số frame đã quét / danh sách chốt | 5 / 5 |
| Số frame có E5 đã xác minh | 0 / 5 |
| Phát hiện E5 nặng (≤ 30 m) | 0 |
| Phát hiện E5 chính (> 30–50 m) | 0 |
| Phát hiện chờ phân xử | 0 |

## 3. Căn cứ quyết định & hành động tiếp theo

- **Căn cứ:** Đủ hạn ngạch mẫu và lượt quét frame, không có lỗi nặng hoặc ca chờ, lỗi chính ≤ 5%.
- **Người ký xác nhận:** `PDManh23` (QA Lead · Nhóm T12)
