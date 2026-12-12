# Báo cáo cá nhân - Nguyễn Văn Hùng

## 1. Thông tin thành viên

- Họ tên: Nguyễn Văn Hùng
- MSSV: 2A202603295
- Email: 83279489+hungnv0903@users.noreply.github.com
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 9-15
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

- Phụ trách annotation khúc frame 9-15.
- Giữ và đối chiếu `SO_ID.csv` ở Phase 2.
- Kiểm chéo khúc 15-24 của Tuan-Bach ở các frame gối 9 và 15.
- Nhận `gid` tại frame 9 từ `hungnu208`, cấp số tiếp theo cho vật mới và bàn giao `gid` tại frame 15 cho `Tuan-Bach`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh frame 0 và 12:** Chưa ghi nhận kết quả cụ thể trong repo; phần này cần được cập nhật sau khi thống nhất với nhóm.
- **Phase 1 (cuboid):** Phụ trách khúc frame 9-15 và đã có bản sau sửa `nop_bai/p1/3.json` cùng bản gốc `nop_bai/p1/goc/3.json`. Bản sau sửa hiện có 83 Shape trên frame 9-15; bản gốc giữ 118 Shape.
- **Kiểm chéo & sửa lỗi:** Đã ghi các bất đồng frame 15 và kết quả đối chiếu trong `KIEM_CHEO.md`. Đã loại khỏi bản sửa 5 Pedestrian, 1 Car và 1 Cyclist không được camera xác nhận. Vẫn còn chờ xác nhận một xe lớn có thể là Van/Truck và các bất đồng kích thước, hướng, lớp cần đối chiếu thêm.
- **Phase 2 (tracking & `gid`):** Đã có bản tracking khúc 9-15 tại `nop_bai/p2/3.json` và bản gốc `nop_bai/p2/goc/3.json`. Đã kiểm tra 14 Track và điền 14 dòng `gid` vào `SO_ID.csv`, gồm nhận `gid` tiếp nối ở frame 9, `gid 19` xuất hiện ở frame 10 và `gid 20` cấp cho vật mới. Vẫn cần đối chiếu bản ghép và bàn giao vật/`gid` tiếp nối tại frame 15 cho STT 4.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json` (P2 chưa tạo)
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json` (P2 chưa tạo)
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Phase 1 cho khúc 9-15 đã có hai bản JSON. Công việc tiếp theo là hoàn thành Phase 2 trong CVAT, quản lý `gid` theo đúng nguyên tắc tiếp nối và đối chiếu ba chỗ nối giữa các khúc. Cần ghi đầy đủ bằng chứng kiểm chéo, lỗi sửa và quyết định giao giữa các thành viên để báo cáo cuối chính xác.
