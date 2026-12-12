# Báo cáo nhóm — Day 26 · DTH

## 1. Thông tin nhóm

- **Nhóm:** DTH · L2B · 4 thành viên.
- **Repo:** `K5-L2B-DAY26-DTH-SequenceTrackingID`.
- **Phân đoạn:** STT 1 frame 0–4, STT 2 frame 4–9, STT 3 frame 9–15, STT 4 frame 15–24. Thông tin thành viên tại [TEAM.md](../../TEAM.md).
- **Nguồn:** Các tệp cá nhân trong `nop_bai/` và backup nhóm `cvat/d26_nhom_backup.zip`.

## 2. Phase 1 — cuboid và kiểm chéo

Sau các cập nhật Phase 1 của Hưng và Hùng, bốn tệp cá nhân tạo bản ghép `nop_bai/p1/nhom.json` gồm **268 cuboid trên 25 frame**. Các sửa đổi dựa trên quy tắc lớp, giới hạn 40 m, ghi nhận camera và quyết định ở `QUYET_DINH.md`; các bản gốc trong `goc/` được giữ nguyên.

Lần ghép cuối bằng `tools/ghep.py` không còn sai khác ở frame nối 4, 9, 15. Tại frame 15, hình học của STT 4 được dùng cho bảy cặp có cờ kích thước; ba cặp trong số đó cũng có cờ hướng. Hai Van của STT 1 ở khoảng cách tâm 41,5 m và 40,3 m tại frame 0–1 bị loại theo giới hạn 40 m. Chi tiết và quyết định được ghi trong [KIEM_CHEO.md](../../KIEM_CHEO.md).

## 3. Phase 2 — tracking và sổ ID

Ghép bốn tệp bằng `tools/ghep.py --track` tạo **17 Track**, khớp **17 GID** trong `SO_ID.csv`, và không báo sai khác tại các frame nối. Xe tối màu `(31.7, 6.1)` được nối thành `gid=3`; VW xanh lam `(33.0, 3.6)` được sửa thành Van và nối thành `gid=4`. Người đi bộ `gid=19` được giữ liên tục qua frame 9 bị khuất đến frame 10–24. Tại frame 15, STT 4 nhận các ID tiếp diễn `2, 3, 4, 6, 7, 12, 13, 15, 19`; GID `17` dành cho xe mới từ frame 18.

Đây là kiểm tra nhất quán tự động giữa tệp cá nhân và sổ ID. Bản ghép cuối nằm ở `nop_bai/p2/nhom.json`. Trưởng nhóm xác nhận đã mở bản ghép trong CVAT, rà đủ 25 frame bằng **Color by → Instance** và xác nhận kết quả đạt.

## 4. Đóng góp và nguồn hỗ trợ

Phase 1 cá nhân có bằng chứng trong lịch sử Git. Các tệp Phase 2 của STT 3–4 và việc hợp nhất ID được AI hỗ trợ từ bản nháp có sẵn; báo cáo cá nhân phân biệt nội dung này với phần đã có trong commit. Không xem phần hỗ trợ là bằng chứng thành viên đã tự thao tác CVAT. Ngày 13/12/2026, trưởng nhóm xác nhận đã rà lại toàn bộ dữ liệu và chốt bốn báo cáo cá nhân cùng báo cáo nhóm.

## 5. Trạng thái

- Hai bản ghép Phase 1/2 đã được tạo trong cấu trúc `nop_bai/` và rà lại trong CVAT.
- Validator Phase 1 và Phase 2 đã đạt **0 lỗi, 0 cảnh báo**.
- Trưởng nhóm xác nhận dữ liệu và báo cáo đã rà đạt; từng thành viên còn tự nộp URL fork lên LMS bằng tài khoản cá nhân.
