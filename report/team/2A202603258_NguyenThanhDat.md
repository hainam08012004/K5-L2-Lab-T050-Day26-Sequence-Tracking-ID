# Báo cáo cá nhân — NguyenThanhDat-NGUYENTHANHDATHH

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thành Đạt (`NGUYENTHANHDATHH`)
- MSSV: 2A202603258
- Email: nguyenthanhdatvn2005@gmail.com
- STT trong nhóm (khớp `6.json`): 6
- Khúc phụ trách (frame): `17–24`
- Vai trò trong nhóm: Viết báo cáo (tổng hợp `report/team/group_report.md`; QC khúc 1)

## 2. Phần việc phụ trách

- Tổng hợp số liệu và hoàn thiện báo cáo nhóm `report/team/group_report.md` (nhắc mọi thành viên điền đủ MSSV).
- Thực hiện QC/QA và chỉnh sửa bằng tay toàn bộ cuboid (Phase 1) và Track + `gid` (Phase 2) cho khúc frame `17–24`.
- Kiểm chéo khúc 1 (`hainam08012004`, frame `0–3`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia hiệu chỉnh chuẩn nhóm và ghi nhận 3 ca khó nhất vào báo cáo tổng.
- **Phase 1 (cuboid):** QC/QA khúc `17–24`, hiệu chỉnh đáy khối bám sát mặt đường cục bộ khi cao độ Z tăng dần từ `frame 17` đến `24`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `0–3` của trưởng nhóm, xác nhận tách đúng 5 người đi bộ đứng gần nhau (`gid 8..12`) trên vỉa hè phải.
- **Phase 2 (tracking & `gid`):** Xử lý `Occluded (Q)` cho `gid 3` ở `frame 17–20` (bị xe Van che) và `gid 19` ở `frame 19`, đặt `Outside (O)` cho `gid 17` (frame 18), `gid 18` (frame 19), `gid 2` (frame 20), `gid 6` (frame 23).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/6.json`, `nop_bai/p2/goc/6.json`
- Bản sau sửa: `nop_bai/p1/6.json`, `nop_bai/p2/6.json`
- Ghi nhận khác: `report/team/group_report.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Ở khúc cuối (`frame 17–24`), nhiều vật vừa rời khỏi khung hình hoặc bị che khuất bởi xe Van ngược chiều nên kiểm tra bằng chế độ `Color by -> Instance` rất hữu ích để phát hiện Track đứt gãy.
