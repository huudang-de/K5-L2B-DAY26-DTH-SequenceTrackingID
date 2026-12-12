# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | STT 3 ↔ STT 4 | 15 | Car/Van (x=27.31, y=3.72 m, tâm STT 3) | STT 4 xác nhận xe là Van. Tệp STT 3 đã được sửa từ Car thành Van theo quyết định #2. | Đã sửa trong `nop_bai/p1/3.json` |
| P1 | STT 3 ↔ STT 4 | 15 | Pedestrian (x=24.44, y=8.85 m, tâm STT 3) | Lệch kích thước: L 0.90/0.55 m (63.5%) · Lệch hướng 90.0° | Chờ xác nhận CVAT |
| P1 | STT 3 ↔ STT 4 | 15 | Pedestrian (x=31.12, y=-4.94 m, tâm STT 3) | Lệch kích thước: L 0.98/0.72 m (35.4%), H 1.75/1.43 m (22.6%) | Chờ xác nhận CVAT |
| P1 | STT 3 ↔ STT 4 | 15 | Pedestrian (x=23.38, y=-8.81 m, tâm STT 3) | Lệch kích thước: L 1.12/0.64 m (75.0%), W 0.64/0.88 m (37.8%) · Lệch hướng 51.6° | Chờ xác nhận CVAT |
| P1 | STT 3 ↔ STT 4 | 15 | Pedestrian (x=24.47, y=8.30 m, tâm STT 3) | Lệch kích thước: W 0.54/0.43 m (25.2%) · Lệch hướng 90.0° | Chờ xác nhận CVAT |
| P1 | STT 3 ↔ STT 4 | 15 | Pedestrian (x=31.12, y=-4.22 m, tâm STT 3) | Lệch kích thước: L 0.96/0.72 m (32.9%) | Chờ xác nhận CVAT |
| P1 | STT 3 ↔ STT 4 | 15 | Pedestrian (x=30.96, y=-3.49 m, tâm STT 3) | Lệch kích thước: L 1.10/0.69 m (59.0%) | Chờ xác nhận CVAT |
| P1 | STT 3 ↔ STT 4 | 15 | Car (x=31.07, y=6.74 m, tâm STT 3) | Lệch kích thước: L 3.00/3.80 m (26.8%), W 1.44/1.78 m (23.2%) | Chờ xác nhận CVAT |
| P1 | STT 3 ↔ STT 4 | 15 | Car (x=15.57, y=6.26 m) | Chỉ STT 3 có box khớp ở vị trí này theo phép ghép tâm. STT 4 báo không thấy vật mang nhãn này trên camera RGB. | Đã bỏ box trong task29.v2.zip |
| P1 | STT 3 ↔ STT 4 | 15 | Cyclist (x=13.97, y=4.05 m) | Chỉ STT 3 có box khớp ở vị trí này theo phép ghép tâm. STT 4 báo không thấy vật mang nhãn này trên camera RGB. | Đã bỏ box trong task29.v2.zip |
| P1 | STT 3 ↔ STT 4 | 15 | Pedestrian (x=16.07, y=-8.06 m) | Chỉ STT 3 có box khớp ở vị trí này theo phép ghép tâm. Ứng viên đối chiếu với nhóm người STT 4 báo không thấy trên camera RGB. | Đã bỏ box trong task29.v2.zip |
| P1 | STT 3 ↔ STT 4 | 15 | Pedestrian (x=16.51, y=-5.73 m) | Chỉ STT 3 có box khớp ở vị trí này theo phép ghép tâm. Ứng viên đối chiếu với nhóm người STT 4 báo không thấy trên camera RGB. | Đã bỏ box trong task29.v2.zip |
| P1 | STT 3 ↔ STT 4 | 15 | Pedestrian (x=16.61, y=-7.12 m) | Chỉ STT 3 có box khớp ở vị trí này theo phép ghép tâm. Ứng viên đối chiếu với nhóm người STT 4 báo không thấy trên camera RGB. | Đã bỏ box trong task29.v2.zip |
| P1 | STT 3 ↔ STT 4 | 15 | Pedestrian (x=16.65, y=-6.37 m) | Chỉ STT 3 có box khớp ở vị trí này theo phép ghép tâm. Ứng viên đối chiếu với nhóm người STT 4 báo không thấy trên camera RGB. | Đã bỏ box trong task29.v2.zip |
| P1 | STT 3 ↔ STT 4 | 15 | Pedestrian (x=16.80, y=-4.97 m) | Chỉ STT 3 có box khớp ở vị trí này theo phép ghép tâm. Ứng viên đối chiếu với nhóm người STT 4 báo không thấy trên camera RGB. | Đã bỏ box trong task29.v2.zip |
| P1 | STT 3 ↔ STT 4 | 15 | Van (x=38.32, y=0.37 m) | Chỉ STT 3 có box khớp ở vị trí này theo phép ghép tâm. STT 4 xác nhận xe không phải Van. STT 2 nhận diện là xe buýt công cộng, ngoài phạm vi gán theo quyết định #7. | Đã bỏ box trong `nop_bai/p1/3.json` |
| P1 | STT 2 (Vũ Hữu Hưng) → STT 3 (Nguyễn Văn Hùng) | 9–15 | Xe VW xanh lam làn trái `(33.0, 3.6)` → `(27.3, 3.7)` | Gán nhầm lớp `Car`; đúng là `Van` (khớp STT 1, STT 2, STT 4 và quyết định #2 trong `QUYET_DINH.md`). | Đã sửa 7 Shape ở frame 9–15 |
| P1 | STT 2 (Vũ Hữu Hưng) → STT 3 (Nguyễn Văn Hùng) | 9–15 | Xe buýt công cộng giữa đường `(33.2, 0.2)` → `(38.3, 0.4)` | Gán lớp `Van` (`uncertain=có`, dài ~6,6 m); trên ảnh camera là xe buýt công cộng nằm ngoài 5 lớp của Guideline (STT 1, 2, 4 đều không gán) → cần xóa theo quyết định #7. | Đã bỏ 7 Shape ở frame 9–15 |
| P1 | STT 1 / đối chiếu gối 4 & 9 → STT 2 (Vũ Hữu Hưng) | 4–9 | 4 `Pedestrian` phía sau xe (`x < 0`), 7 vật thiếu phía trước, 3 `Pedestrian` rời khung ở frame 9, kích thước `Van` & `Pedestrian` tại frame gối | Đã xóa 4 khối `x < 0` không thấy trên camera; bổ sung đủ 7 vật phía trước trên frame 4–9; bỏ 3 `Pedestrian` đã rời mép phải camera ở frame 9 khớp với `task29.v2.zip`; chỉnh kích thước đạt ≤ 15% (frame 4: 0 bất đồng; frame 9: chỉ còn 2 lỗi lớp/xe buýt phía STT 3). | Đã sửa (`nop_bai/p1/2.json`, giữ nguyên `goc/2.json`) |
| P1 | STT 4 → STT 1 | 0–4 | Các cuboid trong task 59, job 56 | STT 4 đã rà trực quan trong CVAT và báo các nhãn đều phù hợp. | Đã rà trực quan |
| P1 | STT 4 → STT 1 | 0–1 | Van ở rìa phạm vi | Kiểm tra tọa độ trong 1.json: tâm box cách gốc XY 41,5 m ở frame 0 và 40,3 m ở frame 1. | Chờ đối chiếu cách đo phạm vi 40 m |
| P2 | STT 3 → STT 4 | 15 | gid 2, 3, 4, 6, 7, 12, 13, 15, 19, 20 | Bàn giao các Track còn hiện diện ở frame 15; chờ STT 4 xác nhận đối chiếu và tiếp nối. | Chờ xác nhận CVAT |

### Đối chiếu hình học P1 · Frame 15

- Nguồn: `task29.zip` của STT 3, cùng nội dung nhãn với `nop_bai/p1/3.json`, và bản STT 4 trong `nop_bai/p1/4.json` (commit `8a1bb65`). Hai bản backup có cùng 51 tệp dữ liệu theo nội dung.
- Kết quả: STT 3 có 17 Shape, STT 4 có 9. Ghép được 9 cặp theo khoảng cách tâm XY tối đa 2 m bằng `tools/ghep.py`. Tám box chỉ có ở STT 3. Trong các cặp có một khác lớp, bảy khác kích thước trên 15% và ba khác hướng trên 15°. Một cặp có thể có nhiều dấu hiệu.
- Giá trị kích thước trong bảng theo thứ tự STT 3 / STT 4. Các cặp và box chưa khớp cần được cả hai đối chiếu trên camera và LiDAR trước khi chốt hoặc sửa.

### Ghi nhận camera của STT 4 · Frame 15

- STT 4 báo không thấy **6 Pedestrian, 1 Car và 1 Cyclist** trong camera RGB khi đối chiếu với nhãn STT 3. Nếu kiểm tra các góc camera vẫn không thấy vật, các box đó không đạt điều kiện gán P1 theo `GUIDELINE.md`.
- Phép ghép tâm chỉ tìm được **5 Pedestrian** có nhãn riêng ở STT 3. Chưa xác định box Pedestrian thứ sáu trùng với dòng nào, nên giữ riêng ghi nhận này để hai người đối chiếu lại.
- Một xe lớn chỉ thấy phần đuôi. Box mang nhãn `Van` của STT 3 ở khoảng `(38.32, 0.37) m` là ứng viên đối chiếu. Cần xác nhận hai ghi nhận nói về cùng một xe. Nếu xác nhận là xe tải và đủ điều kiện gán, dùng `Truck`. Xe buýt không thuộc danh sách lớp của bài.
- Trạng thái: đã ghi nhận quan sát của STT 4. Chờ STT 3 so lại camera và cập nhật box được xác nhận.

### Cập nhật của STT 3 · task29.v2.zip

- Bản P1 sửa của STT 3 có 83 Shape trên frame 9–15. Ở frame 15, số Shape giảm từ 17 xuống 10. Đối chiếu bản trước và sau xác nhận đã bỏ 5 Pedestrian, 1 Car và 1 Cyclist.
- Bản đang nộp là `nop_bai/p1/3.json`. Giữ bản gốc `nop_bai/p1/goc/3.json`.
- So với STT 4, còn một Van chỉ có ở STT 3 tại `(38.32, 0.37) m`, một cặp Car/Van tại `(27.31, 3.72) m`, bảy cặp lệch kích thước trên 15% và ba cặp lệch hướng trên 15°. Sáu Pedestrian là số STT 4 báo ban đầu. Bản sửa xác nhận đã bỏ năm box Pedestrian theo phép ghép, còn box thứ sáu chưa được định danh.

### Xác nhận sau cập nhật hai xe của STT 3

- Đã áp dụng quyết định #2 và #7 từ `QUYET_DINH.md` trên `nop_bai/p1/3.json`: đổi 7 Shape của VW xanh lam từ Car sang Van và bỏ 7 Shape của xe buýt công cộng trên frame 9–15. Tệp gốc `nop_bai/p1/goc/3.json` được giữ nguyên.
- Kiểm tra lại các frame gối bằng `tools/ghep.py`: frame 4 và 9 không còn bất đồng hình học được công cụ báo. Frame 15 còn 7 cờ kích thước trên 15% và 3 cờ hướng trên 15°, cần nhóm xác nhận trong CVAT.
