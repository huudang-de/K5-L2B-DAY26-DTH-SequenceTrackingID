# Biên bản kiểm chéo — DTH Day 26

## Phase 1 — kết quả sau sửa

| Frame gối | Sai khác ban đầu | Sửa/ quyết định | Kết quả ghép cuối |
| ---: | --- | --- | --- |
| 4 | 15 phát hiện tự động giữa STT 1 và 2 | STT 2 đã cập nhật vật thiếu, bỏ pedestrian phía sau xe và sửa hình học; giữ gốc `goc/2.json` | 0 sai khác |
| 9 | 15 phát hiện tự động giữa STT 2 và 3 | Sửa lớp VW xanh lam thành Van, bỏ xe buýt ngoài phạm vi lớp; cập nhật các khối khúc giao | 0 sai khác |
| 15 | 19 phát hiện tự động giữa STT 3 và 4 | Bỏ box không thấy theo ghi nhận camera, sửa Car/Van; dùng hình học STT 4 cho 7 cặp lệch kích thước | 0 sai khác |

Các sửa đổi giữ nguyên các file `goc/`. Ở frame 0–1, bỏ hai Van của STT 1 có khoảng cách tâm 41,5 m và 40,3 m, vượt giới hạn 40 m. Bản ghép `nop_bai/p1/nhom.json` có **268 cuboid trên 25 frame**. Kết quả `tools/ghep.py` sau sửa báo **0 sai khác** tại ba frame gối.

Việc dùng geometry STT 4 tại frame 15 theo các cặp đã đối chiếu và quyết định được người dùng duyệt. Một số quyết định trước đó dựa trên ghi nhận camera của thành viên và dữ liệu LiDAR; phần hoàn thiện hiện tại có AI hỗ trợ. Kết quả máy khớp không thay thế việc nhóm mở CVAT kiểm tra toàn chuỗi.

## Phase 2 — tracking và GID

| Điểm kiểm tra | Quyết định |
| --- | --- |
| Frame 9, `gid=19` | Giữ ID người đi bộ đã có từ đầu chuỗi; đánh dấu Occluded tại frame 9 để nối với STT 3 từ frame 10. |
| Xe tối màu, `gid=20` / `gid=3` | Bản STT 3 đặt GID 20 cho xe ở `(31.7, 6.1)`, trùng xe STT 2 `gid=3`; nối thành một Track `gid=3`. |
| VW xanh lam, `gid=3` / `gid=4` | Bản STT 3 gán Car/GID 3 cho xe ở `(33.0, 3.6)`. Theo Phase 1, đây là Van tiếp diễn của STT 2/STT 4 `gid=4`; đổi lớp và GID. Bỏ Track `gid=4` cũ ở `(33.2, 0.2)` vì đó là xe buýt ngoài lớp được gán. |
| Xe tối màu, `gid=3` | Nối liên tục từ STT 2 qua STT 3 và STT 4 theo vị trí; giữ `gid=3` xuyên đến frame 24. |
| Frame 9, pedestrian `gid=7, 13, 15` | Dùng geometry của STT 2, chủ khúc tại frame 9, cho bản STT 3 sau kiểm chéo. |
| Frame 15 bàn giao sang STT 4 | ID tiếp diễn: `2, 3, 4, 6, 7, 12, 13, 15, 19`; cấp `gid=17` cho xe mới từ frame 18. Dùng geometry STT 3 cho các khối STT 4 ở frame 15 đã rà. |

Ghép bốn bản Phase 2 tạo **17 Track**, khớp **17 dòng GID** trong `SO_ID.csv`, và báo **0 sai khác tự động**. GID 19 tiếp diễn qua frame 9 bị khuất; xe tại `(31.7, 6.1)` nối thành `gid=3`, còn VW Van tại `(33.0, 3.6)` nối thành `gid=4`. File cuối là `nop_bai/p2/nhom.json`.

## Xác nhận cuối

Ngày 13/12/2026, trưởng nhóm xác nhận đã rà toàn bộ Phase 1/Phase 2 trong CVAT, kiểm tra màu instance và thấy kết quả đạt. Trưởng nhóm cũng xác nhận đã rà và chốt cả bốn báo cáo cá nhân cùng báo cáo nhóm. Các tệp Phase 2 và một phần QC được AI hỗ trợ; xác nhận này ghi nhận lượt rà cuối của trưởng nhóm, không quy phần thao tác AI cho thành viên khác.
