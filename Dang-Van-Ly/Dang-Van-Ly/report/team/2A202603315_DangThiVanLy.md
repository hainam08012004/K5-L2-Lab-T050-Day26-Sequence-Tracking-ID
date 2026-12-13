# Báo cáo cá nhân — DangThiVanLy-2A202603315

## 1. Thông tin thành viên

- Họ tên: Đặng Thị Vân Ly (`Dang-Van-Ly`)
- MSSV: 2A202603315
- Email: Dang-Van-Ly@users.noreply.github.com
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): `6–9`
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`; QC khúc 4)

## 2. Phần việc phụ trách

- Quản lý và đối soát danh sách `gid` trong `SO_ID.csv` bảo đảm liên tục, không trùng lặp.
- Thực hiện QC/QA và chỉnh sửa bằng tay toàn bộ cuboid (Phase 1) và Track + `gid` (Phase 2) cho khúc frame `6–9`.
- Kiểm chéo khúc 4 (`DoThiKimOanhB22DCCN606`, frame `9–12`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia hiệu chỉnh, thống nhất quy ước điền `gid` cho vật 1-frame tại ranh giới khúc.
- **Phase 1 (cuboid):** QC/QA và điều chỉnh chuẩn kích thước `Truck` (`9.50 × 2.52 × 2.90 m`) và độ khít các xe/người đi bộ ở khúc `6–9`.
- **Kiểm chéo & sửa lỗi:** Khắc phục lỗi kích thước `Truck` tại frame 6 sau khi thành viên 2 kiểm chéo; rà soát khúc `9–12` của thành viên 4.
- **Phase 2 (tracking & `gid`):** Kiểm tra `Occluded (Q)` cho `gid 13` ở frame 9 và xác nhận chuyển giao `gid` đầy đủ sang khúc 4.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `QUYET_DINH.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Quản lý `SO_ID.csv` rõ ràng theo frame đầu/frame cuối giúp tránh nhầm lẫn `gid` khi nhiều người đi bộ xuất hiện gần nhau trên vỉa hè.
