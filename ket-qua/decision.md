# Quyết định nghiệm thu QC 5 · Nhóm T12

- **Đầu mối QC 5:** `PDManh23`
- **Bộ snapshot khóa (v1):** `ket-qua/snapshots/r2_L1_K2.csv` .. `r2_L5_K2.csv`
- **Mốc commit / seed lấy mẫu:** `f36c946-v1-locked` / seed `2412`
- **Guideline áp dụng:** `guideline_v1.md`
- **Quyết định bộ đang làm lại:** **Hold** — K1 L4 mới ngày 10/12/2026 còn 8 nhóm ca chờ và chưa có K2 độc lập.

Đã thay bản K1 L4 bằng kết quả có trợ lý AI hỗ trợ trên task 40 / job 43, còn 86 hộp; xem [báo cáo](l4-k1-20261210/K1-report.md). Các số liệu và chữ ký ở mục 1–3 dưới đây thuộc lần khóa v1 cũ, khi đó quyết định là Release; chưa xác nhận cho phiên L4 mới. Cần phân xử, kiểm K2 và nghiệm thu lại trước khi chốt bộ đang làm lại.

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
