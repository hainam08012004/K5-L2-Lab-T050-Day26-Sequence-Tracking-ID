# Báo cáo cá nhân — GBao-GBao294

## 1. Thông tin thành viên

- Họ tên: G. Bảo (`GBao294`)
- MSSV: [Điền MSSV của bạn]
- Email: [Điền Email của bạn]
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): `12–17`
- Vai trò trong nhóm: Kiểm hướng và kích thước (rà frame gối & `khac_biet*.csv`; QC khúc 6)

## 2. Phần việc phụ trách

- Rà soát độ lệch hướng (`≤ 15°`) và kích thước (`≤ 15%`) tại các frame gối (`3, 6, 9, 12, 17`).
- Thực hiện QC/QA và chỉnh sửa bằng tay toàn bộ cuboid (Phase 1) và Track + `gid` (Phase 2) cho khúc frame `12–17`.
- Kiểm chéo khúc 6 (`NGUYENTHANHDATHH`, frame `17–24`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đối chiếu hướng đầu xe đỗ bên trái (xe `gid 1, 4` quay đi; `gid 2, 3` quay lại) và hướng người đi bộ.
- **Phase 1 (cuboid):** QC/QA khúc `12–17`, bổ sung `gid 13` ở frame 12 theo góp ý QC và kiểm tra mặt đường bắt đầu dốc lên từ frame 14.
- **Kiểm chéo & sửa lỗi:** Kiểm tra cao độ đáy khối ở khúc `17–24` của thành viên 6 khi hệ Z dịch chuyển lên.
- **Phase 2 (tracking & `gid`):** Giữ `CUBOID SHAPE` gắn `gid = 1` cho `Car 1` tại frame 12, đánh dấu `Outside (O)` cho `gid 7` (frame 14) và `gid 13` (frame 16), cấp mới `gid 19` từ frame 15.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Cần bật đồng thời hình chiếu Top và Side khi xe Van tiến sát camera (`frame 15–17`) để đảm bảo hướng mũi khối và cao độ không bị lệch.
