# L5 làm mới từ đầu · 10/12/2026

Trạng thái: **đã lưu bản T do trợ lý AI kiểm/sửa theo yêu cầu PDManh23; chờ K1 và phân xử các ca còn mở**. Xem [báo cáo vòng T](T-report.md).

- Tác giả: `PDManh23`.
- Vòng 1: `PDManh23 → quangts2531 → rifujin123`.
- Vòng 2: `PDManh23 → rifujin123 → quangts2531`.
- Task mới: [39 · DAY24-T12-L5-LAM-LAI-T](http://localhost:8080/tasks/39).
- Job: [42 · mở màn hình gán nhãn](http://localhost:8080/tasks/39/jobs/42).
- Danh sách lấy từ dòng L5 của `ket-qua/schedule.csv`, đã được tác giả yêu cầu dùng lại trong phiên này.

## Bộ dữ liệu đã kiểm tra

CVAT sắp frame theo tên; thứ tự hiển thị khác thứ tự trong lịch nhưng cùng sáu frame.

| Frame trên CVAT | Mã frame | Pre-label | Ảnh camera |
|---:|---|---:|---:|
| 0 | `s01f25` | 20 | 7 |
| 1 | `s01f28` | 16 | 7 |
| 2 | `s02f36` | 10 | 7 |
| 3 | `s03f14` | 15 | 7 |
| 4 | `s04f06` | 17 | 7 |
| 5 | `s05f22` | 15 | 7 |
| **Tổng** | **6 frame** | **93** | **42** |

Đã chạy lại PointPillars trên BIN gốc của sáu frame bằng cấu hình L5 có sẵn trên máy: ngưỡng score `0.5`, `passes=4`, `ground_mode=fixed`, phạm vi `50 m`. Cấu hình đầy đủ nằm trong `pointpillars_config.json`. Chưa xác nhận cấu hình này là cấu hình chung cuối cùng của nhóm.

Task có đủ năm lớp `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`. Pre-label lần này gồm 82 `Car`, 10 `Cyclist`, 1 `Pedestrian`; tác giả phải quét tìm vật bị bỏ sót, bao gồm `Truck` và `Bus`.

`r0_L5.csv` trong thư mục này được xuất trực tiếp từ task 39 trước khi sửa. Đã đối chiếu đủ 93 hộp với dự đoán mới: lớp, hình học và che khuất khớp; ID là ID mới do CVAT cấp. Không có track hoặc tag.

- SHA-256 `r0_L5.csv`: `85bc125c6bd2be8198812b1a6d82e39457bc6250aaca8f2ead00855aa3db213d`.
- SHA-256 `pointpillars_config.json`: `9e44dfd7b6ba50426a3a4fcbd086a20c8ee480e55149171ab5322a406fa1805a`.
- Thông tin task và các phép kiểm: `task.json`.

## Kết quả vòng T

Đã rà ảnh bảy camera và LiDAR của sáu frame, sửa 40 hộp, bỏ 14 hộp sai và thêm 5 vật. Task 39 hiện có **84 cuboid**. Snapshot `r1_L5_T.csv` đã được xuất lại và đối chiếu với đúng bộ sửa đã lưu trên CVAT; một bản cũng đã được cập nhật ở `ket-qua/snapshots/r1_L5_T.csv`, có sao lưu bản T trước trong `local/`.

Đây là bản tác giả có trợ lý AI hỗ trợ, chưa có xác nhận độc lập của K1/K2. Còn **8 nhóm ca chờ phân xử**, bao gồm vật chưa có hộp và vật bị che. Script còn **11 cờ trên 8 hộp**; xem `pending_T.csv` và `flags_T_notes.csv`.

## Lượt tiếp theo: K1 → K2

### Lấy hồ sơ qua Git

Bộ bàn giao L5 nằm trên nhánh `2A202603079` của [fork tác giả Payjack123](https://github.com/Payjack123/K5-L2-DAY24-T12-CuboidChain/tree/2A202603079), dùng để mở PR về fork nhóm `rifujin123`. Người kiểm có thể xem trên GitHub hoặc lấy bản này bằng:

```powershell
git fetch https://github.com/Payjack123/K5-L2-DAY24-T12-CuboidChain.git 2A202603079
git switch -c review-L5-PDManh23 FETCH_HEAD
```

Đọc `T-report.md`, `changes_T.csv`, `pending_T.csv` và đối chiếu `ket-qua/snapshots/r1_L5_T.csv` (84 hộp). Các tệp này là hồ sơ bàn giao; dữ liệu LiDAR và camera vẫn nằm trên máy tác giả. Theo [RULES.md](../../RULES.md), K1/K2 kiểm trên CVAT của máy tác giả. Địa chỉ `localhost` trên máy người khác trỏ đến máy người đó; push Git không chuyển task CVAT sang máy khác.

### Kiểm nhãn trên CVAT

1. `quangts2531` mở job 42, đọc `T-report.md`, `changes_T.csv`, `pending_T.csv` và đối chiếu với snapshot T mới.
2. K1 kiểm độc lập sáu frame, xử lý hoặc chuyển phân xử các ca còn mở, sửa nhãn và xuất `r1_L5_K1.csv`; ghi audit theo ID của snapshot T mới.
3. `rifujin123` kiểm tiếp vai K2, xuất `r1_L5_K2.csv` và ghi audit. Chỉ sau các lượt thực tế mới cập nhật báo cáo và làm vòng 2.

Giữ nguyên r0 của phiên này. Các snapshot K1/K2, audit, báo cáo, QC và kết luận của phiên trước chưa chứng minh chất lượng của task 39. Quyết định lô hiện là Hold trong khi còn ca mở và chưa nghiệm thu lại.
