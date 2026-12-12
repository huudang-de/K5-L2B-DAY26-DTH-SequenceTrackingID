# Checklist Day 26 — Nhóm 4 người

Các khoảng frame gồm cả hai đầu, theo số frame trong CVAT. Mỗi người đánh dấu mục chung trong cột của mình và đánh dấu phần việc riêng bên dưới.

| STT | Thành viên | Frame | Vai trò | Kiểm chéo | Tệp ở mỗi phase |
| --- | --- | --- | --- | --- | --- |
| 1 | Nguyễn Hữu Đăng · `2A202603300` | 0–4 | Trưởng nhóm | `hungnu208` | `1.json` |
| 2 | `hungnu208` | 4–9 | Giữ guideline và sổ quyết định | `hungnv0903` | `2.json` |
| 3 | `hungnv0903` | 9–15 | Giữ sổ ID | `Tuan-Bach` | `3.json` |
| 4 | `Tuan-Bach` | 15–24 | QC, kiểm hướng/kích thước và viết báo cáo nhóm | Nguyễn Hữu Đăng | `4.json` |

## Việc chung

Thay `☐` bằng `☑` khi hoàn tất.

| Mốc | Việc cần làm | 1 | 2 | 3 | 4 |
| --- | --- | :-: | :-: | :-: | :-: |
| 0–20 | Gửi họ tên, MSSV và email cho trưởng nhóm. Clone fork nhóm qua HTTPS. | ☐ | ☐ | ☐ | ☐ |
| 0–20 | Mở CVAT 2.81.0, khôi phục `cvat/d26_nhom_backup.zip` thành task `P1`. Kiểm tra đủ frame 0–24, point cloud, ảnh camera, 5 lớp và chưa có cuboid. | ☐ | ☐ | ☐ | ☐ |
| 20–40 | Tự gán cả frame **0 và 12**. So số vật, lớp, kích thước và hướng với cả nhóm. | ☐ | ☐ | ☐ | ☐ |
| 40–110 | Gán cuboid dạng **Shape** trong khúc của mình, gồm frame gối. Gán vật thấy trên ảnh camera, cách xe ghi hình tối đa 40 m và có ít nhất 10 điểm LiDAR. Soi ba hình chiếu, căn đáy chạm mặt đường, đặt thuộc tính và để trống `gid`. | ☐ | ☐ | ☐ | ☐ |
| Trước kiểm chéo Phase 1 | Xuất `nop_bai/p1/<STT>.json`, chép nguyên vẹn sang `nop_bai/p1/goc/<STT>.json`. | ☐ | ☐ | ☐ | ☐ |
| 110–130 | Kiểm chéo theo bảng phân công. Ghi frame, vật, lỗi và trạng thái vào `KIEM_CHEO.md`. Sửa khúc mình phụ trách và xuất lại tệp ngoài `goc/`. | ☐ | ☐ | ☐ | ☐ |
| 140–200 | `git pull`, ghép lại đủ bốn tệp Phase 1 để tạo `nhom_p1.zip`, khôi phục thành task `P2`. | ☐ | ☐ | ☐ | ☐ |
| 140–200 | Dùng `M` gộp các cuboid của cùng một vật thành Track. Vật chỉ có ở một frame giữ dạng Shape và vẫn điền `gid`. Dùng `Q` khi vật bị che hẳn rồi xuất hiện lại, dùng `O` ở frame đầu tiên vật ra khỏi vùng gán. Tua cả khúc với **Color by → Instance**. | ☐ | ☐ | ☐ | ☐ |
| Trước kiểm chéo Phase 2 | Xuất `nop_bai/p2/<STT>.json`, chép nguyên vẹn sang `nop_bai/p2/goc/<STT>.json`. Sau kiểm chéo, chỉ xuất lại tệp ngoài `goc/`. | ☐ | ☐ | ☐ | ☐ |
| 225–240 | Hoàn thành `report/team/<MSSV>_<HoTen>.md` với phần việc đã làm và dẫn hai bản gốc cá nhân. | ☐ | ☐ | ☐ | ☐ |
| 225–240 | Kiểm tra fork mở được trong cửa sổ ẩn danh. Tự nộp URL fork lên LMS bằng tài khoản cá nhân. | ☐ | ☐ | ☐ | ☐ |

Hạn LMS mặc định theo GMT+7: ca sáng trước 23h59 cùng ngày, ca chiều hoặc tối trước 11h59 ngày hôm sau. Áp dụng hạn Coach công bố nếu có. [Hướng dẫn nộp bài](SUBMISSION.md)

## 1. Nguyễn Hữu Đăng — frame 0–4

- [ ] **0–20** · Chuẩn bị fork công khai theo mẫu `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID`. Mời ba thành viên làm collaborator, điền `TEAM.md` và chép `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` từ `mau/` ra gốc repo.
- [ ] **110–130** · Kiểm chéo khúc 4–9 của `hungnu208`, đối chiếu frame gối **4**. Ghép bốn tệp Phase 1 theo STT, chuyển các dòng trong `khac_biet_p1.csv` cho chủ khúc sửa, lưu số dòng trước và sau sửa cho `Tuan-Bach`.
- [ ] **Trước phút 130** · Chép `nhom_p1.json` sang `nop_bai/p1/nhom.json`. Chạy `python tools/kiem_tra.py --phase 1 --so-nguoi 4` đến khi báo **0 lỗi**, push commit `Phase 1` rồi giữ nguyên thư mục `nop_bai/p1/`.
- [ ] **Trước phút 130** · Nộp form Phase 1 một lần cho nhóm, gồm thông tin trưởng nhóm và mã học viên của các thành viên, URL fork, 7 ký tự đầu mã commit `Phase 1` và tệp `nop_bai/p1/nhom.json`. [Hướng dẫn và link form](HUONG_DAN.md)
- [ ] **140–200** · Cấp `gid` từ `1`, ghi vào `SO_ID.csv`. Bàn giao các vật và `gid` ở **frame 4** cùng số tiếp theo cho `hungnu208`.
- [ ] **200–225** · Ghép đủ bốn tệp Phase 2 với `--track`, xử lý `khac_biet_p2.csv` và lưu số dòng trước/sau cho báo cáo. Sau khi bản ghép qua kiểm tra CVAT, chép `nhom_p2.json` sang `nop_bai/p2/nhom.json`.
- [ ] **225–240** · Cập nhật đóng góp trong `TEAM.md`, hoàn thành `report/team/2A202603300_NguyenHuuDang.md`. Chạy `python tools/kiem_tra.py --phase 2 --so-nguoi 4` đến **0 lỗi**. Kiểm `git status --short` để loại ZIP phát sinh, dữ liệu CVAT giải nén và thông tin bí mật khỏi commit. Push bài cuối.

## 2. `hungnu208` — frame 4–9

- [ ] **20–40** · Chủ trì so kết quả hiệu chỉnh frame 0 và 12. Ghi các điểm khác nhau, quyết định và frame ví dụ vào `QUYET_DINH.md`. Với ca guideline chưa đề cập, cùng nhóm xem ảnh và point cloud rồi ghi cách chốt.
- [ ] **110–130** · Kiểm chéo khúc 9–15 của `hungnv0903`. Đối chiếu **frame 4** với Đăng và **frame 9** với `hungnv0903` về số vật, lớp, hướng và kích thước.
- [ ] **140–200** · Nhận `gid` ở **frame 4** từ Đăng. Giữ ID của vật tiếp nối, ghi số mới vào sổ rồi bàn giao các vật và `gid` ở **frame 9** cùng số tiếp theo cho `hungnv0903`.

## 3. `hungnv0903` — frame 9–15

- [ ] **110–130** · Kiểm chéo khúc 15–24 của `Tuan-Bach`. Đối chiếu **frame 9** với `hungnu208` và **frame 15** với `Tuan-Bach`.
- [ ] **140–200** · Quản lý `SO_ID.csv`. Mỗi `gid` có lớp, mô tả, frame đầu, frame cuối và STT người cấp. Nhận `gid` ở **frame 9**, cấp số nguyên dương liên tiếp cho vật mới và bàn giao các vật và `gid` ở **frame 15** cùng số tiếp theo cho `Tuan-Bach`.
- [ ] **200–225** · Đối chiếu sổ ID với bản ghép. Rà lỗi thiếu `gid`, khác `gid` ở frame gối, một `gid` dùng cho hai vật và một `gid` có nhiều lớp.

## 4. `Tuan-Bach` — frame 15–24

- [ ] **110–130** · Quản lý `KIEM_CHEO.md`, kiểm chéo khúc 0–4 của Đăng và theo dõi lỗi đến lúc sửa xong. Rà frame gối **4, 9, 15**, chú ý sai lệch kích thước trên **15%** hoặc hướng trên **15°**.
- [ ] **140–200** · Nhận `gid` ở **frame 15** từ `hungnv0903`, giữ ID của vật tiếp nối, cấp số tiếp theo cho vật mới và cập nhật `SO_ID.csv`.
- [ ] **200–225** · Cùng Đăng mở `nhom_p2.zip` trong CVAT, bật **Color by → Instance**, tua đủ **25 frame** và kiểm tra màu của từng vật qua ba chỗ nối.
- [ ] **225–240** · Viết `report/team/group_report.md`, tổng hợp kết quả hiệu chỉnh, số dòng bất đồng trước/sau ở cả hai phase, ba ca khó nhất và đề xuất cải thiện quy trình. Mỗi ca ghi rõ frame, vật hoặc `gid`, cách chốt và lý do.

[Các mốc lab](CHECKPOINTS.md) · [Quy trình phối hợp](PHOI_HOP.md) · [Guideline gán nhãn](GUIDELINE.md) · [Lệnh ghép và thao tác CVAT](HUONG_DAN.md) · [Thang điểm](RUBRIC.md)
