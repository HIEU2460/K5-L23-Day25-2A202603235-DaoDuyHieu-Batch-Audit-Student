# Phân công công việc · Day 25 Batch Audit

> Điền bổ sung mã nhóm, level và MSSV trước khi nộp bài.

## 1. Thành viên và vai trò

| Mã vai | Thành viên | Vai trò chính | Đầu ra phụ trách |
|---|---|---|---|
| P1 | Đào Duy Hiếu | Trưởng kỹ thuật, kế hoạch và kiểm tra cuối | `audit_plan.md`, `src/batch_checks.py`, `batch_report.json`, `script_note.md`, kiểm tra tag |
| P2 | Phạm Vũ Tùng Dương | CVAT, T1, vận hành lô và nhật ký audit | `prelabel_report.md`, `audit_log.csv`, `fix_log.csv`, dữ liệu task/job CVAT |
| P3 | Phạm Hoàng Minh | QC, báo cáo, quyết định và trình bày | `model_defect_report.md`, tickets, `qc.csv`, `decision.md`, `diagnosis.json`, `present.pdf` |

Thông tin nhóm:

- Mã nhóm: `<điền mã nhóm>`
- Level/lớp: `<điền level/lớp>`
- MSSV Đào Duy Hiếu: `<điền MSSV>`
- MSSV Phạm Vũ Tùng Dương: `2A202603319`
- MSSV Phạm Hoàng Minh: `<điền MSSV>`

## 2. Công việc trước giờ lab

### Đào Duy Hiếu · P1

- Tạo checklist kỹ thuật và kiểm tra các script trong repo.
- Cài môi trường Python, `requirements.txt` và chạy `check_setup.py`.
- Kiểm tra starter `src/batch_checks.py`, các script sửa lô, QC và audit.
- Chuẩn bị quy tắc đặt tên file, kiểm tra dữ liệu và quy trình checkpoint.

### Phạm Vũ Tùng Dương · P2

- Fork repo public, đặt tên repo đúng quy định và mời hai thành viên làm collaborator.
- Tải `d25-lots.enc`, mở gói vào `data/` sau khi có mật khẩu.
- Kiểm tra đủ 6 lô, CVAT và SDK tương thích.
- Tạo/kiểm tra 6 task CVAT, pre-label, task ID và job ID.

### Phạm Hoàng Minh · P3

- Kiểm tra các template trong `templates/`.
- Tạo `ket-qua/tickets/` và `local/` nếu chưa có.
- Lập checklist đầu ra, deadline và nội dung cần đưa vào slide.
- Kiểm tra không commit LiDAR, ảnh, calib, file mã hóa hoặc mật khẩu.

## 3. Phân công theo chặng T1–T8

| Chặng | Người chủ trì | Công việc và đầu ra bắt buộc |
|---|---|---|
| T1 | P2 | Đo 10 box trên frame Day 24; chạy `prelabel.py cost`; tạo `local/t1_*.csv`, `local/day24_v1.csv`, `ket-qua/prelabel_report.md` |
| T2 | P1 | Viết ít nhất 3 giả thuyết, chỉ số, cách lấy mẫu, điều kiện dừng và ngân sách đủ 40 lượt; tạo và push `ket-qua/audit_plan.md` trước 15:00 |
| T3 | P1 | Hoàn thiện/chạy `src/batch_checks.py` trên 6 lô; tạo `batch_report.json`, `flags.csv` nếu có và `script_note.md` |
| T4 | P2 | Điều phối 3 vòng mở box, sửa, xác minh; tạo `audit_log.csv`, `fix_log.csv`, các file `lo<n>_fixed.json`, `batch_report_sau_sua.json` |
| T5 | P3 | Phân tích lỗi theo class × khoảng cách × lô; tạo `model_defect_report.md` và tối thiểu 3 ticket trong `ket-qua/tickets/` |
| T6 | P3 | Rút và xem QC tối thiểu 60 box, ít nhất 8/lô; tạo `qc.csv`, `decision.md`, `diagnosis.json` |
| T7 | P1/P3 | Sau khi Coach công bố đáp án, cập nhật “điều nhóm bỏ sót” và số liệu vào slide |
| T8 | P3 | Hoàn thiện `present.pdf`; cả nhóm chuẩn bị phản biện, `verdict_revised.json` nếu đổi quyết định |

## 4. Luân chuyển 3 vòng T4

Mỗi lô phải đi qua đủ 3 người. Người thực hiện ghi đúng mã vai `P1`, `P2` hoặc `P3` trong nhật ký.

| Vòng | Đào Duy Hiếu · P1 | Phạm Vũ Tùng Dương · P2 | Phạm Hoàng Minh · P3 |
|---|---|---|---|
| Vòng 1 · đọc cảnh báo script | `lo1`, `lo2` | `lo3`, `lo4` | `lo5`, `lo6` |
| Vòng 2 · mở box và sửa | `lo5`, `lo6` | `lo1`, `lo2` | `lo3`, `lo4` |
| Vòng 3 · xác minh sau sửa | `lo3`, `lo4` | `lo5`, `lo6` | `lo1`, `lo2` |

Luồng bắt buộc cho mỗi lô:

1. Đọc cảnh báo `batch_report.json` và mở tối đa 3 box để xác nhận lỗi cả lô.
2. Ghi mọi lần mở box bằng `opened=Y` trong `audit_log.csv`.
3. Sửa bằng `scripts/fix_lot.py` hoặc sửa tay trong CVAT.
4. Sau sửa, mở ít nhất 2 box khác để xác minh.
5. Ghi tham số, lý do, phạm vi, số box và chỉ số trước/sau vào `fix_log.csv`.
6. Chạy lại `batch_checks.py` và dùng kết quả sau sửa để quyết định.

## 5. Chi tiết đầu ra T5–T8

### Báo cáo lỗi model · P3

`model_defect_report.md` phải có:

- Số lỗi theo batch, class và khoảng cách `<15 m`, `15–30 m`, `30–50 m`.
- Nguyên nhân gốc: `nhãn`, `model`, `cảm biến` hoặc `quy trình`.
- So sánh tối thiểu 2 điểm yếu với Day 24.
- Phần “chưa xem”.

Mỗi ticket phải có mã, batch, mức độ, kiểu lỗi, hiện tượng có số liệu, bằng chứng, frame/box cụ thể, tác động, đề nghị và phần đã sửa.

### QC và quyết định · P3, cả nhóm thực hiện

- QC tối thiểu 60 box hợp lệ và tối thiểu 8 box mỗi lô.
- Dùng seed mã nhóm và ghi seed trong `decision.md`.
- Chỉ xem file cuối sau sửa; không sửa `lot_sha256`.
- Box lỗi ghi mã E1–E8 và mức `nang`, `chinh` hoặc `nhe`.
- `diagnosis.json` phải đủ cả 6 lô, có `final_file`, `evidence`, `opened` và `root_cause` khi Hold/Rework.
- Nếu lô có dưới 8 box, ghi `qc_shortfall` và giữ quyết định Hold.

### Slide và phản biện · P3 chủ trì

`present.pdf` gồm đúng 5 slide:

1. Lô lỗi và số liệu.
2. Ngân sách đã dùng.
3. Script bắt đúng và bắt nhầm gì.
4. Quyết định, nguyên nhân gốc và “điều nhóm bỏ sót”.
5. Bài học về việc tin vào model.

Khi phản biện, ít nhất 2 câu trả lời phải dẫn số từ `audit_log.csv`, `batch_report.json` hoặc `qc.csv`. Nếu đổi quyết định, tạo `verdict_revised.json`; không sửa `diagnosis.json` đã khóa.

## 6. Báo cáo cá nhân và báo cáo nhóm

Mỗi thành viên tự tạo một file:

```text
report/team/<MSSV>_<HoTen>.md
```

File cá nhân phải có phần việc đã làm và 3 câu exit ticket theo `ngay-25/phieu-ca-nhan.md`.

Đào Duy Hiếu hoàn thiện `report/team/group_report.md`, gồm:

- Mã nhóm và phân công.
- Bảng tổng hợp 6 lô.
- Chẩn đoán ban đầu, phép sửa, QC và quyết định.
- Liên kết tới bằng chứng trong `ket-qua/`.
- Kết luận sau phản biện và điều nhóm bỏ sót.

Phạm Vũ Tùng Dương kiểm tra đường dẫn, tên file và bằng chứng. Phạm Hoàng Minh kiểm tra đủ 3 báo cáo cá nhân.

## 7. Checklist file đầu ra

- [ ] `TEAM.md` đã có mã nhóm, level, MSSV, P1/P2/P3 và phân công.
- [ ] `ket-qua/prelabel_report.md`
- [ ] `ket-qua/audit_plan.md`
- [ ] `src/batch_checks.py`
- [ ] `ket-qua/batch_report.json`
- [ ] `ket-qua/flags.csv` nếu script xuất flags
- [ ] `ket-qua/script_note.md`
- [ ] `ket-qua/audit_log.csv`
- [ ] `ket-qua/fix_log.csv`
- [ ] Các file `ket-qua/lo<n>_fixed.json` cần thiết
- [ ] `ket-qua/batch_report_sau_sua.json`
- [ ] `ket-qua/model_defect_report.md`
- [ ] Ít nhất 3 file `ket-qua/tickets/TK-*.md`
- [ ] `ket-qua/qc.csv`
- [ ] `ket-qua/decision.md`
- [ ] `ket-qua/diagnosis.json`
- [ ] `ket-qua/present.pdf`
- [ ] `ket-qua/verdict_revised.json` nếu đổi quyết định
- [ ] `report/team/group_report.md`
- [ ] 3 báo cáo cá nhân trong `report/team/`

## 8. Kiểm tra và mốc Git

Trước khi khóa bài:

```text
python -m unittest discover tests
python -m labkit --checkpoint plan
python -m labkit --checkpoint script
python -m labkit --checkpoint audit
python -m labkit --checkpoint lock
```

Lúc 17:25:

```text
git add TEAM.md src ket-qua
python -m labkit --checkpoint lock
git commit -m "Lock Day 25 audit"
git tag lock-d25
git push --atomic origin HEAD refs/tags/lock-d25
```

Sau T8:

```text
git add ket-qua report/team
python -m labkit --checkpoint submit
git commit -m "Submit Day 25"
git tag submit-d25
git push --atomic origin HEAD refs/tags/submit-d25
```

Mỗi thành viên tự nộp URL fork public lên LMS.
