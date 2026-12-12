# Báo cáo cá nhân — Nguyễn Hữu Đăng · `2A202603300`

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Hữu Đăng
- **MSSV:** `2A202603300`
- **Email GitHub:** `208758193+huudang-de@users.noreply.github.com`
- **STT:** 1
- **Khúc frame:** 0–4
- **Vai trò:** Trưởng nhóm

## 2. Phần việc trong bản nháp

Các cuboid và track trong gói STT 1 được dựng bằng AI từ ảnh camera và point cloud local. Vai trò này bao gồm tạo bản nháp cho frame 0–4, hỗ trợ ghép bốn khúc, đồng bộ ID ở các frame gối và kiểm tra task ghép trong CVAT.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh frame 0 và 12:** chưa có ghi nhận các thành viên tự gán và đối chiếu độc lập.
- **Phase 1:** bản đo đầu do AI tạo có 79 cuboid cho frame 0–4.
- **Kiểm chéo và ghép:** ghép dữ liệu các khúc, xử lý bất đồng ở frame 4, 9 và 15. Bản ghép Phase 1 có 270 cuboid và 0 bất đồng tại các frame gối sau đồng bộ.
- **Phase 2:** thống nhất 19 `gid` cho phần chuỗi có nhãn. Bản ghép có 19 track và đã nhập thử vào CVAT.

## 4. Bằng chứng

- Bản gốc lưu trong thư mục gói bàn giao ở `ban_giao/NguyenHuuDang/nop_bai/p1/goc/1.json` và `ban_giao/NguyenHuuDang/nop_bai/p2/goc/1.json`.
- Báo cáo và ghi chú nguồn AI: `ban_giao/NguyenHuuDang/`.
- Bản ghép: `ban_giao/Nhom_DTH/nop_bai/p1/nhom.json` và `ban_giao/Nhom_DTH/nop_bai/p2/nhom.json`.

## 5. Tự đánh giá

Các số điểm bên trong khối xác nhận có hỗ trợ từ point cloud, nhưng không khẳng định riêng từng điểm đều thuộc đúng vật. Cần rà bằng mắt trong CVAT các khối xa, người đi bộ sát nhau, các khối có `uncertain` và Track bị che khuất trước khi nộp.
