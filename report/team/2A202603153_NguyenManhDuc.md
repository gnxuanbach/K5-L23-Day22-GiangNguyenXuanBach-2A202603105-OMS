# Báo cáo cá nhân Day 22 OMS

**Họ tên:** Nguyễn Mạnh Đức  
**MSSV:** 2A202603153  
**Vai trò:** Người D — gán độc lập lần hai (CP2, buổi sáng, ca `class-a`)

## Phần việc phụ trách

Gán độc lập lần hai trên task CVAT riêng, bắt đầu từ ảnh trống (không upload `work_noisy.xml`), không mở XML hay job của Bách, Bảo, Gia trước khi export xong.

| Task CVAT | Ảnh | Loại nhãn |
|---|---|---|
| `class-a-GiangNguyenXuanBach-OMS-Duc` | `d22_wa08`, `wa11`, `wa13`, `wa15`, `wa17` | Box `person`, `child_seat`, `item` và thuộc tính seat, age, belt, `can_review` |
| `class-a-GiangNguyenXuanBach-Pose-Duc` | `d22_wa08`, `wa13`, `wa20` | Skeleton 17 điểm, thuộc tính `seat` |

Export CVAT for images 1.1 ở cấp task, đã bỏ khối `<meta>`, nộp tại `exports/before/parts/duc_oms.xml` và `exports/before/parts/duc_pose.xml`. Đây là bản đối chiếu cho reviewer, không ghép vào `exports/before/oms.xml` và `pose.xml`.

**Kết quả OMS:**

| Ảnh | Nhãn | Ghi chú |
|---|---|---|
| `d22_wa08` | `person` S5 adult; `child_seat` S3; `person` S3 child | Dây an toàn treo không dùng ở cả hai bên → `not_fastened` |
| `d22_wa11` | `person` S3 adult; `person` S5 adult | Người S5 bị cắt đầu ở mép phải ảnh; box ôm phần nhìn thấy |
| `d22_wa13` | `child_seat` S3; `person` S3 child; `item` S5 | Item là túi xách trên ghế S5 (249×226 px), không phải bộ phận xe |
| `d22_wa15` | `child_seat` S5; `person` S3 adult; `person` S5 child | |
| `d22_wa17` | `child_seat` S3; `person` S3 child; `child_seat` S5 | Ghế trẻ S5 trống vẫn gán theo guideline |

Tổng 14 box. Không dùng S1/S2. Cả 4 trẻ đều ngồi ghế trẻ nên `age=child`, `can_review=true`.

**Kết quả Pose:**

| Ảnh | Skeleton | Visible / occluded / outside | Mốc đầu ID 1–5 | Scope |
|---|---|---|---|---|
| `d22_wa08` | trẻ S3 | 12 / 5 / 0 | có | Đủ |
| `d22_wa08` | người lớn S5 | 14 / 1 / 2 | có | Đủ |
| `d22_wa13` | trẻ S3 | 15 / 2 / 0 | có | Đủ |
| `d22_wa20` | trẻ S5 | 14 / 3 / 0 | có | Đủ |

Không có người nào thiếu scope trong 3 ảnh pose. Ghế sơ sinh S3 ở `d22_wa20` trống nên không có skeleton.

## Đóng góp và kiểm chéo

- Gán lại 5 ảnh OMS và 3 ảnh pose từ ảnh gốc để reviewer (Ngọ Đức Trinh) có bản thứ hai đối chiếu với bản của Bách, Bảo, Gia.
- Tự kiểm bằng checker trước khi bàn giao, mở lại ảnh để kiểm các lỗi checker không bắt được (ghế của skeleton, box thiếu).

**Ca đã tự phát hiện và sửa trước khi bàn giao (bản 1 → bản 2):**

1. **Thiếu `can_review` trên box trẻ.** Bản 1 có 4 box `age=child` để `can_review=false` → checker báo 4 `R_CHILD_REVIEW_FLAG` (`d22_wa08`, `wa13`, `wa15`, `wa17`). Mở ảnh xác nhận cả 4 là trẻ ngồi ghế trẻ → giữ `age=child`, bật `can_review=true`.
2. **Skeleton gán sai ghế.** Checker không báo lỗi này. So vị trí skeleton với box OMS:
   - `d22_wa08`: skeleton người lớn áo đỏ nằm bên phải ảnh (x ≈ 548–859 px) nhưng để `seat=S3` → sửa thành S5. Trước khi sửa, ảnh có hai skeleton cùng S3 và không nối được với box người lớn S5.
   - `d22_wa20`: em bé ngồi ghế trẻ bên phải ảnh (x ≈ 622–794 px) nhưng để `seat=S3` → sửa thành S5.

**Ca cần reviewer lưu ý:**
- `d22_wa13`, trẻ S3 trong ghế sơ sinh: ảnh tối, vùng ngực khó nhìn. Chốt `belt=not_fastened`: không thấy dây chéo vai–hông ở vùng quan sát được, và dây an toàn của xe ở cả hai bên treo không dùng. Ghi lại để reviewer đối chiếu vì ảnh thiếu sáng.
- Bốn mục `R_PENDING` còn lại là do đã bật `can_review` cho trẻ, chờ reviewer xác nhận tuổi.

## Bằng chứng

| Ảnh | Mã annotation | Nội dung |
|---|---|---|
| `d22_wa08` | `2e0451039b057f52-b3` (trẻ S3), `-p2` (skeleton S5) | Bật `can_review`; skeleton S3 → S5 |
| `d22_wa13` | `a227a59d85cedf62-b2` (trẻ S3) | Bật `can_review`; belt ca khó |
| `d22_wa15` | `74ee075b719f8332-b3` (trẻ S5) | Bật `can_review` |
| `d22_wa17` | `1de5b86e08166adf-b2` (trẻ S3) | Bật `can_review` |
| `d22_wa20` | `693a2f20979fcd5f-p1` (skeleton S5) | Skeleton S3 → S5 |

Kết quả checker:

| Bản | Ảnh | Box | Skeleton | ERROR | REVIEW |
|---|---:|---:|---:|---:|---|
| Bản 1 | 6 | 14 | 4 | 0 | 4 × `R_CHILD_REVIEW_FLAG` |
| Bản 2 (nộp) | 6 | 14 | 4 | 0 | 4 × `R_PENDING` |

Lệnh chạy lại từ gốc fork (đã kích hoạt `.venv`, đã cài gói `class-a-student`):

```text
mkdir work/duc
cp exports/before/parts/duc_oms.xml work/duc/oms.xml
cp exports/before/parts/duc_pose.xml work/duc/pose.xml
python -m oms_lab normalize --input work/duc --manifest work/images.jsonl --out work/duc_norm
python -m oms_lab check --input work/duc_norm --out reports/duc --config config/lab.yaml
```

Kết quả: `reports/duc/issues.csv`. Commit: `8ea6d46` (thêm bản độc lập), `9499ca1` (chuyển vào `exports/before/parts/`).
