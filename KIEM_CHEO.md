# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | AnhHoangDepTrai (2) → Dang-Van-Ly (3) | 6 | `Truck` (`gid 5`) | Chiều dài khối ở frame gối ước lượng `7.6 m`, lệch quá 15% so với chuẩn `9.5 m` ở khúc 2 | Đã sửa thành `9.50 m` khớp chuẩn `QUYET_DINH.md` |
| Phase 1 | DoThiKimOanhB22DCCN606 (4) → GBao294 (5) | 12 | `Pedestrian` (`gid 13`) | Sót người đi bộ áo trắng bị tán cây che nhẹ ở góc phải xa tại frame 12 (`chỉ người 4 gán`) | Đã bổ sung khối ở `nop_bai/p1/5.json` và khớp `khac_biet_p1.csv` = 0 |
| Phase 1 | GBao294 (5) → NGUYENTHANHDATHH (6) | 17–20 | `Car` (`gid 3`) | Kiểm tra tọa độ cao độ `z` khi mặt đường dốc lên từ frame 17 trở đi | Đã hiệu chỉnh đáy khối theo mặt đường cục bộ từng frame |
| Phase 1 | NGUYENTHANHDATHH (6) → hainam08012004 (1) | 0–3 | `Pedestrian` (`gid 8..12`) | Kiểm tra 5 người đi bộ đứng sát nhau bên vỉa hè phải đảm bảo không gộp chung 1 khối | Đã xác nhận tách đủ 5 khối riêng `0.6 × 0.6 × 1.75 m` |
| Phase 2 | hainam08012004 (1) → AnhHoangDepTrai (2) | 3 | `Pedestrian` (`gid 12`) | Kiểm tra khối 1-frame tại frame 3 đã điền đúng `gid = 12` trong `CUBOID SHAPE` | Đã xác nhận nối liền mạch thành 1 Track ở `nhom_p2.json` |
| Phase 2 | Dang-Van-Ly (3) → DoThiKimOanhB22DCCN606 (4) | 9–12 | `Car` (`gid 4`), `Pedestrian` (`gid 13`) | Kiểm tra trạng thái `Occluded (Q)` khi bị che tại frame 9, 11, 12 và chuyển giao `gid` sang người 5 | Đã bật `occluded = true` và giữ nguyên `gid` xuyên suốt |
