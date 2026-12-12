# Checklist Day 26 — Nhóm 4 người

Các khoảng frame gồm cả hai đầu, theo số frame trong CVAT. Mỗi người đánh dấu mục chung trong cột của mình và đánh dấu phần việc riêng bên dưới.

| STT | Thành viên | Frame | Vai trò | Kiểm chéo | Tệp ở mỗi phase |
| --- | --- | --- | --- | --- | --- |
| 1 | Nguyễn Hữu Đăng · `2A202603300` | 0–4 | Trưởng nhóm | `hungvu208` | `1.json` |
| 2 | `hungvu208` | 4–9 | Giữ guideline và sổ quyết định | `hungnv0903` | `2.json` |
| 3 | `hungnv0903` | 9–15 | Giữ sổ ID | `Tuan-Bach` | `3.json` |
| 4 | `Tuan-Bach` | 15–24 | QC, kiểm hướng/kích thước và viết báo cáo nhóm | Nguyễn Hữu Đăng | `4.json` |

## Tiến độ chuẩn bị

- [x] Chốt STT, vai trò, khúc frame và GitHub của bốn thành viên. STT 2 dùng `hungvu208`.
- [x] Đổi tên fork thành `K5-L2B-DAY26-DTH-SequenceTrackingID` và xác nhận đang công khai. [Fork nhóm DTH](https://github.com/huudang-de/K5-L2B-DAY26-DTH-SequenceTrackingID)
- [x] Kiểm tra quyền GitHub. `hungvu208` đã có quyền collaborator, `hungnv0903` và `Tuan-Bach` có lời mời đang chờ.
- [x] Điền thông tin trưởng nhóm vào `TEAM.md` và chép đủ ba sổ mẫu ra gốc repo.
- [x] Xác nhận CVAT local phản hồi tại `http://localhost:8080` với phiên bản `2.83.0`.
- [x] Kiểm tra trong `cvat/d26_nhom_backup.zip` có 25 tệp point cloud, 25 mục ảnh liên quan và chưa có Shape hay Track.
- [x] Bổ sung họ tên, MSSV và email của STT 2–4 trong `TEAM.md`.
- [ ] Xác nhận hai lời mời còn lại đã được chấp nhận.
- [x] Khôi phục [task `P1` của Đăng](http://localhost:8080/tasks/90). CVAT xác nhận 25 frame (0–24), đủ ảnh và 5 nhãn, chưa có Shape hay Track.

## Tiến độ bản nháp dữ liệu

Các mục dưới đây tách tệp Phase 1 đã có commit khỏi các tệp Phase 2 hoàn thiện tại workspace. Phase 2 được AI hỗ trợ ghép; dấu tích ghi nhận sản phẩm đã hoàn tất trong repo, không khẳng định thành viên tự thao tác CVAT.

- [x] STT 2 `hungvu208` · Bản gốc Phase 1 có **99 cuboid**; bản sau kiểm chéo `2.json` có **114 cuboid**. Phase 2 có 16 Track.
- [x] STT 3 `hungnv0903` · Bản gốc Phase 1 có **118 cuboid**; bản sau kiểm chéo `3.json` có **76 cuboid**. Phase 2 đã commit 14 Track; sau đối chiếu còn 13 Track trong khúc.
- [x] STT 4 `Tuan-Bach` · Phase 1 có **64 cuboid**. Phase 2 có 10 Track.
- [x] So khớp frame gối **4, 9 và 15**; xử lý **49 phát hiện ban đầu** theo biên bản. Lần ghép cuối có **0 sai khác tự động**.
- [x] Cập nhật [sổ ID cả chuỗi](SO_ID.csv) với **17 `gid`** và đối chiếu với bản ghép Phase 2; giữ GID 19 qua frame 9 bị khuất.
- [x] Tạo dữ liệu cho Đăng (STT 1) ở frame 0–4. Bản gốc có **79 cuboid**, sau QC còn **77**; Phase 2 có 16 Track.
- [x] Viết ghi chú kỹ thuật cho cả bốn phần và ghi rõ nguồn do AI tạo.
- [x] Ghép Phase 1 từ bốn tệp: `nop_bai/p1/nhom.json` có **268 cuboid / 25 frame** và 0 sai khác tự động tại frame 4, 9, 15.
- [x] Ghép Phase 2 từ bốn tệp: `nop_bai/p2/nhom.json` có **17 Track**, khớp 17 GID, 0 sai khác tự động.
- [x] Hoàn thiện [báo cáo kỹ thuật nhóm](report/team/group_report.md) với kết quả ghép Phase 1/2 và giới hạn kiểm tra.
- [x] Điền báo cáo nhóm tại đường dẫn nộp chính thức `report/team/group_report.md`.
- [x] Tạo báo cáo cá nhân theo tên chính thức cho Đăng tại `report/team/2A202603300_NguyenHuuDang.md`.
- [x] Có đủ bốn báo cáo cá nhân đúng mẫu tên. Báo cáo STT 2 và STT 4 là bản nháp để thành viên rà lại trước khi nộp.
- [x] Đặt tên báo cáo theo `MSSV_HoTen.md` sau khi nhận thông tin STT 2–4.
- [x] Chạy validator Phase 1 và Phase 2 sau khi bổ sung email STT 4; cả hai đạt **0 lỗi, 0 cảnh báo**.
- [ ] Nạp lại bản ghép Phase 1 cuối (**268 cuboid**) vào CVAT task 91; bản task hiện có được checklist ghi là bản 270 cuboid.
- [ ] Rà lại Phase 1 và Phase 2 trong CVAT sau khi cập nhật dữ liệu thành viên.
- [x] Hoàn thiện dữ liệu bốn thành viên, hai bản ghép và sổ nhóm trong cấu trúc nộp chính thức ở gốc repo.
- [ ] Rà trực quan toàn bộ Phase 1/2 trong CVAT trước khi xác nhận chất lượng hình học cuối.

## Việc chung

Thay `☐` bằng `☑` khi hoàn tất.

| Mốc | Việc cần làm | 1 | 2 | 3 | 4 |
| --- | --- | :-: | :-: | :-: | :-: |
| 0–20 | Gửi họ tên, MSSV và email cho trưởng nhóm. Clone fork nhóm qua HTTPS. | ☑ | ☑ | ☑ | ☑ |
| 0–20 | Mở CVAT local, khôi phục `cvat/d26_nhom_backup.zip` thành task `P1`. Kiểm tra đủ frame 0–24, point cloud, ảnh camera, 5 lớp và chưa có cuboid. Máy Đăng đã khôi phục thành công trên 2.83.0. | ☑ | ☐ | ☐ | ☐ |
| 20–40 | Tự gán cả frame **0 và 12**. So số vật, lớp, kích thước và hướng với cả nhóm. | ☐ | ☐ | ☐ | ☐ |
| 40–110 | Gán cuboid dạng **Shape** trong khúc của mình, gồm frame gối. Gán vật thấy trên ảnh camera, cách xe ghi hình tối đa 40 m và có ít nhất 10 điểm LiDAR. Soi ba hình chiếu, căn đáy chạm mặt đường, đặt thuộc tính và để trống `gid`. | ☑ | ☑ | ☑ | ☑ |
| Trước kiểm chéo Phase 1 | Xuất `nop_bai/p1/<STT>.json`, chép nguyên vẹn sang `nop_bai/p1/goc/<STT>.json`. | ☑ | ☑ | ☑ | ☑ |
| 110–130 | Kiểm chéo theo bảng phân công. Ghi frame, vật, lỗi và trạng thái vào `KIEM_CHEO.md`; bản sau kiểm tra được cập nhật ngoài `goc/`. | ☑ | ☑ | ☑ | ☑ |
| 140–200 | Ghép đủ bốn tệp Phase 1 thành `nop_bai/p1/nhom.json` (**268 cuboid**). Nạp lại vào CVAT task `P2` vẫn cần thực hiện. | ☑ | ☑ | ☑ | ☑ |
| 140–200 | Hoàn thiện Phase 2, nối vật theo `gid`, đánh dấu Outside/Occluded và ghép nhóm. Bản ghép có **17 Track**; rà màu **Color by → Instance** toàn chuỗi trong CVAT vẫn cần xác nhận. | ☑ | ☑ | ☑ | ☑ |
| Trước kiểm chéo Phase 2 | Xuất `nop_bai/p2/<STT>.json`, chép nguyên vẹn sang `nop_bai/p2/goc/<STT>.json`. Sau kiểm chéo, chỉ xuất lại tệp ngoài `goc/`. | ☑ | ☑ | ☑ | ☑ |
| 225–240 | Hoàn thành `report/team/<MSSV>_<HoTen>.md` với phần việc đã làm và dẫn hai bản gốc cá nhân. | ☑ | ☑ | ☑ | ☑ |
| 225–240 | Kiểm tra fork mở được trong cửa sổ ẩn danh. Tự nộp URL fork lên LMS bằng tài khoản cá nhân. | ☐ | ☐ | ☐ | ☐ |

Hạn LMS mặc định theo GMT+7: ca sáng trước 23h59 cùng ngày, ca chiều hoặc tối trước 11h59 ngày hôm sau. Áp dụng hạn Coach công bố nếu có. [Hướng dẫn nộp bài](SUBMISSION.md)

## 1. Nguyễn Hữu Đăng — frame 0–4

- [ ] **0–20** · Chuẩn bị fork công khai theo mẫu `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID`. Mời ba thành viên làm collaborator, điền `TEAM.md` và chép `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` từ `mau/` ra gốc repo.
- [x] **110–130** · Kiểm chéo frame gối **4**; đã sửa `2.json` và ghi quyết định vào `KIEM_CHEO.md`.
- [x] **Trước phút 130** · Ghép Phase 1 vào `nop_bai/p1/nhom.json`; validator báo **0 lỗi**. Bản sửa hiện có 268 cuboid.
- [ ] **Trước phút 130** · Nộp form Phase 1 một lần cho nhóm, gồm thông tin trưởng nhóm và mã học viên của các thành viên, URL fork, 7 ký tự đầu mã commit `Phase 1` và tệp `nop_bai/p1/nhom.json`. [Hướng dẫn và link form](HUONG_DAN.md)
- [x] **140–200** · Cấp `gid` từ `1`, ghi vào `SO_ID.csv`. Bàn giao các vật và `gid` ở **frame 4** cùng số tiếp theo cho `hungvu208`.
- [x] **200–225** · Ghép đủ bốn tệp Phase 2 với `--track`, xử lý `khac_biet_p2.csv` và lưu số dòng trước/sau cho báo cáo. Sau khi bản ghép qua kiểm tra CVAT, chép `nhom_p2.json` sang `nop_bai/p2/nhom.json`.
- [x] Đã commit và push riêng bốn JSON của STT 1 cùng báo cáo cá nhân lên `main` (commit `237c81d`).
- [ ] **225–240** · `TEAM.md` đã đủ thông tin và hai validator đạt **0 lỗi**. Còn xử lý các mục kiểm chéo, xác nhận bản Phase 2 và push phần chung.

## 2. `hungvu208` — frame 4–9

- [x] **20–40** · Chủ trì so kết quả hiệu chỉnh frame 0 và 12. Ghi các điểm khác nhau, quyết định và frame ví dụ vào `QUYET_DINH.md`. Với ca guideline chưa đề cập, cùng nhóm xem ảnh và point cloud rồi ghi cách chốt.
- [x] **110–130** · Kiểm chéo khúc 9–15; đã sửa lớp VW/xe buýt của STT 3 và lưu quyết định ở `KIEM_CHEO.md`.
- [x] **140–200** · Nhận `gid` ở **frame 4** từ Đăng. Giữ ID của vật tiếp nối, ghi số mới vào sổ rồi bàn giao các vật và `gid` ở **frame 9** cùng số tiếp theo cho `hungnv0903`.

## 3. `hungnv0903` — frame 9–15

- [x] **110–130** · Đã ghi nhận sai khác frame 15, bỏ box không xác nhận trên camera và dùng hình học STT 4 cho 7 cặp lệch; lần ghép cuối không còn cờ tự động.
- [x] **140–200** · Quản lý `SO_ID.csv`. Mỗi `gid` có lớp, mô tả, frame đầu, frame cuối và STT người cấp. Nhận `gid` ở **frame 9**, cấp số nguyên dương liên tiếp cho vật mới và bàn giao các vật và `gid` ở **frame 15** cùng số tiếp theo cho `Tuan-Bach`.
- [x] **200–225** · Đối chiếu sổ ID với bản ghép. Rà lỗi thiếu `gid`, khác `gid` ở frame gối, một `gid` dùng cho hai vật và một `gid` có nhiều lớp.

## 4. `Tuan-Bach` — frame 15–24

- [x] **110–130** · Cập nhật `KIEM_CHEO.md` cho ba frame gối; quyết định sửa kích thước/hướng frame 15 và QC frame 0–4 được ghi rõ.
- [x] **140–200** · Nhận 9 GID tiếp diễn ở **frame 15** (`2, 3, 4, 6, 7, 12, 13, 15, 19`), giữ ID xe xuyên đoạn và cập nhật `SO_ID.csv`; `gid=17` là xe mới từ frame 18.
- [x] **200–225** · Hoàn thiện dữ liệu tracking, bàn giao GID frame 15 và ghép nhóm. Việc mở bản ghép trong CVAT, bật **Color by → Instance** và tua đủ 25 frame vẫn cần xác nhận.
- [x] **225–240** · Cập nhật `report/team/group_report.md` với kết quả Phase 1/2, quy tắc quyết định và giới hạn kiểm tra.

[Các mốc lab](CHECKPOINTS.md) · [Quy trình phối hợp](PHOI_HOP.md) · [Guideline gán nhãn](GUIDELINE.md) · [Lệnh ghép và thao tác CVAT](HUONG_DAN.md) · [Thang điểm](RUBRIC.md)
