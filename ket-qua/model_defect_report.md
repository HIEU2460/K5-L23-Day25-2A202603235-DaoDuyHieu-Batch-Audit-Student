# Báo cáo lỗi model · Nhóm 03235 · H209

## 1. Tóm tắt

`batch_report.json` gắn cờ `L-SIZE` cho cả 6 lô; `flags.csv` có 516 dòng cờ theo quy tắc, không đồng nghĩa 516 box lỗi đã được người xem xác nhận. Nhật ký audit xác nhận các lỗi có tính hệ thống ở `lo1` (L-XY), `lo3` (L-YAW, Cyclist), `lo4` (L-SIZE, Car) và `lo6` (L-Z). QC 60 box xác nhận E2 lặp ở lo1/lo4/lo6; đối chiếu batch sau sửa cũng phát hiện sai lệch theo class ở lo2 (Cyclist), lo3 (Pedestrian) và lo5 (Pedestrian). Tỷ lệ kích thước Car thấp còn xuất hiện ở nhiều lô nên không tự nó chứng minh lỗi riêng của từng lô. Bảng dưới đây ghép cờ với nhãn số trong `data/lo<n>/prelabel.json`; đây là box có cờ script trước khi mở, chưa phải lỗi đã được người xem xác nhận.

## 2. Box có cờ script theo batch × class × khoảng cách

Khoảng cách ngang tính từ tâm box gốc là `sqrt(x²+y²)`. Đếm mỗi box một lần dù có nhiều mã cờ; 456 box duy nhất có ít nhất một cờ nằm trong phạm vi 50 m. Bảng đếm cờ tự động trước khi mở box, không phải số lỗi thực tế đã xác nhận.

| Batch | Class | <15 m | 15–30 m | 30–50 m | Tổng box có cờ |
|---|---|---:|---:|---:|---:|
| lo1 | Car | 10 | 22 | 24 | 56 |
| lo1 | Cyclist | 7 | 23 | 8 | 38 |
| lo1 | Pedestrian | 0 | 2 | 4 | 6 |
| lo2 | Car | 1 | 3 | 4 | 8 |
| lo2 | Cyclist | 0 | 5 | 4 | 9 |
| lo2 | Pedestrian | 1 | 0 | 1 | 2 |
| lo2 | Truck | 0 | 1 | 0 | 1 |
| lo2 | Bus | 0 | 0 | 1 | 1 |
| lo3 | Car | 4 | 6 | 23 | 33 |
| lo3 | Cyclist | 4 | 5 | 6 | 15 |
| lo3 | Pedestrian | 0 | 1 | 2 | 3 |
| lo4 | Car | 17 | 24 | 24 | 65 |
| lo4 | Cyclist | 3 | 10 | 1 | 14 |
| lo4 | Pedestrian | 0 | 0 | 2 | 2 |
| lo5 | Car | 8 | 17 | 16 | 41 |
| lo5 | Cyclist | 3 | 9 | 6 | 18 |
| lo5 | Pedestrian | 2 | 3 | 2 | 7 |
| lo6 | Car | 29 | 32 | 32 | 93 |
| lo6 | Cyclist | 9 | 25 | 6 | 40 |
| lo6 | Pedestrian | 0 | 2 | 2 | 4 |
| **Tổng** | **Tất cả** | **98** | **190** | **168** | **456** |

`flags.csv` vẫn có 516 dòng vì một box có thể bị nhiều quy tắc gắn cờ. Khoảng cách được ghép theo thứ tự box trong file gốc, trước sửa; không dùng để khẳng định lỗi sau sửa.

## 3. Nguyên nhân gốc và bằng chứng

| Batch | Nhận định tạm thời | Bằng chứng |
|---|---|---|
| lo1 | `model` / pipeline pre-label | Dịch đồng bộ `dx=-0.4, dy=+0.4 m`; độ lệch Cyclist giảm `0.286 → 0.027 m`; E6 giảm `18 → 5` theo `fix_log.csv`. |
| lo2 | `model` / sai kích thước Cyclist còn lại | Batch sau sửa chỉ `0.533` Cyclist trong khoảng kích thước (`n=30`), so với `0.928–0.974` ở các lô khác; QC chỉ lấy 2 Cyclist. Cờ L-XY được audit xác minh là nhầm; Truck `6.13×2.40×2.77 m`, 157 điểm, `dz=+0.18 m` được giữ nguyên. |
| lo3 | `model` / pipeline pre-label | Cyclist bị lật hướng: `7/17` cặp theo luật batch; sửa riêng class Cyclist với `dyaw=3.1416`. |
| lo4 | `model` / pipeline pre-label | 135 Car có median ban đầu `3.54×1.49×1.27 m`, `0/135` trong Bảng 4.3; scale `1.1765` đưa median lên `4.16×1.75×1.50 m`. |
| lo5 | `model` / sai kích thước Pedestrian còn lại | Batch sau sửa có median dài `0.982 m`, chỉ `0.20` trong khoảng kích thước (`n=10`); audit mở một box dài `1.17 m`. QC không lấy được Pedestrian nên chưa xác nhận độc lập trên mẫu. |
| lo6 | `model` / pipeline pre-label | Trung vị lệch đáy–mặt đất `+0.535 m`, `135/192` box E2; dịch `dz=-0.45 m` giảm trung vị còn `+0.085 m`, E2 còn 73. |

Các nguyên nhân `model` ở trên là phân loại làm việc cho sai lệch đồng bộ ở đầu ra pre-label, không phải kết luận về kiến trúc model. Log hiện không cung cấp bằng chứng để quy nguyên nhân cho cảm biến hay hiệu chuẩn.

## 4. So với Day 24

Ở frame Day 24 `s01f24`, báo cáo T1 ghi 7 cảnh báo E2, một box E6 có 69 điểm nhưng toàn là điểm mặt đường, và 3 vật thật bị bỏ sót (1 Bus, 2 Pedestrian). So với Day 24:

1. **Lỗi hình học:** Day 24 có các lỗi được tìm ở từng box/frame (ví dụ 7 cảnh báo E2 và một box ma); Day 25 có cùng kiểu E2 nhưng lặp cả lô ở `lo6` (`135/192` box), cùng lỗi hướng Cyclist lặp ở `lo3` (`7/17` cặp). Vì vậy cần kiểm tra xu hướng và xác minh sửa trên box khác, không chỉ xem một cờ.
2. **Độ bao phủ:** Day 24 phát hiện 3 vật thật bị bỏ sót (1 Bus, 2 Pedestrian). Bộ kiểm tra Day 25 đo các box đã có trong pre-label nên không thể tự phát hiện E5 nếu vật thể hoàn toàn không có box; cần người xem bổ sung kiểm tra vật bị bỏ sót ngoài cảnh báo script.

Hai ví dụ cho thấy QC phải kiểm cả box hiện có lẫn khả năng bỏ sót, không thể dùng riêng cờ script làm ground truth.

## 5. Kết quả QC và giới hạn còn lại

- Đã chấm đủ 60 box hợp lệ trong `ket-qua/qc.csv`, dùng seed `03235` và chỉ đối chiếu file cuối sau sửa. CVAT không có task Day 25 tương ứng; Coach đã cho phép review cục bộ dữ liệu point cloud, nên QC được ghi từ point cloud và đo hình học cục bộ, không tuyên bố đã review trên CVAT.
- Các mã E2 trong mẫu: lo1 `4/11`, lo2 `1/9`, lo3 `2/10`, lo4 `5/11`, lo5 `1/11`, lo6 `3/8`. Tỷ lệ theo lô không thay thế lấy mẫu theo class.
- Mẫu không có Pedestrian ở lo3/lo5; lo2 chỉ có 2 Cyclist. Vì vậy lo3 giữ Hold; sai lệch Pedestrian ở lo5 và Cyclist ở lo2 được quyết định theo thống kê batch có n=10/n=30 cùng bằng chứng audit, không coi mẫu ngẫu nhiên là đã xác nhận các class này.
- `lo2` và `lo5` không có `lo<n>_fixed.json`; theo audit, giữ nguyên pre-label. QC dùng trực tiếp `data/lo2/prelabel.json` và `data/lo5/prelabel.json`.
- Quyết định từng lô, căn cứ và nguyên nhân gốc nằm trong `ket-qua/decision.md` và `ket-qua/diagnosis.json`. Chưa có đáp án chính thức của Coach để xác nhận “điều nhóm bỏ sót”; phần trình bày nêu rõ giới hạn này.
