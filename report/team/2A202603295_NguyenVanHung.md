# Báo cáo cá nhân — Nguyễn Văn Hùng · `2A202603295`

> Bản tổng hợp từ commit và tệp hiện có trong repo. Phase 2 được AI hỗ trợ hoàn thiện từ bản nháp local; thành viên cần xác nhận trước khi nộp.

## 1. Thông tin thành viên

- **Email:** `83279489+hungnv0903@users.noreply.github.com`
- **STT:** 3 · **Khúc frame:** 9–15
- **Vai trò:** Giữ sổ ID và bàn giao GID tại frame 15.

## 2. Đóng góp có bằng chứng

- **Phase 1:** Bản gốc `nop_bai/p1/goc/3.json` có 118 Shape. Bản sau rà `nop_bai/p1/3.json` có 76 Shape; commit `050464b` thêm dữ liệu ban đầu, commit `2c4d065` ghi nhận sửa Van/xe buýt. Tệp gốc được giữ nguyên.
- **Kiểm chéo frame 15:** Đã bỏ các box không thấy trên camera, sửa lớp VW xanh lam thành Van, loại xe buýt ngoài guideline; ở bảy cặp còn sai kích thước, bản sau rà dùng kích thước/hướng của STT 4. Bản ghép Phase 1 cuối có 268 cuboid và 0 sai khác tự động.
- **Phase 2:** `nop_bai/p2/3.json` có 15 Track; `nop_bai/p2/goc/3.json` giữ bản gốc. Bản sau rà dùng hình học frame 9 của chủ khúc trước cho GID `7, 13, 15`, loại một Car không khớp và nối xe tối màu vào `gid=3`.
- **Sổ ID:** `SO_ID.csv` có 18 GID sau khi gộp danh tính xe tối màu. Tại frame 15, bàn giao 9 ID tiếp diễn cho STT 4: `2, 3, 4, 6, 7, 12, 13, 15, 16`.
- **Ghép Phase 2:** Bốn đoạn tạo 18 Track, không có sai khác tự động ở frame nối.

## 3. Bằng chứng

- Phase 1: `nop_bai/p1/3.json`, `nop_bai/p1/goc/3.json`
- Phase 2: `nop_bai/p2/3.json`, `nop_bai/p2/goc/3.json`
- GID/kiểm chéo: `SO_ID.csv`, `KIEM_CHEO.md`

## 4. Giới hạn và xác nhận

Các thay đổi Phase 2 và việc đối chiếu hình học được AI hỗ trợ từ dữ liệu đã có. Báo cáo không khẳng định thành viên tự thao tác các bước này trong CVAT. Nhóm vẫn nên tua toàn chuỗi trên CVAT và thành viên xác nhận nội dung trước khi nộp.
