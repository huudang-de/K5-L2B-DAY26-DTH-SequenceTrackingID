# Báo cáo cá nhân — Nguyễn Hữu Đăng · `2A202603300`

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Hữu Đăng
- **MSSV:** `2A202603300`
- **Email GitHub:** `208758193+huudang-de@users.noreply.github.com`
- **STT:** 1
- **Khúc frame:** 0–4
- **Vai trò:** Trưởng nhóm

## 2. Phần việc trong repo

Tôi phụ trách khúc frame 0–4 và vai trò trưởng nhóm. Các tệp STT 1 trong repo được commit cùng báo cáo cá nhân tại `237c81d`. Bản gán nhãn cần được thành viên rà theo guideline trước khi coi là kết quả cuối.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh frame 0 và 12:** chưa có ghi nhận các thành viên tự gán và đối chiếu độc lập.
- **Phase 1:** bản gốc `nop_bai/p1/goc/1.json` có 79 cuboid; sau QC bỏ hai Van vượt 40 m, `nop_bai/p1/1.json` còn 77. Bản ghép nhóm có 268 cuboid trên 25 frame và 0 sai khác tự động ở frame nối.
- **Kiểm chéo và ghép:** ban đầu có 49 phát hiện ở frame 4, 9 và 15. Nhóm đã ghi và áp dụng quyết định trong `KIEM_CHEO.md`; phần ghép hình học được AI hỗ trợ. Cần rà toàn chuỗi trong CVAT trước khi xác nhận chất lượng cuối.
- **Phase 2:** tệp STT 1 có 16 Track. Sau khi hoàn thiện dữ liệu STT 2–4 và thống nhất GID, bản ghép nhóm có 17 Track, khớp 17 dòng trong `SO_ID.csv`, không có sai khác tự động tại frame nối.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`.
- Bản sau kiểm chéo cá nhân: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`.
- Bản ghép cuối và biên bản: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `SO_ID.csv`, `KIEM_CHEO.md`.

## 5. Tự đánh giá

Trưởng nhóm xác nhận ngày 13/12/2026 đã rà trực quan Phase 1/2 trên CVAT, kiểm tra toàn chuỗi và chốt các báo cáo cá nhân cùng báo cáo nhóm. Validator đạt 0 lỗi, 0 cảnh báo. Từng thành viên còn tự nộp URL fork lên LMS bằng tài khoản cá nhân.
