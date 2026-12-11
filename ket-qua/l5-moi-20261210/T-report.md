# Bàn giao bản T · L5 · 10/12/2026

**Task 39 / Job 42 · tác giả PDManh23 · bản T có trợ lý AI hỗ trợ theo yêu cầu của tác giả.**

Đã đọc/lưu nhãn qua API CVAT local và rà bằng ảnh camera gốc cùng các mặt cắt LiDAR, theo guideline v0. Không thực hiện thao tác trên giao diện trình duyệt trong phiên này. Chưa có lượt kiểm độc lập K1/K2.

## Kết quả đã lưu

| Frame CVAT | Frame | r0 | Bản T |
|---:|---|---:|---:|
| 0 | `s01f25` | 20 | 19 |
| 1 | `s01f28` | 16 | 13 |
| 2 | `s02f36` | 10 | 9 |
| 3 | `s03f14` | 15 | 14 |
| 4 | `s04f06` | 17 | 14 |
| 5 | `s05f22` | 15 | 15 |
| **Tổng** | | **93** | **84** |

- **40 hộp được sửa:** lớp, hướng đầu, đáy, tâm, kích thước hoặc che khuất; mỗi hộp tính một lần.
- **14 hộp bị bỏ:** các hộp trên cây, lan can, cọc tiêu, xe mang cảm biến hoặc hộp Car phủ nhóm người/xe hai bánh mà không có ô tô tương ứng.
- **5 vật được thêm:** Bus `#6341` ở `s01f25`; Cyclist `#6342` ở `s02f36`; Truck `#6343` ở `s03f14`; Bus `#6344` ở `s04f06`; Cyclist `#6345` ở `s05f22`.
- Bản T có **70 Car, 3 Truck, 2 Bus, 7 Cyclist, 2 Pedestrian**.

Các ca tiêu biểu: `s01f28 #6280` là xe tải thùng lửng, hộp Car cũ chỉ bao thùng và quay sai đầu; `s03f14 #6296` là van chở hàng; `s05f22 #6340` là người đội mũ trắng ngồi lái xe máy, không phải Car. Các chỉnh sửa và số trước/sau nằm trong `changes_T.csv`.

## Những phần chưa thể chốt

**Còn 8 nhóm ca trong `pending_T.csv`.** Đây là các ca cần kiểm tiếp hoặc phân xử, chưa phải lỗi đã được xác nhận đầy đủ:

- `s01f25`: hai người đi bộ và người lái xe máy trên cam08, sau khi bỏ hộp Car sai `#6266`; cần định vị các hộp riêng.
- `s01f28`: người/xe hai bánh ở vỉa hè trên cam07/cam08; ca `#6282` cần xác nhận lớp/tâm.
- `s02f36 #6293`: vật xa bị ô tô đỏ che, chưa chốt lớp hoặc có phải hộp ma.
- `s03f14 #6305`: vật sát ranh giới 50 m; rà thêm nhóm người/xe hai bánh ở ngã tư.
- `s05f22 #6336–#6339`: vật xa bị taxi che; `#6345` cần kiểm thêm hướng đầu.

Script hiện còn **11 cờ trên 8 hộp**. Tệp `flags_T.csv` giữ nguyên kết quả máy; `flags_T_notes.csv` ghi lý do kiểm tiếp. Riêng `s03f14 #6308` có 4 điểm trong hộp nhưng cam09 xác nhận người đứng sau bụi cây, nên giữ theo ngoại lệ camera của `R-T12-02`. Không tự xóa vật chỉ vì ít điểm hoặc có cờ.

## Bằng chứng và kiểm tra

- `r0_L5.csv`: bản ban đầu bất biến của task 39.
- `r1_L5_T.csv`: xuất trực tiếp sau khi lưu, 84 ID duy nhất, đúng sáu frame, tất cả tâm trong 50 m; lớp và hình học khớp toàn bộ bản sửa đã rà.
- `changes_T.csv`: 59 dòng thay đổi ở cấp hộp, gồm 40 sửa + 14 bỏ + 5 thêm; ghi rõ trợ lý AI thực hiện theo yêu cầu PDManh23.
- `receipt_T.json`: các ID đã sửa/bỏ/thêm và số hộp đọc lại từ CVAT.
- SHA-256 bản T: `8c9110f4cc6e267dbf5e132a42203c4f9db8d297fa108452a481d8ec00309733`.

Ảnh camera, hình chiếu và mặt cắt dùng để rà chỉ nằm trong `local/`, không đưa vào hồ sơ công khai. Chưa tính F1 hoặc precision/recall từ Gold.

## Chuyền lượt

K1 **quangts2531** kiểm trên task 39, đối chiếu bản T này và ghi audit bằng ID mới; sau đó K2 **rifujin123** kiểm tiếp. Snapshot K1/K2 và các kết quả v1/QC cũ chưa áp dụng cho phiên này. Lô tiếp tục **Hold** cho đến khi hoàn thành kiểm, xử lý ca mở và nghiệm thu lại.
