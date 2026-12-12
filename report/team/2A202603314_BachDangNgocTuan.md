# Báo cáo cá nhân — Bạch Đăng Ngọc Tuấn · `2A202603314`

> Bản tổng hợp từ commit, biên bản và tệp hiện có trong repo. Phần Phase 2 được AI hỗ trợ hoàn thiện từ bản nháp STT 3 và STT 4; trưởng nhóm đã rà và xác nhận báo cáo ngày 13/12/2026.

## 1. Thông tin thành viên

- **Email:** `bachtuan2612@gmail.com`
- **STT:** 4 · **Khúc frame:** 15–24
- **Vai trò:** QC, theo dõi kiểm chéo và hoàn thiện báo cáo nhóm.

## 2. Đóng góp có bằng chứng

- **Phase 1:** `nop_bai/p1/4.json` và `nop_bai/p1/goc/4.json`, mỗi tệp có 64 cuboid; dữ liệu gốc được thêm ở commit `8a1bb65`.
- **QC:** Biên bản ghi nhận STT 4 đã rà trực quan các cuboid STT 1 trong CVAT. Tại frame 15, bảy khối được dùng kích thước/hướng từ STT 4 để xử lý sai khác với STT 3; kết quả ghép Phase 1 là 268 cuboid, 0 sai khác tự động.
- **Phase 2:** `nop_bai/p2/4.json` có 10 Track; `nop_bai/p2/goc/4.json` giữ bản gốc. Bản sau rà nối 9 ID tiếp diễn tại frame 15: `2, 3, 4, 6, 7, 12, 13, 15, 19`. `gid=17` được cấp cho xe mới xuất hiện từ frame 18.
- **Ghép Phase 2:** Ghép bốn đoạn tạo 17 Track và 0 sai khác tự động tại frame nối. Sổ ID có 17 ID; `gid=19` được giữ xuyên qua frame 9 bị khuất, xe tối màu nối thành `gid=3`, VW xanh lam nối thành Van `gid=4`.
- **Báo cáo nhóm:** Cập nhật kết quả ghép và quyết định frame gối; giới hạn AI hỗ trợ được ghi rõ. Trưởng nhóm đã rà và xác nhận nội dung.

## 3. Bằng chứng

- Phase 1: `nop_bai/p1/4.json`, `nop_bai/p1/goc/4.json`
- Phase 2: `nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json`
- QC/GID: `KIEM_CHEO.md`, `SO_ID.csv`
- Báo cáo nhóm: `report/team/group_report.md`

## 4. Giới hạn và xác nhận

Phần bổ sung Phase 2 và ghép nhóm được AI hỗ trợ từ dữ liệu hiện có; không xem đây là xác nhận thành viên tự thao tác CVAT. Trưởng nhóm xác nhận đã rà màu instance toàn chuỗi, kiểm tra báo cáo cá nhân/nhóm và chốt kết quả ngày 13/12/2026.
