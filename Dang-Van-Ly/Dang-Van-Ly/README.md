# Hướng dẫn phần việc — Dang-Van-Ly (STT 3)

## 1. Thông tin phân công của bạn

- **Nick GitHub:** `Dang-Van-Ly`
- **STT trong nhóm (khớp tên file `<số>.json`):** `3`
- **Khúc frame phụ trách (CVAT 0–24):** `6–9`
- **Vai trò chính:** Giữ sổ ID (quản lý SO_ID.csv: gid, lớp, mô tả, frame đầu/cuối)
- **Phần việc QC/QA kiểm chéo cho bạn khác:** STT 4 — DoThiKimOanhB22DCCN606 (frame 9–12)

---

## 2. Yêu cầu bắt buộc về tận dụng AI & QC/QA chỉnh sửa bằng tay

Gói này đã chuẩn bị sẵn **bản nháp gán nhãn hỗ trợ bằng AI** cho khúc frame `6–9` của bạn. Theo yêu cầu của giảng viên và quy định liêm chính của nhóm:
1. **KHÔNG được nộp nguyên bản nháp mà chưa kiểm tra.** Bạn **BẮT BUỘC** phải mở trên **CVAT 2.81.0**, thực hiện **QC/QA từng frame** bằng mắt thường và **chỉnh sửa trực tiếp bằng tay** mọi điểm chưa khít (vị trí, kích thước, hướng mũi khối, cao độ chạm đất, lớp, `occlusion`, `truncated`, `uncertain`, `gid`, `Occluded`, `Outside`).
2. Giải thích được lý do gán nhãn/chỉnh sửa trong khúc của mình khi giảng viên hỏi đáp.

---

## 3. Các bước thao tác QC/QA trên CVAT 2.81.0

1. Khởi động CVAT 2.81.0 (`http://localhost:8080`).
2. **QC/QA Phase 1 (Cuboid):**
   - Vào **Tasks → + → Create from backup**, chọn tệp `cvat_draft_p1_3.zip` có sẵn trong thư mục này.
   - Kiểm tra từng frame trong khúc `6–9` trên cả **3 hình chiếu (Top, Side, Front)** và đối chiếu **ảnh camera**:
     - Đủ mọi vật nhìn thấy trong ảnh camera, cách xe ≤ 40 m, có ≥ 10 điểm LiDAR.
     - Đáy khối chạm mặt đường (không lơ lửng, không ăn xuống đất), hướng mũi khối đúng chiều đầu xe / mặt người.
     - Đúng 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`) và đúng thuộc tính `occlusion`, `truncated`, `uncertain` (để trống `gid`).
   - Nhấn `Ctrl+S` lưu, mở menu task → **Backup Task**, tải `.zip` về giải nén ngoài repo để lấy `annotations.json`, chép vào:
     - `nop_bai/p1/3.json` (bản bạn đã QC/QA chỉnh sửa)
     - `nop_bai/p1/goc/3.json` (bản gốc cá nhân của bạn trước kiểm chéo vòng tròn)
3. **QC/QA Phase 2 (Tracking & `gid`):**
   - Vào **Tasks → + → Create from backup**, chọn tệp `cvat_draft_p2_3.zip`.
   - Bật **Color by → Instance** và tua toàn bộ khúc `6–9` để kiểm tra không bị đổi màu / nhảy ID / vỡ Track, kiểm tra đúng `gid` theo `SO_ID.csv`.
   - Nhấn `Ctrl+S`, **Backup Task** lấy `annotations.json` chép vào `nop_bai/p2/3.json` và `nop_bai/p2/goc/3.json`.

### Lưu ý kỹ thuật riêng cho khúc `6–9`:
- Khúc `6–9` gồm frame gối `6` (với STT 2) và `9` (với STT 4).
- Soi kỹ xe buýt (`gid 5`, lớp `Truck`, dài `9.50 m`) và xe đạp (`gid 7`, `Cyclist`) di chuyển ngược chiều.
- Kiểm tra `gid 13` bị che tại `frame 9` (`Occluded (Q)`), `gid 10` rời khỏi khung hình sau `frame 7` (`Outside (O)` ở frame 8) và `gid 9` rời sau `frame 8`.

---

## 4. Điền Mã sinh viên (MSSV) vào Report tổng & Báo cáo cá nhân (BẮT BUỘC)

Trước khi gửi lại cho nhóm trưởng (`hainam08012004`), bạn **BẮT BUỘC** điền đầy đủ thông tin của mình:
1. Mở **`TEAM.md`** → điền **Họ tên đầy đủ, MSSV, Email** của bạn vào dòng **STT 3**.
2. Mở **báo cáo tổng `report/team/group_report.md`** → điền **MSSV của bạn** vào bảng thành viên ở **Mục 1** (thay cho `[Điền MSSV]`).
3. Mở tệp báo cáo cá nhân **`report/team/DIENMSSV3_DangVanLy.md`**:
   - Điền **MSSV, Email**, cập nhật những lỗi thực tế bạn đã phát hiện & chỉnh sửa bằng tay khi QC/QA.
   - Đổi tên tệp thành đúng chuẩn **`<MSSV>_<HoTen>.md`** (không dấu, không khoảng trắng, ví dụ `B22DCCN606_DoThiKimOanh.md`).

---

## 5. Kiểm chéo QC/QA cho thành viên khác & Nộp bài

1. Đối chiếu khúc của **STT 4 — DoThiKimOanhB22DCCN606 (frame 9–12)** (so sánh tại frame gối nhau và kiểm tra lỗi theo `GUIDELINE.md`), ghi nhận lỗi + trạng thái đã sửa vào **`KIEM_CHEO.md`**.
2. Gửi lại cho nhóm trưởng (`hainam08012004`) các tệp bạn đã hoàn thiện:
   - `nop_bai/p1/3.json` và `nop_bai/p1/goc/3.json`
   - `nop_bai/p2/3.json` và `nop_bai/p2/goc/3.json`
   - File báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md`
   - Thông tin MSSV của bạn để cập nhật vào `TEAM.md` và báo cáo tổng `report/team/group_report.md` (cùng các dòng bạn cập nhật trong `QUYET_DINH.md` / `SO_ID.csv` / `KIEM_CHEO.md` nếu thuộc vai trò của bạn).
3. Sau khi nhóm trưởng ghép xong và push lên repo public của nhóm, **từng thành viên tự mở link repo bằng tài khoản cá nhân để nộp lên LMS trước deadline**.
