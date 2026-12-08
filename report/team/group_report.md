# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- Ca: K5 L23, ca sáng (`class-a`). Mã gói đề: `class-a-student` (20 ảnh bài làm `d22_wa01` đến `d22_wa20`).
- Seat map áp dụng: `zoe_rear` (`config/seat_maps/zoe_rear.json`). Chỉ có S3 (trái ảnh) và S5 (phải ảnh) quan sát được. S1 và S2 không có trong ảnh nên không dùng.
- Dữ liệu là ảnh render từ bộ SVIRO, giấy phép CC-BY-NC-SA-4.0. Dùng cho mục đích học tập, không thương mại. JPEG của gói lớp không đưa vào repo.

## Before/after và ca khó

Bản before ghép từ phần của Bách (wa01-05), Bảo (wa06-10) và Gia (wa11-20); bản gán độc lập lần hai của Đức (`exports/before/parts/`) dùng để đối chiếu, không ghép vào `oms.xml`. Reviewer Trinh chốt bản after.

**OMS.** Hai lượt gán khớp tốt: Bảo-Đức ở wa08 và Gia-Đức ở wa11, wa13, wa15, wa17 đều ghép được box với IoU 0.85-0.99. Khác biệt chỉ ở hai điểm:
- `belt` của trẻ S3 ở `d22_wa13`: Gia `unknown`, Đức `not_fastened`. Dây an toàn của xe treo thả bên cạnh ghế trẻ, không có dây chéo vai-hông nên chốt `not_fastened` theo guideline.
- Cờ `occluded`: Gia đặt 1 ở nhiều box mà không có vật che. Chốt quy ước: chỉ `occluded=1` khi có vật thật sự che; người bị cắt ở mép ảnh (ví dụ `d22_wa11`) không tính. Áp dụng `occluded=0` cho wa11, 12, 13, 14, 15, 17, 18, 19, 20.
- `d22_wa03`: trẻ S5 ngồi trực tiếp trên ghế sau, không có `child_seat`, giữ nguyên.
- `d22_wa20`: ghế sơ sinh S3 trống có box `child_seat`.
- Số box before và after đều là 39, `check` after 0 ERROR, 8 REVIEW (`R_PENDING` cho 8 box trẻ có `can_review`).

**Pose.** So Bảo với Đức ở wa08, wa13, wa20; chốt ba quy ước cho toàn bộ 8 ảnh: tai bị đầu che vẫn ước lượng được thì `occluded`; hông bị tay hoặc vật che thì `occluded`; cổ tay và cổ chân đặt tại khớp. Bản after dựng từ bản gốc của người gán rồi sửa tay (28 điểm dịch hoặc đổi trạng thái). `check` after: 8 ảnh, 8 skeleton, 0 ERROR, 0 REVIEW.

**Pose chưa đủ scope:**
- `d22_wa09`: `person` S5 nằm nghiêng sát mép phải, chỉ thấy thân và vai, đầu bị cắt khỏi khung nên không có mốc đầu ID 1-5 và dưới 6 điểm nhìn thấy. Giữ box OMS, không có skeleton. Bằng chứng: ảnh `d22_wa09` và `qc/review_log.csv`.
- `d22_wa05`: ảnh rất tối, chỉ có một `item` ở S3, chưa xác nhận có người; không có skeleton.

**Ca khó chưa chốt:** `d22_wa05` (xem trên). Phía dưới ghế S3 có vật giống ghế trẻ hoặc chân trẻ, nhóm chưa thể kết luận từ ảnh. Ghi `open` trong review log.

## QC và quyết định bàn giao

- Phiếu QC: [`qc/qc_form.csv`](../../qc/qc_form.csv). Review log: [`qc/review_log.csv`](../../qc/review_log.csv).
- **Đề xuất: Hold.**
- Căn cứ: checker không có ERROR và hai lượt gán khớp, nhưng (1) `d22_wa05` chưa xác nhận được có person, QC mục 1 trả lời `no`; (2) gold chưa có nhãn `belt` đã xác nhận nên cần Coach duyệt bằng chứng belt; (3) hồ sơ còn một dòng `open`. Rubric nói hồ sơ thiếu bằng chứng thì giữ Hold cho tới khi bổ sung. Nếu Coach xác nhận `wa05` chỉ có đồ vật thì nhóm đề xuất chuyển sang Release.

## Phân công và lệnh chạy lại

Phân công xem [TEAM.md](../../TEAM.md): Bách (OMS wa01-05, Pose wa01/03/04/05), Bảo (OMS wa06-10, Pose wa08/09/13/20), Gia (OMS wa11-20), Đức (gán độc lập lần hai), Trinh (reviewer, chốt after, QC, báo cáo, nộp bài).

Lệnh chạy lại từ gốc fork (đã kích hoạt `.venv`, đã cài gói `class-a-student`):

```text
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --seat-map config/seat_maps/zoe_rear.json --thresholds config/thresholds.yaml
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
