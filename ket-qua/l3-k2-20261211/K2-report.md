# Rà K2 L3 · Derr → viewer1102 → PDManh23

Đã rà **52 hộp trên đúng sáu frame**, đối chiếu ảnh bảy camera mỗi frame và mặt bằng/mặt cắt LiDAR. Đã lưu **4 thay đổi**, giữ nguyên 48 hộp còn lại. K2 vẫn có **52 hộp**, không thêm/xóa hay sửa `occluded`. Có **10 nhóm ca chờ**, nên kết quả này chưa xác nhận hoàn tất K2 độc lập của người hoặc đạt QC.

Người thực hiện: trợ lý AI theo yêu cầu `PDManh23`, ngày 11/12/2026. Task local [41 / job 44](http://localhost:8080/tasks/41/jobs/44) là bản sao có ánh xạ ID; T và K1 trên Git giữ nguyên.

## Nguồn đã kiểm

- T: `ket-qua/snapshots/r1_L3_T.csv`, commit `d04375c7af744647b1c93920a5e32d1bb53549df`, **45 hộp**; SHA-256 `ec8fe498ae72ecaf088e7a977138768b2f198204aefb838154211c25610de125`.
- K1: `ket-qua/snapshots/r1_L3_K1.csv`, commit `15ad0ded2639be9f61f21098a76616f679263d37`, **52 hộp**; SHA-256 `0015df824f80910141c9aa440eaf5b1d3c6e145a9340c94fdd9cdfa2f61c7ecf`.
- Đã lấy main mới nhất (`69afb85be819c605ad00f35728c2118ec9c556b2`) trước khi chọn nguồn, không dùng bản K1 cũ. Lịch và quy tắc dùng `schedule.csv`, `guideline_v0.md` vòng 1.
- Bản K2 chuẩn hóa giữ ID K1, còn bản xuất trực tiếp dùng ID CVAT local; `id_map.csv` ánh xạ 52↔52. Không ghép ID của bản K2 cũ sang lượt này.

## Bốn hộp đã sửa

| Frame | ID K1 (ID CVAT) | Đã áp dụng | Căn cứ |
| --- | --- | --- | --- |
| s01f15 | 7645 (6438) | Yaw 90.7° → 270.7°, giữ vị trí/kích thước | Cam09 thấy đèn trước/lưới tản nhiệt của xe sau cảm biến, đầu hướng -y. Cùng tâm/yaw đã có ở T; E1 |
| s01f51 | 7662 (6455) | Car → Truck, giữ hình học | Van mui cao trên cam01/cam03, K1 h=2.215 m, w=2.159 m vượt khung Car 2.1 m theo R-T12-05; E4 |
| s01f51 | 7689 (6458) | Footprint 1.128×1.310 → 0.65×0.95 m; tâm xy=-9.30,-6.95 | Người đứng cạnh xe đạp, hộp cũ bao cả vùng xe. 219 điểm thân có x q05..95=-9.446..-9.130, y=-7.330..-6.596 m. Giữ z/h vì chân bị che; E3 |
| s03f27 | 7681 (6478) | Rộng 4.141 → 2.80 m, tâm x=-6.484 → -5.900 m | 278 điểm chiếu vào mặt sau thật và 64 điểm mặt bên xác nhận thân rộng khoảng 2.6 m. Hộp cũ gồm vùng nhà chờ; dịch tâm 0.584 m; E3/E7 |

Audit có **7 dòng**: 5 dòng đã áp dụng trên bốn hộp ở trên, 2 dòng E3 **chưa sửa** cho Pedestrian 7690/7691. Hai hộp này dài 1.883 m, vượt ngưỡng 1.035 m của lớp đang gán, nhưng tư thế người/xe chưa rõ nên chuyển phân xử trước khi thu hộp hoặc đổi lớp. Không hiểu bảy dòng là bảy hộp sai đã được người xác nhận.

## Sáu frame đã rà

| Frame | K1 | K2 | Kết quả chính |
| --- | ---: | ---: | --- |
| s01f15 | 7 | 7 | Sửa hướng Car, giữ Bus có cờ PCA mặt sau |
| s01f51 | 18 | 18 | Đổi lớp van, thu footprint người; giữ các vật bị che |
| s02f00 | 7 | 7 | Giữ Car có ảnh thật dù script gắn cờ nền/ít điểm |
| s02f52 | 8 | 8 | Giữ nhãn; không tự chấm E8 từ lan can |
| s03f27 | 3 | 3 | Sửa rộng/tâm Bus; dài/cao còn chờ xác nhận |
| s04f50 | 9 | 9 | Giữ nhãn; xe bạc xa ở ranh giới tâm 50 m chưa tính E5 |

Phân lớp K2: **40 Car, 3 Bus, 4 Pedestrian, 4 Cyclist, 1 Truck**.

## Cờ tự động và ca chưa chốt

`checks.py` gắn **11 cờ trên K1**, còn **9 cờ trên K2**. Giảm hai cờ kích thước không chứng minh đã hết lỗi. Một số ca quan trọng:

- Car 7663 (`6456`) chỉ có 3 điểm nhưng còn thấy xe bị hàng xe gần che trên camera: giữ, không xóa theo cờ ít điểm/PCA.
- Car 7692 (`6467`) có hình xe thật sau hàng cây. `R_DAY` và `GROUND_GHOST` dùng nền percentile ở cây, không chứng minh hộp ma hay cần dịch đáy.
- Yaw của Car 7659/7660/7668 chưa tách được đầu/đuôi: giữ nguyên; không sửa chỉ theo hướng làn.
- Người tại góc giao lộ cần xác nhận đi bộ hay đang ngồi lái. Không xóa hoặc thu hộp dựa riêng vào cờ kích thước khi lớp còn nghi vấn.
- Bus 7681 đã thu rộng theo điểm chiếu vào thân, nhưng dài/cao còn cần đo phần trước và mái. Cờ script hết ở hộp này không thay thế xác nhận đầy đủ.
- Không gán lỗi E8 hàng loạt khi chưa xác nhận ngưỡng 15–20%. Các vùng nghi thiếu vật có tâm chưa rõ trong/ngoài 50 m được ghi pending, chưa tính E5.

Chi tiết nằm trong `pending_K2.csv`, `flags_notes.csv`, `box_review.csv`, `frame_review.csv`. Ảnh camera và LiDAR chẩn đoán ở local; không đưa dữ liệu VF lên repo public.

## Kiểm chứng và bàn giao

- Trước khi lưu, so với sao lưu K1 và dừng nếu nhãn đã bị người khác chỉnh. Sau lưu, đọc lại 52 hộp: bốn hộp khớp phương án, 48 hộp khác giữ nguyên, đủ ID/frame/lớp/occluded.
- Snapshot xuất qua `scripts/export_snapshot.py`, chuẩn hóa ID và đối chiếu lại với bản xuất trực tiếp. Đủ sáu frame, 52 ID duy nhất, tọa độ hữu hạn, kích thước dương, tâm trong 50 m, cuboid thẳng đứng. T/K1 giữ nguyên SHA-256.
- Kiểm cấu trúc bằng `python -X utf8 -m labkit --checkpoint round-1`; đây là kiểm cấu trúc, không phải điểm chất lượng. Hash trong `manifest.sha256` dùng để kiểm byte tệp đã bàn giao.
- Đã cập nhật riêng audit L3 lượt 3 và `snapshots/r1_L3_K2.csv`; K1/audit K1 của viewer1102 giữ nguyên. K2 cũ giữ riêng để truy vết.

Tiếp theo, `PDManh23` đối chiếu trực tiếp các ca chờ với tác giả/nhóm/Coach. Khi đủ xác nhận mới khóa K2 và cập nhật lại các báo cáo/QC liên quan. Quyết định phiên hiện tại: **Hold**. Nhánh bàn giao: `Payjack123:l3-k2-pdmanh23-20261211`.
