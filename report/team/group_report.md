# Báo cáo nhóm · Day 25 · Nhóm 03235 (H209)

## Nhóm và phân công

Thành viên, MSSV và mã vai được ghi trong [TEAM.md](../../TEAM.md). Nhóm phân tích 6 lô bằng `src/batch_checks.py`, kiểm tra box theo ngân sách 40 lượt, áp dụng phép sửa theo bằng chứng point cloud và đánh giá lại trên file cuối.

## Kết quả sáu lô

| Lô | Chẩn đoán ban đầu | Phép sửa giữ lại | QC sau sửa | Quyết định hiện tại |
|---|---|---|---|---|
| lo1 | `L-XY` · box lệch ngang đồng bộ | Dịch cả lô `dx=-0,4 m`, `dy=+0,4 m`; E6 giảm 18→5 | 4/11 box có E2; còn lệch đáy theo Cyclist/Pedestrian | Rework |
| lo2 | Không xác nhận lỗi cả lô ban đầu; `L-SIZE`/`L-XY` tự động có cảnh báo nhầm, nhưng hậu kiểm thấy Cyclist còn bất thường theo class | Không sửa; giữ pre-label gốc | 2 Cyclist được kiểm đều OK; mẫu Cyclist nhỏ, batch sau sửa chỉ 16/30 trong khoảng kích thước | Rework |
| lo3 | `L-YAW` · Cyclist quay ngược hướng | Xoay Cyclist `π` rad; batch flip giảm 7/17→3/17 | QC có 2/10 E2; còn cảnh báo đáy Pedestrian, n=7 và QC không lấy được Pedestrian | Hold |
| lo4 | `L-SIZE` · Car bị co nhỏ | Scale Car `1,1765×`, giữ đáy; E3 giảm 49→2 | 5/11 box có E2; Cyclist còn lệch đáy khoảng +0,42 m | Rework |
| lo5 | Không xác nhận lỗi cả lô lúc audit đầu; hậu kiểm phát hiện sai kích thước Pedestrian theo class | Không sửa; giữ pre-label gốc | QC không có Pedestrian; batch sau sửa chỉ 2/10 trong khoảng, trung vị dài 0,982 m | Rework |
| lo6 | `L-Z` · box cao hơn mặt đất có hệ thống | Dịch `dz=-0,45 m`; E2 giảm 135/192→73/192 | 3/8 box có E2 và 1 lỗi E1 nặng | Rework |

Chi tiết số đo và lý do quyết định nằm trong [`decision.md`](../../ket-qua/decision.md), [`diagnosis.json`](../../ket-qua/diagnosis.json), [`fix_log.csv`](../../ket-qua/fix_log.csv) và [`batch_report_sau_sua.json`](../../ket-qua/batch_report_sau_sua.json). Các file `_fixed.json` là file cuối của lo1, lo3, lo4, lo6; lo2 và lo5 dùng pre-label gốc.

## Ngân sách và QC

Nhóm ghi **34/40 lượt mở box**, còn 6 lượt dự phòng; nhật ký theo lô, vòng và reviewer ở [`audit_log.csv`](../../ket-qua/audit_log.csv). QC dùng seed `03235`, kiểm 60 box hợp lệ, phân bổ 8–11 box mỗi lô. Kết quả từng box nằm trong [`qc.csv`](../../ket-qua/qc.csv).

Mẫu ngẫu nhiên không đại diện đủ cho mọi class: QC không có Pedestrian ở lo3 và lo5, chỉ có 2 Cyclist ở lo2. Vì vậy quyết định lo3 là Hold để chờ thêm bằng chứng; các kết luận theo class ở những lô còn lại được đối chiếu thêm với batch sau sửa và nhật ký audit.

## Điều script bỏ sót hoặc cảnh báo nhầm

Lượt chạy đầu có 516 cờ box và gắn `L-SIZE` cho cả sáu lô. Review cho thấy `L-SIZE` rõ ràng đúng ở Car lo4 nhưng là cảnh báo nhầm ở một số lô như lo2/lo5; `L-XY` của lo2 cũng không phải lỗi đồng bộ. Ngược lại, luật yaw bỏ sót `L-YAW` ở lo3 vì tỷ lệ đo của script là 7/17 = 0,412, dưới ngưỡng 0,5, trong khi audit xác nhận 9/13 cặp Cyclist cùng chiều với Car lệch trên 135°. Bài học là cảnh báo tự động dùng để chọn mẫu kiểm tra, không thay cho xác minh box và quyết định trên file cuối. Xem [`script_note.md`](../../ket-qua/script_note.md) và [`model_defect_report.md`](../../ket-qua/model_defect_report.md).

## Kết luận và phần cần cập nhật sau phản biện

Theo bằng chứng hiện có, nhóm chọn Rework cho lo1, lo2, lo4, lo5, lo6 và Hold cho lo3. Các quyết định này là đánh giá nội bộ sau sửa và QC; tại thời điểm lập báo cáo, nhóm chưa có đáp án chính thức của Coach ở T7. Sau T7/T8, cập nhật điều nhóm bỏ sót, phần phản biện, và `verdict_revised.json` nếu nhóm đổi quyết định. Slide trình bày tại [`present.pdf`](../../ket-qua/present.pdf); tickets lỗi ở [`tickets/`](../../ket-qua/tickets/).
