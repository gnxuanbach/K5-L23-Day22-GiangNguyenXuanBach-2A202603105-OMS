# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Giang Nguyễn Xuân Bách
- **MSSV:** `2A202603105`
- **Vai trò:** Setup môi trường + Người A (Gán ảnh trống nhóm 1)

## Phần việc phụ trách

- **Cài đặt môi trường & gói đề:** Tạo môi trường `.venv`, chạy `pytest` và `preflight`, giải nén và cài đặt gói ca sáng `class-a-student` (`install-pack`) sinh ra `qc/pack_manifest.jsonl` cho 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg`.
- **Gán nhãn OMS (Job 1):** Gán box (`person`, `child_seat`, `item`) và các thuộc tính (`seat`, `age`, `belt`, `can_review`, `occluded`) cho 5 ảnh trống `d22_wa01.jpg`–`d22_wa05.jpg` trên CVAT local theo seat map `zoe_rear_v1`.
- **Gán nhãn Pose 17 (Pose Job 1):** Gán skeleton 17 điểm (ID `1–17` theo phía ảnh, thuộc tính `seat` khớp với box OMS) cho 4 ảnh `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`.

## Đóng góp và kiểm chéo

- Thực hiện kiểm tra sơ bộ `work_noisy.xml` giúp Người C nắm các lỗi schema ban đầu (`E_SEAT_LAYOUT` ở `d22_wa11.jpg`, thiếu `belt` ở `d22_wa12.jpg` và `d22_wa19.jpg`, `R_DUP_SEAT` ở `d22_wa14.jpg`).
- Tự chạy checker `oms_lab normalize` và `oms_lab check` trên phần export của mình (`exports/before/parts/bach_oms.xml` và `exports/before/parts/bach_pose.xml`), xác nhận **0 ERROR** (5 ảnh, 7 box, 5 pose).
- **Ca đã xử lý / ghi nhận để review:** Phát hiện 2 cảnh báo `R_CHILD_REVIEW_FLAG` tại `d22_wa03.jpg` (`9a8d59567e9aa209-b2`) và `d22_wa04.jpg` (`7fceb871ac636a18-b2`) do box trẻ (`age=child`) chưa bật `can_review=true`; đã bàn giao lại để Reviewer (Ngọ Đức Trinh) đối chiếu ảnh gốc và bật `can_review=true` trước khi chốt `exports/after/`.

## Bằng chứng

- Tệp export phần việc cá nhân: `exports/before/parts/bach_oms.xml`, `exports/before/parts/bach_pose.xml`.
- Kết quả tự kiểm checker: `5 images, 7 boxes, 5 poses, 0 ERROR, 2 REVIEW` (`R_CHILD_REVIEW_FLAG` tại `d22_wa03.jpg` và `d22_wa04.jpg`).
- Manifest gói đề: `qc/pack_manifest.jsonl`.
