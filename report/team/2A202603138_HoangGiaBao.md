# Báo cáo cá nhân Day 22 OMS

**Họ tên:** Hoàng Gia Bảo  
**MSSV:** 2A202603138  
**Vai trò:** Người B — CP2, Buổi sáng  

---

## Phần việc phụ trách

### OMS Job 2 — Ảnh trống (`prelabel=none`)

Gán nhãn OMS từ đầu cho 5 ảnh: `d22_wa06`, `d22_wa07`, `d22_wa08`, `d22_wa09`, `d22_wa10`.

- Camera: `sviro_zoe_rear` — chỉ quan sát được S3 (trái ảnh), S4 (giữa), S5 (phải ảnh). S1 và S2 không hiển thị, không gán.
- Với mỗi ảnh: vẽ box `person` cho từng người nhìn thấy, đặt đúng `seat` (S3/S4/S5), `age` (adult/child), `belt` (fastened/not_fastened/unknown), bật `can_review` nếu `age=child`.
- Vẽ box `child_seat` cho ghế trẻ em nếu có, kể cả ghế trống.
- Vẽ box `item` nếu có đồ vật đủ cỡ (cạnh ngắn ≥ 20 px), không gán bộ phận cố định của xe.
- `wa06`, `wa07`, `wa10`: chỉ OMS, không pose (`pose_required=false`).
- `wa08`, `wa09`: OMS + gán pose ở Pose Job 2.

**Kết quả OMS theo ảnh:**

| Ảnh | Nhãn gán | Chi tiết |
|---|---|---|
| `d22_wa06` | 1 × `child_seat` S3 | Ghế trẻ trống, không có người |
| `d22_wa07` | 1 × `child_seat` S3 | Ghế trẻ trống, không có người |
| `d22_wa08` | 1 × `child_seat` S3, 1 × `person` S5 adult, 1 × `person` S3 child | Người lớn S5 `belt=not_fastened`; trẻ S3 `belt=not_fastened`, `can_review=true` |
| `d22_wa09` | 1 × `person` S5 adult | `belt=unknown` — dây đai không quan sát được rõ |
| `d22_wa10` | 1 × `item` S3, 1 × `item` S5 | Không có người |

### Pose Job 2

Gán skeleton 17 điểm cho từng người đủ điều kiện scope trên 4 ảnh:  
`d22_wa08`, `d22_wa09`, `d22_wa13`, `d22_wa20`.

- Mỗi person: 1 skeleton, thuộc tính `seat` khớp với box OMS của người đó.
- Trạng thái từng điểm: `visible` (±5 px), `occluded` (±20 px, còn căn cứ suy), `outside` (ra ngoài ảnh hoặc không suy được).
- Điểm `outside` không đặt tọa độ giả tại (0,0) — cờ `outside=1` là trạng thái, checker bỏ qua tọa độ.
- Scope tối thiểu: ≥ 6/17 điểm `visible` **và** ít nhất 1 mốc đầu (ID 1–5) `visible` hoặc `occluded`.

**Kết quả Pose theo ảnh:**

| Ảnh | Skeleton | `seat` | Mốc đầu visible/occluded | Ghi chú |
|---|---|---|---|---|
| `d22_wa08` | Person S3 (trẻ) | S3 | ID 1,2,4 visible; ID 3 occluded | Đủ scope |
| `d22_wa08` | Person S5 (người lớn) | S5 | ID 1,2,3,5 visible | Đủ scope |
| `d22_wa09` | — | — | — | Đầu người bị cắt hoàn toàn ra ngoài ảnh, ID 1–4 outside, không đủ scope, không gán skeleton |
| `d22_wa13` | Person S3 | S3 | ID 1,2,3,4 visible | Đủ scope |
| `d22_wa20` | Person S5 | S5 | ID 1,2,3,5 visible | Đủ scope |

---

## Đóng góp và kiểm chéo

- Gán OMS độc lập cho `d22_wa06`–`d22_wa10` (ảnh trống, không dùng prelabel).
- Gán pose độc lập lần hai trên `d22_wa08` — giữ export riêng, không xem bản lượt 1 trước khi gán xong.
- Gán pose trên `d22_wa13`, `d22_wa20`.
- Kiểm chéo: đối chiếu seat map `zoe_rear_v1`; xác nhận không gán S1/S2; báo review khi gặp 2 `person` cùng seat.

**Ca khó đã xử lý:**
- `d22_wa08`: trẻ ngồi trên `child_seat` S3 — gán `age=child`, `can_review=true`. Người lớn S5 `belt=not_fastened` vì không thấy dây chéo vai–hông.
- `d22_wa09` pose: đầu người bị cắt ra ngoài ảnh, ID 1–4 đều `outside`, không đủ điều kiện scope tối thiểu — quyết định không gán skeleton, ghi nhận vào report.

---

## Bằng chứng

| Ảnh | Việc | File |
|---|---|---|
| `d22_wa06`–`d22_wa10` | OMS Job 2 | `exports/before/oms.xml` — job id 16, frame 0–4 |
| `d22_wa08`, `wa13`, `wa20` | Pose Job 2 | `exports/before/pose.xml` — job id 17, frame 0–3 |

## Kết quả checker (before)

```
n_images=7  n_boxes=16  n_poses=8  n_error=0  n_review=5
```

| rule_id | severity | Ảnh | Mô tả | Quyết định |
|---|---|---|---|---|
| `R_PENDING` | REVIEW | `d22_wa08` | `can_review=true` trên `person` S3 child | Hợp lệ — trẻ ngồi trên child_seat, cần reviewer xác nhận tuổi |
| `R_DUP_SEAT` | REVIEW | `d22_wa08` S3 | `person` child và `child_seat` cùng S3 | Hợp lệ theo guideline — `child_seat` và `person` cùng seat là bình thường |
| `R_DUP_SEAT` | REVIEW | `d22_wa08` S5 | Checker báo trùng uid | Artifact của checker, chỉ có 1 `person` S5 trong XML |
| `R_DUP_SEAT` | REVIEW | `d22_wa09` S5 | Checker báo trùng uid | Artifact của checker, chỉ có 1 `person` S5 trong XML |

**0 ERROR — annotation đạt yêu cầu nộp.**

Log đầy đủ: `reports/before/issues.csv`
