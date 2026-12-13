# Báo cáo cá nhân — DoAnhHoang-2A202604061

## 1. Thông tin thành viên

- Họ tên: Đỗ Anh Hoàng (`AnhHoangDepTrai`)
- MSSV: 2A202604061
- Email: AnhHoangDepTrai@users.noreply.github.com
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): `3–6`
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`; QC khúc 3)

## 2. Phần việc phụ trách

- Ghi nhận và chuẩn hóa các quyết định khó của nhóm vào `QUYET_DINH.md`.
- Thực hiện QC/QA và chỉnh sửa bằng tay toàn bộ cuboid (Phase 1) và Track + `gid` (Phase 2) cho khúc frame `3–6`.
- Kiểm chéo khúc 3 (`Dang-Van-Ly`, frame `6–9`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đối chiếu nhãn độc lập và ghi chốt 3 quy tắc đầu tiên trong `QUYET_DINH.md` (`Truck` cho xe buýt, bỏ qua xe đạp dựng không người, giữ Track khi `Occluded`).
- **Phase 1 (cuboid):** Kiểm tra, căn khít 3 hình chiếu các xe đỗ (`gid 1..4`), xe buýt (`gid 5`), xe Van (`gid 6`), xe đạp (`gid 7`) và nhóm người đi bộ (`gid 8..18`) trong khúc `3–6`.
- **Kiểm chéo & sửa lỗi:** Phát hiện và yêu cầu sửa kích thước `Truck` bị ngắn (`7.6 m` → `9.5 m`) tại frame 6 của khúc 3.
- **Phase 2 (tracking & `gid`):** Giữ `CUBOID SHAPE` với `gid = 12` cho người đi bộ chỉ xuất hiện tại frame 3 và nối Track mượt qua frame gối `3` và `6`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Cần soi kỹ cả 3 hình chiếu cho vật chỉ xuất hiện đúng 1 frame ở ranh giới khúc (`gid 12` tại frame 3) và điền `gid` ngay trong `DETAILS` của `CUBOID SHAPE`.
