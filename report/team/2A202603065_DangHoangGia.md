# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Đặng Hoàng Gia
- **MSSV:** 2A202603065
- **Ca:** Sáng (`class-a`)
- **Vai trò:** Người C — Sửa Prelabel (`work_noisy.xml`)

## Phần việc phụ trách

- Thực hiện **CP2 (buổi sáng)**: sửa toàn bộ lỗi prelabel trong `work_noisy.xml` theo ảnh gốc và `docs/GUIDELINE.md` trên **OMS Job 3 & 4** gồm 10 ảnh: `d22_wa11`–`d22_wa20`.
- Không phụ trách gán Pose (Pose trên `d22_wa13`, `d22_wa20` do Hoàng Gia Bảo thực hiện).
- Các nhóm lỗi đã rà soát và sửa:
  - Vị trí ghế (`seat` theo `config/seat_maps/zoe_rear.json`: loại bỏ `S1`/`S2` nếu có, đối chiếu `S3`/`S4`/`S5` theo vị trí hông).
  - Kích thước box ôm sát phần nhìn thấy và cờ `occluded`.
  - Nhãn tuổi (`age=child` khi có căn cứ, bật `can_review=true` để xử lý `R_CHILD_REVIEW_FLAG`; loại bỏ búp bê gán nhầm `person`; giữ/gán `child_seat` kể cả khi ghế trống).
  - Trạng thái dây an toàn (`belt`: `fastened` / `not_fastened` / `unknown` theo bằng chứng nhìn thấy).
  - Nhãn `item` (loại bỏ bộ phận cố định của xe, ghi nhận item < 20 px nếu có).

## Đóng góp và kiểm chéo

- Tham gia calibration đầu giờ trên 4 ảnh `d22_c01`–`d22_c04` để thống nhất quy ước seat map và thuộc tính với nhóm.
- Bàn giao kết quả sửa OMS Job 3 & 4 cho **Ngọ Đức Trinh** (Reviewer) để đối chiếu với bản gán độc lập của **Nguyễn Mạnh Đức** (trên các ảnh giao nhau: `d22_wa11`, `d22_wa13`, `d22_wa15`, `d22_wa17`).
- **Một ca đã giải quyết:** Trên `d22_wa15.jpg`, `work_noisy.xml` ban đầu chỉ gán 2 box `person` đều ở mức `age=adult`, `can_review=false` và bỏ sót hoàn toàn `child_seat` ở `S5`. Sau khi đối chiếu ảnh gốc, mình đã giữ người lớn ở `S3` (`belt=not_fastened`), sửa trẻ ở `S5` sang `age=child`, bật `can_review=true`, và vẽ bổ sung `child_seat` ở `S5` (`[551, 210, 824, 633]`). Tương tự, các ảnh bỏ sót trẻ trong ghế trẻ (`d22_wa13`, `d22_wa17`, `d22_wa18`, `d22_wa20`) đều được bổ sung box `person` với `age=child` và `can_review=true`.

## Bằng chứng

- **Ảnh phụ trách:** `d22_wa11.jpg`–`d22_wa20.jpg` (OMS Job 3 & 4).
- **Tệp kết quả liên quan:**
  - `exports/before/parts/gia_oms.xml` (bản CVAT 1.1 XML cho 10 ảnh `d22_wa11`–`d22_wa20`, `24` box, chạy `oms_lab check --fail-on-confirmed-errors` đạt `0 ERROR`, `5 REVIEW` do `can_review=true` của 5 box trẻ)
  - `exports/before/oms.xml` (khi gộp cùng phần Job 1 & 2 của Bách và Bảo)
  - `exports/after/oms.xml` (bản cuối sau khi review cùng nhóm)
  - `qc/review_log.csv` (ghi nhận các lỗi prelabel / bất đồng liên quan tới `wa11`–`wa20`)
- **Ghi chú lỗi prelabel đã sửa từ `work_noisy.xml`:**
  - `d22_wa11.jpg`: sửa `seat=S1` → `S3` (lỗi `E_SEAT_LAYOUT`), bổ sung `person` bị thiếu ở `S5`, đặt `belt=not_fastened` cho cả 2 người.
  - `d22_wa12.jpg`: đổi thùng carton ở `S5` từ `person` → `item`; bổ sung `belt=unknown` bị thiếu cho `person` ở `S3` (`E_SCHEMA`).
  - `d22_wa13.jpg`: vẽ bổ sung `person` (`age=child`, `can_review=true`, `belt=unknown`) cho em bé trong `child_seat` ở `S3`.
  - `d22_wa14.jpg`: xóa 1 box `person` bị vẽ trùng ở `S3` (`R_DUP_SEAT`), đặt `belt=not_fastened`.
  - `d22_wa15.jpg`: đổi `person` ở `S5` từ `age=adult` → `child`, bật `can_review=true`, vẽ bổ sung `child_seat` ở `S5`, cập nhật `belt=not_fastened`.
  - `d22_wa16.jpg`: đổi túi/ba lô tối màu ở `S3` từ `person` → `item`.
  - `d22_wa17.jpg`: vẽ bổ sung `person` (`age=child`, `can_review=true`, `belt=not_fastened`) cho trẻ ngồi trên `child_seat` ở `S3`.
  - `d22_wa18.jpg`: vẽ bổ sung `person` (`age=child`, `can_review=true`, `belt=unknown`) cho em bé trong `child_seat` ở `S3`.
  - `d22_wa19.jpg`: đổi ba lô ở `S3` từ `person` → `item`; bổ sung `belt=not_fastened` bị thiếu cho `person` ở `S5` (`E_SCHEMA`).
  - `d22_wa20.jpg`: vẽ bổ sung `person` (`age=child`, `can_review=true`, `belt=not_fastened`) cho trẻ ngồi trên `child_seat` ở `S5`.
