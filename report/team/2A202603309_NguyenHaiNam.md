# Báo cáo cá nhân — NguyenHaiNam-2A202603309

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hải Nam (`hainam08012004`)
- MSSV: 2A202603309
- Email: hainam08012004@users.noreply.github.com
- STT trong nhóm (khớp `1.json`): 1
- Khúc phụ trách (frame): `0–3`
- Vai trò trong nhóm: Trưởng nhóm (`TEAM.md`, ghép `tools/ghep.py`, nộp form Phase 1, quản lý repo; QC khúc 2)

## 2. Phần việc phụ trách

- Thiết lập repo nhóm, phân công 6 thành viên vào `TEAM.md` và chép bộ sổ từ `mau/` ra thư mục gốc.
- Chuẩn bị bản nháp hỗ trợ AI và gói dữ liệu để cả nhóm import vào CVAT 2.81.0 thực hiện QC/QA chỉnh sửa bằng tay.
- Gán, QC/QA toàn bộ cuboid (Phase 1) và Track + `gid 1..18` (Phase 2) cho khúc frame `0–3`.
- Chạy `tools/ghep.py` ghép Phase 1 & Phase 2 thành `nhom.json`, rà soát `khac_biet_p1.csv` / `khac_biet_p2.csv`, hoàn thiện `group_report.md`, chạy `tools/kiem_tra.py` và kiểm chéo khúc 2 (`AnhHoangDepTrai`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia gán độc lập frame 0 & 12, đề xuất quy ước phân loại `Truck` cho xe buýt (`gid 5`) và xử lý cao độ Z nửa sau chuỗi.
- **Phase 1 (cuboid):** Hoàn thiện cuboid khúc `0–3` (gồm 18 đối tượng xuất hiện trong khung hình và vùng 40 m).
- **Kiểm chéo & sửa lỗi:** Kiểm tra khúc `3–6` của thành viên 2, xác nhận tách đúng `gid 12` rời ở frame 3 và đồng bộ `Truck` dài `9.50 m`.
- **Phase 2 (tracking & `gid`):** Cấp `gid 1..18` ban đầu cho toàn nhóm vào `SO_ID.csv`, nối Track khúc `0–3`, ghép ra `nop_bai/p2/nhom.json` (19 Track, 0 lỗi).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

- Việc kết hợp bản nháp AI với bước QC/QA trên CVAT 3 hình chiếu giúp giảm sót vật ở vùng rìa 40 m nhưng vẫn đòi hỏi kiểm tra kỹ từng frame gối (`frame 3`) để tránh gãy Track khi ghép chuỗi.
