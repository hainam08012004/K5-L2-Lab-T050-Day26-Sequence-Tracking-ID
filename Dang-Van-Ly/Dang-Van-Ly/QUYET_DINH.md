# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0, 12 — Xe buýt trắng-đỏ (`gid 5`) | Xe buýt cỡ lớn gán `Van` hay `Truck` và kích thước chiều dài bao nhiêu khi LiDAR chỉ quét được mặt sau? | Gán lớp `Truck` (vì `Van` chỉ gồm minibus cỡ nhỏ/xe thùng nhỏ). Căn theo mặt sau `dy ≈ 2.52 m`, cao `2.90 m`, thống nhất chiều dài chuẩn `9.50 m` hướng `+x` (`yaw = 0.0`). | AnhHoangDepTrai |
| 2 | Frame 0–18 — Xe đạp dựng bên gốc cây vỉa hè phải | Có gán nhãn `Cyclist` cho xe đạp dựng cạnh cây không? | Không gán, theo `GUIDELINE.md` mục 1 ("xe đạp dựng không người" không thuộc lớp `Cyclist`). | AnhHoangDepTrai |
| 3 | Frame 4, 9 (`gid 13`), 11–16 (`gid 4`), 17–20 (`gid 3`), 19 (`gid 19`) | Vật bị che khuất hoàn toàn tạm thời bởi xe Van / cột / cây có tách Track mới không? | Giữ nguyên 1 Track và 1 `gid` xuyên suốt; bật thuộc tính `occluded = true` (nút `Occluded (Q)` trên CVAT) tại các frame 0 điểm và đặt `occlusion = 2`. | AnhHoangDepTrai |
| 4 | Frame 14–24 — Cao độ mặt đường (`z`) | Hệ tọa độ Z của point cloud dịch dần lên ở nửa cuối chuỗi (`-1.75 m` lên `+0.85 m`), đặt `z` thế nào? | Đo `z` mặt đường cục bộ tại vị trí `(x, y)` của từng vật trong từng frame để đáy khối luôn chạm mặt đường, không lơ lửng hoặc lún. | hainam08012004 |
| 5 | Frame 3 (`gid 12`), Frame 12 (`gid 1`) | Vật chỉ xuất hiện đúng 1 frame ở ranh giới khúc người 2 và người 5 xử lý Phase 2 thế nào? | Giữ dạng `CUBOID SHAPE` trên CVAT, mở `DETAILS` điền đúng `gid` chung (`12` và `1`) để `tools/ghep.py --track` tự ghép thành 1 Track liên tục. | Dang-Van-Ly |
| 6 | Toàn chuỗi — Quy trình tận dụng AI & QC/QA | Nhóm dùng AI hỗ trợ tạo bản nháp rồi kiểm tra thế nào? | Mọi thành viên bắt buộc import bản nháp vào CVAT 2.81.0, tự QC/QA từng frame qua 3 hình chiếu và ảnh camera, chỉnh sửa trực tiếp bằng tay các khối lệch/nhầm lớp/thuộc tính rồi mới xuất nộp. | hainam08012004 |
