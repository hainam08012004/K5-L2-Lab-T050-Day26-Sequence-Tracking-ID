# Báo cáo cá nhân — DoThiKimOanh-2A202604034

## 1. Thông tin thành viên

- Họ tên: Đỗ Thị Kim Oanh (`DoThiKimOanhB22DCCN606`)
- MSSV: 2A202604034
- Email: 149oanh@gmail.com
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): `9–12`
- Vai trò trong nhóm: QC (`KIEM_CHEO.md`; QC khúc 5)

## 2. Phần việc phụ trách

- Điều phối ghi nhận biên bản kiểm chéo vòng tròn vào `KIEM_CHEO.md`.
- Thực hiện QC/QA và chỉnh sửa bằng tay toàn bộ cuboid (Phase 1) và Track + `gid` (Phase 2) cho khúc frame `9–12`.
- Kiểm chéo khúc 5 (`GBao294`, frame `12–17`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia hiệu chỉnh frame 0 & 12, đặc biệt kiểm tra các ca người đi bộ bị tán cây/cột che một phần ở frame 12.
- **Phase 1 (cuboid):** QC/QA và căn chỉnh hộp `Cyclist` (`gid 7`), `Van` (`gid 6`), xe đỗ và người đi bộ khúc `9–12`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `12–17` của thành viên 5, phát hiện thiếu `Pedestrian` `gid 13` ở frame 12 và xác nhận bổ sung hoàn chỉnh.
- **Phase 2 (tracking & `gid`):** Kiểm tra `Outside (O)` cho `gid 8` sau frame 11 và trạng thái `Occluded (Q)` cho `gid 4` từ frame 11–12.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Kiểm chéo theo vòng tròn kết hợp `khac_biet_p1.csv` giúp phát hiện rất nhanh các ca thiếu vật ở frame gối nhau.
