# L3 · K2 có trợ lý AI hỗ trợ · 11/12/2026

Đã rà sáu frame L3 của **Derr**, sau K1 **viewer1102**, và lưu bản K2 vào [task 41 / job 44](http://localhost:8080/tasks/41/jobs/44). **Giữ đủ 52 cuboid**, sửa 4 hộp; không thêm/xóa hộp hoặc đổi cờ che khuất. Đây là lượt rà của trợ lý AI theo yêu cầu `PDManh23`, chưa có chữ ký kiểm độc lập của người, còn **10 nhóm ca chờ**.

Xem [báo cáo K2](K2-report.md), [7 dòng audit](audit_log_K2.csv), [4 thay đổi](changes_K2.csv), [các ca chờ](pending_K2.csv), [đối chiếu 52 hộp](box_review.csv) và [nhật ký sáu frame](frame_review.csv).

| Tệp | Mục đích |
| --- | --- |
| `r1_L3_T_source.csv` | T 45 hộp của Derr từ commit `d04375c7af744647b1c93920a5e32d1bb53549df` |
| `r1_L3_K1_source.csv` | K1 52 hộp từ commit `15ad0ded2639be9f61f21098a76616f679263d37`; giữ nguyên byte |
| `K2_raw_local_ids.csv` | Xuất trực tiếp sau lưu từ CVAT, dùng ID local |
| `r1_L3_K2.csv`, `id_map.csv` | K2 chuẩn hóa về đúng ID K1 nguồn và ánh xạ 52 ID; bản chuẩn ở `../snapshots/r1_L3_K2.csv` |
| `audit_log_K2.csv` | Vòng 1, L3, lượt 3; 5 dòng đã áp dụng trên 4 hộp, 2 dòng E3 chưa sửa vì tư thế người chưa rõ |
| `flags_K1.csv`, `flags_K2.csv`, `flags_notes.csv` | Cờ script trước/sau và giải thích; cờ không tự chứng minh lỗi |
| `plan_K2.json`, `receipt_K2.json`, `summary_K2.json`, `task.json` | Phương án, biên nhận đọc lại và thông tin nguồn |
| `manifest.sha256` | SHA-256 của các CSV/JSON trong thư mục |
| `superseded_r1_L3_K2.csv` | K2 cũ để truy vết, chưa phải kết quả cho bản K1 mới |

Task 41 là bản sao local để thực hiện yêu cầu kiểm tiếp, kế thừa cách tạo bản sao đã được người dùng yêu cầu cho lượt trước. Nguồn T/K1 giữ nguyên; không tự đồng bộ về task của Derr hay viewer1102. Số task chỉ có nghĩa trên máy đang chạy CVAT. Tên đăng nhập, camera/BEV và BIN/PCD không đưa lên Git; chẩn đoán riêng nằm trong `local/l3-k2-20261211/`.

Theo lịch vòng 1: **Derr (T) → viewer1102 (K1) → PDManh23 (K2)**. Sau khi người kiểm trực tiếp xác nhận các ca chờ, cần khóa lại snapshot và cập nhật kiểm thử/QC liên quan trước khi chốt Release.
