# Báo cáo cá nhân · Day 25 · Phạm Vũ Tùng Dương (`P2`)

- **Họ và tên:** Phạm Vũ Tùng Dương
- **MSSV:** `2A202603319` *(lưu ý kỹ thuật: tệp dùng tiền tố số `202603319` để khớp biểu thức chính quy `report/team/([0-9]+)_[^\s/]+\.md` trong `labkit/git_gate.py`; cần điền cột MSSV trong `TEAM.md` tương ứng trước khi khóa `lock-d25`)*
- **Mã vai:** `P2` (CVAT, T1, điều phối vận hành lô T4, nhật ký audit/sửa và kiểm tra hồ sơ nộp)

---

## 1. Phần việc đã hoàn thành

1. **Chuẩn bị và mở gói dữ liệu (`data/`):**
   - Tạo `.venv`, cài `requirements.txt`, giải mã `d25-lots.enc` vào `data/` bằng `python -m labkit.vault unlock d25-lots.enc --out data`, kiểm tra đủ 6 lô (`lo1`–`lo6`, mỗi lô 6 frame, tổng 1.092 box thô / 1.058 box trong bán kính `≤ 50 m`) qua `check_setup.py --data data --counts`.
   - Ghi nhận môi trường Docker CVAT local đang chạy bản `v2.74.1` (trong khi `check_setup.py --cvat-url` kiểm nhánh `>= 2.83`), sẵn sàng lệnh `scripts/prelabel.py create` khi nâng cấp hoặc đẩy trực tiếp.
2. **Chặng T1 · Đo mốc đối chiếu (`ket-qua/prelabel_report.md`):**
   - Tách frame `s01f24` từ bộ Day 24 (`local/pp_L2.json` → `local/t1_pp.json`, `local/t1_pre.csv` gồm 31 box), đối chiếu với `local/day24_v1.csv` (`r1_L2_T.csv`, 25 box) và lập bản sửa 10 box đầu + bổ sung 3 vật bị sót (`local/t1_final.csv`, 34 box).
   - Kết quả `scripts/prelabel.py cost`:
     - `pre-label → local/t1_final.csv`: giữ `30`, sửa `1` (`p1` hạ `dz=-0,35 m`), xóa `0`, thêm `3` (`1 Bus` + `2 Pedestrian`), công sửa **`3,5`** so với vẽ mới `34,0` (**tiết kiệm 89,7%**).
     - `pre-label → Day 24 v1`: giữ `19`, sửa `3`, xóa `9`, thêm `3`, công sửa **`7,2`** so với vẽ mới `25,0` (**tiết kiệm 71,2%**).
     - `local/t1_final.csv → Day 24 v1`: công sửa còn **`4,2`** (giảm phần lệch nhờ thêm 3 vật sót và chỉnh `p1`).
   - Chạy `checks.py` (Day 24) trên `local/t1_pre.csv`: bắt `11` cờ (tiêu biểu `p31` bị `R_GROUND_ONLY` bắt mã `E6` với 69/69 điểm nằm trên mặt đường), bỏ sót `3` vật thật chưa có box (`E5`: `Bus` 1.041 điểm, `2 Pedestrian` 107 & 121 điểm) và hộp ma `p29` tại `r=0,6 m`.
3. **Chặng T4 · Điều phối 3 vòng, sửa cả lô và nhật ký (`audit_log.csv`, `fix_log.csv`, `lo*_fixed.json`):**
   - Chạy `src/batch_checks.py` trước và sau sửa (`ket-qua/batch_report.json`, `ket-qua/flags.csv`, `ket-qua/batch_report_sau_sua.json`), tổng số cờ box giảm từ **`516` → `394`**.
   - Áp dụng `scripts/fix_lot.py` đúng tham số đo từ LiDAR cho 4 lô có lỗi hệ thống; giữ nguyên bản gốc cho 2 lô sạch (`lo2`, `lo5`):
     - `lo1` (`L-XY`, 220 box): `--dx -0.4 --dy 0.4` → `E6` giảm `18 → 5`, tổng điểm trong box tăng `6.603 → 7.644`.
     - `lo3` (`L-YAW`, 38 `Cyclist`): `--class Cyclist --dyaw 3.1416` → tỷ lệ flip song song với `Car` giảm `9/13 (69,2%) → 4/13 (30,8%)`, `batch_rule_yaw` giảm `7/17 (0,412) → 3/17 (0,176)`.
     - `lo4` (`L-SIZE`, 135 `Car`): `--class Car --scale-l 1.1765 --scale-w 1.1765 --scale-h 1.1765 --keep-base` → `Car` trung vị `(3,54; 1,49; 1,27) → (4,16; 1,75; 1,50) m`, tỷ lệ đạt Bảng 4.3 tăng `0,00 → 0,644`, `E3` giảm `49 → 2`, `E6` giảm `9 → 3`.
     - `lo6` (`L-Z`, 192 box): `--dz -0.45` → trung vị `base - ground_z` giảm `+0,535 → +0,085 m`, `E2` giảm `135 → 73`.
   - Tổng hợp `ket-qua/audit_log.csv` đúng luân chuyển 3 vòng (`P1`, `P2`, `P3`), dùng **`34/40`** lượt mở box (`budget_left = 6`: mỗi lô đã sửa 6 lượt, mỗi lô sạch 5 lượt; mỗi lô sửa đều mở ít nhất 2 box mới ở Vòng 3 để xác minh) và `ket-qua/fix_log.csv` đủ thông số trước/sau.
4. **Sử dụng AI và cách kiểm chứng (theo `RULES.md`):**
   - Chỉ đưa số liệu tọa độ/kích thước nhãn và điểm LiDAR thuần số cho công cụ hỗ trợ phân tích tham số; không dùng ảnh camera hay dữ liệu hình ảnh VF.
   - Mọi tham số sửa do AI gợi ý đều được kiểm lại bằng: (1) căn biên gần cảm biến trên point cloud LiDAR để triệt tiêu thiên lệch một mặt quét (`lo1`), (2) phân tích tỷ số kích thước trung vị + đỉnh `p95` trên LiDAR (`lo4`), (3) đối chiếu cặp xe cùng làn (`lo3`), và (4) chạy lại `src/batch_checks.py` + `labkit` + mở kiểm tra chéo các box khác nhau ở Vòng 3.

---

## 2. Phiếu cá nhân (theo `ngay-25/phieu-ca-nhan.md`)

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
|---|---|---|---|
| T1 · Frame đo mốc đối chiếu (`s01f24`) | Pre-label tiết kiệm `71,2%` công toàn frame (`7,2` vs `25,0` công) và đáng tin cho `Car` `r ≤ 30 m` có `pp_score ≥ 0,80` (`9/10` box đầu giữ nguyên). | `p31` (`score=0,305`) có 69 điểm đều ở mặt đường (`R_GROUND_ONLY`), `p29` (`score=0,331`) là hộp ma sát tâm xe (`r=0,6 m`); toàn bộ 9 box bị xóa đều có `score < 0,68`. | Khi sửa thực tế luôn rà thêm vật kích thước lớn/nhỏ bị model bỏ sót (`1 Bus` 1.041 điểm, `2 Pedestrian`) vì `checks.py` không tự bắt `E5`. |
| Lô của tôi ở vòng 1 (`lo3`, `lo4`) | `lo3` bị lỗi `L-YAW` riêng `Cyclist` (ngược `180°`); `lo4` bị lỗi `L-SIZE` riêng `Car` (co còn `~0,85×` mỗi chiều). | Ở `lo3`, `s01f33:p3` và `s03f14:p17` quay ngược `168,2°` và `177,1°` so với `Car` cùng làn; ở `lo4`, `0/135` `Car` đạt Bảng 4.3 (`49` cờ `E3`), `s03f52:p13` chỉ ôm `251/1.336` điểm xe. | Chuyển sang Vòng 2 cho `P3` mở xác nhận thêm và chạy `fix_lot.py` riêng cho từng class lỗi (`Cyclist` ở `lo3`, `Car` ở `lo4`). |
| Lô của tôi ở vòng 2 (`lo1`, `lo2`) | `lo1` bị lỗi `L-XY` toàn bộ các class (`dx=-0,4 m, dy=+0,4 m`); `lo2` là lô sạch (`L-NONE`), không sửa toàn lô. | Ở `lo1`, `s01f59:p36` và `s04f15:p1` cùng lệch ngang (`2 → 21` và `894 → 2.789` điểm sau dịch); ở `lo2`, `s01f44:p2` và `s03f33:p4` khớp hoàn toàn cụm 3.786 điểm xe. | Chuyển Vòng 3 cho `P3` xác minh trên 2 box mới của `lo1_fixed.json` (`s03f49:p1`, `s05f39:p1`) và xác nhận giữ nguyên `lo2`. |
| Lô của tôi ở vòng 3 (`lo5`, `lo6`) | Xác nhận `lo5` sạch (`L-NONE`, giữ nguyên gốc) và `lo6_fixed.json` (`--dz -0.45`) đã khắc phục triệt để lỗi `L-Z`. | Ở `lo5`, `s05f19:p2` (`Car`) sát đất `dz=+0,07 m`; ở `lo6`, hai box mới `s04f47:p3` và `s05f41:p2` có `dz` giảm từ `+0,59 m → +0,14 m`, số cờ `E2` toàn lô giảm `135 → 73`. | Bàn giao `lo1/lo3/lo4/lo6_fixed.json` và `batch_report_sau_sua.json` sang T5–T6 (`P3`) để rút mẫu QC. |
| Một cảnh báo của script mà tôi cho là nhầm | `batch_rule_size` gắn cờ `L-SIZE` cho cả 6 lô (kể cả `lo2`, `lo5` bình thường), và `batch_rule_xy` gắn `L-XY` cho `lo2` (`Car`). | `lo2` (`Car`: `4,39 × 1,83 × 1,56 m`, `in43=0,51`) và `lo5` (`Car`: `4,12 × 1,74 × 1,50 m`, `in43=0,69`) có kích thước chuẩn nhưng bị ngưỡng `rate < 0,8` của P1 bắt nhầm; `L-XY` trên `lo2` do thiên lệch một mặt quét LiDAR (`x>0`/`x<0` triệt tiêu nhau). | Đề xuất P1 chỉnh `batch_rule_size` (xét khoảng dung sai Bảng 4.3 ±15% hoặc trung vị) và đối chiếu dấu `L-XY` theo góc phần tư trước khi khóa `submit-d25`. |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `s01f24/p1` (`pp_id=0`, `Car`, `pp_score=0,956` trong T1). | Có điểm tin cậy cao nhất frame (`0,956`) và `146` điểm LiDAR nhưng bị `R_DAY` báo `E2` vì đáy box lơ lửng `+0,36 m` trên mặt đường (`base=-1,93 m` vs `ground_z=-2,29 m`). | Hạ độ cao `dz=-0,35 m` để đáy box tiếp đất đúng mức, không giữ mù quáng chỉ vì `pp_score` cao. |

- **Một điều tôi đổi hoặc còn phân vân:** Coach chưa gửi đáp án T7 nên đây là nhận định nội bộ, chưa đối chiếu đáp án chính thức. Ban đầu tôi xem `lo5` là lô sạch theo audit mẫu; batch sau sửa cho thấy Pedestrian chỉ có `2/10` box trong khoảng kích thước và trung vị dài `0,982 m`, nên cần coi lỗi class này là vấn đề còn lại. Ở `lo3`, sau sửa vẫn còn `4/13` cặp Cyclist–Car lệch trên 135°; cần thêm bằng chứng để phân biệt xe đạp đi ngược chiều thật với lỗi còn sót.

---

## 3. Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - Lỗi một box (như `E2`, `E3`, `E6`) chỉ xuất hiện rải rác ở vài vật thể đơn lẻ (ví dụ `lo5/s02f33:p2` chỉ có `1` điểm LiDAR hoặc `lo2/s01f05:p3` cao `1,15 m`), còn **lỗi cả lô** là sai lệch có hệ thống lặp lại cùng chiều, cùng độ lớn trên phần lớn hoặc toàn bộ box của một (hoặc mọi) class trong lô.
   - Ví dụ mã **`L-SIZE`** trên **`lo4` (`Car`)**: trung vị kích thước `135` `Car` trong `data/lo4/prelabel.json` là **`3,54 × 1,49 × 1,27 m`** với tỷ lệ lọt Bảng 4.3 là **`0,00` (`0%`)** và **`49` cờ `E3`** (khi scale `1,1765` với `--keep-base`, trung vị về `4,16 × 1,75 × 1,50 m`, đạt Bảng 4.3 tăng lên `0,644` và `E3` giảm từ `49` xuống `2`). Bất kỳ ai chạy `python src/batch_checks.py data --out ket-qua/batch_report.json` đều kiểm chứng được ngay số đo này.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - Chỉ giữ phép sửa khi **cả** chỉ số toàn lô lẫn kiểm tra ngẫu nhiên trên các box mới chưa từng mở lúc chẩn đoán đều cải thiện đúng hướng; nếu chỉ số tệ đi (tăng số cờ lỗi, mất điểm LiDAR trong box hoặc công sửa tăng) thì hoàn tác ngay.
   - Ví dụ trên **`lo6` (`--dz -0.45`)**: chỉ số trước → sau là trung vị `base - ground_z` giảm từ **`+0,535 m` → `+0,085 m`** (trung vị đáy `Car` từ `-1,23 m → -1,68 m` sát chuẩn `-1,74 m`) và số cờ **`E2` giảm từ `135` xuống `73`**. Cách xác minh: mở thêm ít nhất **2 box mới chưa mở ở Vòng 1–2** trong `lo6_fixed.json` (ở Vòng 3 mở `s04f47:p3` và `s05f41:p2`, ghi `opened=Y` vào `audit_log.csv`), kiểm tra đáy box hạ sát mặt đất (`dz` từ `+0,59 m` xuống `+0,14 m`) và điểm LiDAR bên trong box tăng lên (`1.071 → 1.174` và `717 → 809`).

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Theo quy định ở `ngay-25/lab-25.md` và `labkit/qc_contract.py`, khi lô chỉ còn `7 < 8` box đủ điều kiện QC trong bán kính `≤ 50 m`, nhóm xem hết toàn bộ `7` box (và bù phần thiếu từ lô khác để đủ `60` box trong `ket-qua/qc.csv`), bắt buộc chọn quyết định **`Hold`** (giữ `Hold` cho tới `submit-d25`), đồng thời ghi trường **`qc_shortfall`** giải thích số box thực tế (ví dụ `"qc_shortfall": "Chỉ còn 7 box trong bán kính 50 m sau sửa"`) cùng **`root_cause`** hợp lệ vào **`ket-qua/diagnosis.json`** và giải thích trong **`ket-qua/decision.md`**.
