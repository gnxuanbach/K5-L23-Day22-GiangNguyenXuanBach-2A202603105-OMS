# Báo cáo cá nhân Day 22 OMS

**Họ tên:** Ngọ Đức Trinh  
**MSSV:** 2A202603088  
**Vai trò:** Người E, reviewer và bàn giao (CP3 và CP4, ca `class-a`)

## Phần việc phụ trách

Đối chiếu bản gán lần 1 với bản gán độc lập lần 2 của Đức, chốt bản `exports/after`, ghi review log và QC 4, rồi hoàn thiện báo cáo nhóm và nộp bài. Tôi không gán lần đầu ảnh nào.

| Hạng mục | Phạm vi | Loại nhãn |
|---|---|---|
| Review Pose | `d22_wa01`, `wa03`, `wa04`, `wa05`, `wa08`, `wa09`, `wa13`, `wa20` | Skeleton 17 điểm, thuộc tính `seat`, trạng thái visible / occluded / outside |
| Review OMS | `d22_wa01` đến `d22_wa20` | Box `person`, `child_seat`, `item` và thuộc tính seat, age, belt, `can_review` |
| Hồ sơ QC | `qc/review_log.csv`, `qc/qc_form.csv` | Review log, phiếu QC 8 mục, quyết định bàn giao |

Pose chốt trên task CVAT local, tải bản nháp gộp lên, sửa trực tiếp trên ảnh rồi export CVAT for images 1.1 (tắt Save images) thành `exports/after/pose.xml`.

## Đóng góp và kiểm chéo

- Kiểm chéo Pose giữa Bảo (bản 1) và Đức (bản 2) ở `d22_wa08`, `wa13`, `wa20`: so từng điểm bằng script riêng, lọc các điểm lệch quá 20 px hoặc khác trạng thái, rồi vẽ ảnh chồng hai bản để xem bằng mắt.
- Chốt ba quy ước chung cho các ca lệch, áp dụng cả cho ảnh của Bách (`wa01`, `wa03`, `wa04`) để cả bộ nhất quán:
  1. Tai bị đầu che nhưng vẫn ước lượng được vị trí → `occluded`, không để `outside`.
  2. Hông bị tay hoặc vật che → `occluded`.
  3. Cổ tay và cổ chân đặt tại khớp: cổ tay ở chỗ bàn tay nối cẳng tay (mép tay áo), cổ chân ở chỗ bàn chân nối cẳng chân, không đặt trên mu bàn tay hoặc trên giày.
- Bản `after` được dựng từ bản gốc của người gán (`wa01`, `wa03`, `wa04` từ Bách, `wa08`, `wa13`, `wa20` từ Đức) rồi sửa tay trên ảnh. Tổng cộng 28 điểm được dịch hoặc đổi trạng thái (so với `exports/before/pose.xml`).
- Giữ nguyên `d22_wa05` và `d22_wa09` không có skeleton, ghi lý do trong review log: wa09 ngoài scope (đầu bị cắt), wa05 chưa xác nhận có người.

**Ca đã giải quyết:** `d22_wa08`, trẻ ở S3 và người lớn ở S5. Hai bản lệch nhau ở tai (outside so với occluded), hông (visible so với occluded), cổ tay (lệch 26 đến 41 px) và cổ chân (lệch 21 đến 25 px). Tôi mở ảnh kiểm: tai bị đầu che vẫn ước lượng được, tay đặt trên đùi che hông, cổ tay đặt tại mép tay áo. Áp ba quy ước trên, chuyển các điểm tương ứng sang `occluded` và dịch cổ tay, cổ chân về đúng khớp. Các ca còn lại (`wa13`, `wa20`) xử lý theo cùng quy ước. Ở `wa20` còn đổi khuỷu phải từ occluded sang visible vì nhìn rõ trên tay áo.

**Phần OMS:** gộp OMS của Bách, Bảo, Gia thành `exports/before/oms.xml` (20 ảnh, 39 box), so Gia với Đức ở `wa11`, `wa13`, `wa15`, `wa17`: box khớp IoU 0.92-0.99, chỉ lệch `belt` của trẻ S3 ở `d22_wa13` (Gia `unknown`, Đức `not_fastened`; dây xe treo thả bên ghế trẻ nên chốt `not_fastened`) và cờ `occluded` (Gia 1, Đức 0; không có vật che nên chốt 0 cho wa11-20). `d22_wa03` trẻ S5 ngồi thẳng không có ghế trẻ nên không thêm `child_seat`; `d22_wa20` đã có `child_seat` S3. Ca `d22_wa05` quá tối, chưa xác nhận có người, ghi `open` trong review log. Đề xuất bàn giao: Hold.

## Bằng chứng

| Ảnh | Nội dung | Nơi xem |
|---|---|---|
| `d22_wa08` | Lệch tai, hông, cổ tay, cổ chân giữa hai bản; chốt theo ba quy ước | `qc/review_log.csv` (2 dòng pose + 1 dòng OMS), `exports/after/pose.xml` |
| `d22_wa13` | Tai trái, hông phải, cổ chân lệch; ảnh tối | `qc/review_log.csv` |
| `d22_wa20` | Khuỷu phải, hông, cổ tay, cổ chân lệch | `qc/review_log.csv` |
| `d22_wa05` | Quá tối, chưa xác nhận có người, `open` | `qc/review_log.csv` |
| `d22_wa09` | Person S5 nằm nghiêng, đầu bị cắt, ngoài scope pose, `ignored` | `qc/review_log.csv` |
| `d22_wa13`, `d22_wa11` | OMS: belt và cờ occluded lệch Gia-Đức, đã chốt | `qc/review_log.csv`, `exports/after/oms.xml` |

Kết quả checker cho Pose:

| Bản | Ảnh | Skeleton | ERROR | REVIEW |
|---|---:|---:|---:|---:|
| `after` | 8 | 8 | 0 | 0 |

Lệnh chạy lại từ gốc fork (đã kích hoạt `.venv`, đã cài gói `class-a-student`):

```text
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out work/after_check --seat-map config/seat_maps/zoe_rear.json --thresholds config/thresholds.yaml
```
