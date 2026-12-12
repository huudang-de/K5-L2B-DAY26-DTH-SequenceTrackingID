# Báo cáo cá nhân — Nguyễn Văn Hùng · `2A202603295`

> Bản tổng hợp từ các commit của thành viên và lần đối chiếu nhóm. Các chỉnh sửa Phase 2 sau handoff được AI hỗ trợ; trưởng nhóm đã rà và xác nhận báo cáo ngày 13/12/2026.

## 1. Thông tin thành viên

- **Email:** `83279489+hungnv0903@users.noreply.github.com`
- **STT:** 3 · **Khúc frame:** 9–15
- **Vai trò:** Giữ sổ ID và bàn giao GID tại frame 15.

## 2. Đóng góp có bằng chứng

- **Phase 1:** Bản gốc `nop_bai/p1/goc/3.json` có 118 Shape. Bản sau rà `nop_bai/p1/3.json` có 76 Shape; commit `050464b` thêm dữ liệu ban đầu, commit `2c4d065` ghi nhận sửa VW xanh lam/xe buýt. Bản gốc được giữ nguyên.
- **Phase 2 đã commit:** `nop_bai/p2/3.json` có 14 Track; `nop_bai/p2/goc/3.json` là bản gốc. Hùng ghi nhận bàn giao các ID tiếp diễn ở frame 15, người mới từ frame 10 và vật mới đã cấp GID 20.
- **Đối chiếu sổ ID:** GID 19 là người đi bộ đã có từ STT 2; giữ liên tục, đánh dấu khuất tại frame 9 và nối lại từ frame 10. Xe ở `(31.7, 6.1)` là xe tối màu tiếp diễn: GID 20 trong bản STT 3 được nối vào GID 3. Xe VW ở `(33.0, 3.6)` được sửa Car/GID 3 thành Van/GID 4; Track GID 4 cũ của xe buýt bị loại theo quyết định lớp.
- **Bàn giao frame 15:** Tuan-Bach nhận 9 GID tiếp diễn `2, 3, 4, 6, 7, 12, 13, 15, 19`; GID 17 dành cho xe xuất hiện từ frame 18.
- **Ghép sau kiểm chéo:** Bản Phase 2 nhóm có 17 Track, 17 GID và 0 sai khác tự động ở frame nối.

## 3. Bằng chứng

- Phase 1: `nop_bai/p1/3.json`, `nop_bai/p1/goc/3.json`
- Phase 2: `nop_bai/p2/3.json`, `nop_bai/p2/goc/3.json`
- GID và biên bản: `SO_ID.csv`, `KIEM_CHEO.md`

## 4. Giới hạn và xác nhận

Các cập nhật sau handoff được AI hỗ trợ từ dữ liệu đã commit; báo cáo không quy các thao tác AI cho thành viên. Trưởng nhóm xác nhận đã rà toàn bộ Phase 1/2 trong CVAT, kiểm tra track màu instance và chốt báo cáo ngày 13/12/2026.
