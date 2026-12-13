# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: T050 (K5-L2)
- Số thành viên: 6
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

| STT | Họ tên / GitHub                            | MSSV        | Khúc (frame) | Vai trò                 |
| --: | ------------------------------------------ | ----------- | ------------ | ----------------------- |
|   1 | Nguyễn Hải Nam (`hainam08012004`)          | 2A202603309 | 0–3          | Trưởng nhóm             |
|   2 | Đỗ Anh Hoàng (`AnhHoangDepTrai`)           | 2A202604061 | 3–6          | Giữ guideline           |
|   3 | Đặng Thị Vân Ly (`Dang-Van-Ly`)            | 2A202603315 | 6–9          | Giữ sổ ID               |
|   4 | Đỗ Thị Kim Oanh (`DoThiKimOanhB22DCCN606`) | 2A202604034 | 9–12         | QC                      |
|   5 | G. Bảo (`GBao294`)                         | [Điền MSSV] | 12–17        | Kiểm hướng & kích thước |
|   6 | Nguyễn Thành Đạt (`NGUYENTHANHDATHH`)      | 2A202603258 | 17–24        | Viết báo cáo            |

## 2. Quy trình phối hợp và hiệu chỉnh

- Nhóm tổ chức chia việc theo đúng bảng 6 người (`0–3`, `3–6`, `6–9`, `9–12`, `12–17`, `17–24`, gối 1 frame giữa hai khúc kề nhau), kết hợp hỗ trợ AI tạo bản nháp ban đầu sau đó từng thành viên trực tiếp import vào **CVAT 2.81.0** để **QC/QA và chỉnh sửa bằng tay** qua 3 hình chiếu (Top, Side, Front) cùng ảnh camera.
- Trong bước hiệu chỉnh frame 0 và frame 12, nhóm đối chiếu 19 đối tượng chính trong vùng 40 m (`4 Car`, `1 Van`, `1 Truck`, `1 Cyclist`, `12 Pedestrian`) và thống nhất 6 quy ước vào [QUYET_DINH.md](../../QUYET_DINH.md): phân loại xe buýt lớn là `Truck` dài `9.50 m`, không gán xe đạp dựng cạnh cây, giữ nguyên Track qua frame `Occluded (Q)` khi bị che hoàn toàn, căn cao độ `z` theo mặt đường cục bộ ở nửa cuối chuỗi (`frame 14–24`), và giữ `CUBOID SHAPE` có `gid` cho vật chỉ xuất hiện 1 frame tại ranh giới khúc.

## 3. Số liệu bất đồng trước và sau xử lý

Số liệu từ công cụ `tools/ghep.py` ở lần ghép trên bản gốc `goc/` (trước kiểm chéo) và trên bản sau khi nhóm QC/QA chỉnh sửa:

| Phase                        | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất                                                                                   |
| ---------------------------- | -----------------------: | --------------------: | --------------------------------------------------------------------------------------------------------- |
| Phase 1 (`khac_biet_p1.csv`) |                        2 |                     0 | Lệch kích thước xe buýt (`Truck`) ở frame 6 và sót người đi bộ bị che (`Pedestrian`) ở frame 12           |
| Phase 2 (`khac_biet_p2.csv`) |                        0 |                     0 | Rà soát gán `gid` cho vật 1-frame tại ranh giới khúc (`frame 3`, `frame 12`) và trạng thái `Occluded (Q)` |

## 4. Ba ca khó nhất

1. **Frame 0–24, Xe buýt trắng-đỏ (`gid 5`, lớp `Truck`):** LiDAR chỉ thu được mặt sau và góc cạnh của xe buýt (`dx` quan sát được dưới `1.5 m`). Ban đầu giữa khúc 2 và khúc 3 ước lượng chiều dài khác nhau (`7.6 m` so với `9.5 m`). Nhóm đối chiếu ảnh camera và chuẩn `Truck` (`≥ 6 m`), chốt chiều dài cố định `9.50 × 2.52 × 2.90 m` và căn mặt sau khớp tuyệt đối với đám điểm.
2. **Frame 17–20 (`gid 3`, Mercedes SLK) và Frame 11–16 (`gid 4`, hatchback xa):** Xe Van (`gid 6`) chạy ngược chiều chắn hoàn toàn tia LiDAR chiếu tới 2 xe đỗ sát lề trái khiến số điểm giảm về `0`. Nhóm thống nhất không tách Track mới mà giữ nguyên `gid 3` và `gid 4`, đánh dấu `Occluded (Q)` (`occluded = true`, `occlusion = 2`) tại các frame bị che khuất hoàn toàn.
3. **Frame 14–24, Độ dốc mặt đường tăng dần theo trục Z:** Cao độ mặt đường trong file `.pcd` tăng từ `-1.75 m` lên `+0.85 m`. Nếu giữ `z` cố định sẽ làm khối bị lún xuống đất. Nhóm chốt đo `z` nền cục bộ xung quanh từng vật ở từng frame để đáy khối luôn chạm mặt đường.

## 5. Tổng hợp đóng góp

- **Tổng kết toàn chuỗi đã ghép:** `nop_bai/p1/nhom.json` gồm **321 cuboid**, `nop_bai/p2/nhom.json` gồm **19 Track (`gid 1..19`)**, không còn lỗi sai lệch kích thước (>15%), hướng (>15°), lớp hay đứt/trùng `gid` (`khac_biet_p1.csv` = 0 dòng, `khac_biet_p2.csv` = 0 dòng).
- **Công cụ tự kiểm tra (`tools/kiem_tra.py`):** đạt `0 lỗi, 0 cảnh báo` ở cả Phase 1 và Phase 2 (nhóm 6 người).
- Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Bổ sung quy ước rõ hơn cho **xe buýt cỡ lớn** (xác nhận dùng `Truck` và kích thước dài tham khảo `9–10 m` khi chỉ nhìn thấy mặt sau).
- Nhắc trước trong guideline về hiện tượng **trôi cao độ mặt đường `z`** ở nửa sau chuỗi frame để các bạn gán khúc sau kiểm tra kỹ hình chiếu hông (`Side`) và hình chiếu trước (`Front`).
- Quy định danh sách kiểm tra (checklist) riêng cho các vật chỉ xuất hiện **1 frame ở ranh giới khúc** khi chuyển sang Phase 2 (giữ `CUBOID SHAPE` và điền `gid` trong `DETAILS`).
