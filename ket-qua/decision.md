# Quyết định cho 6 lô · Nhóm 03235

Seed QC: `random.seed("03235")` · lệnh: `python scripts/qc_sample.py draw data --group 03235 --fixed ket-qua --out ket-qua/qc.csv` · số box: 60 (8–11/lô)

| Batch | Quyết định | Lỗi còn lại / điểm cần xác minh | Số lỗi `chinh` | Số lỗi `nang` | Nguyên nhân gốc | Căn cứ |
|---|---|---|---:|---:|---|---|
| lo1 | Rework | L-Z, Cyclist và Pedestrian | 2 | 3 | model | QC E2: 4/11 (36.4%); sau sửa đáy Cyclist trung vị -1.183 m so với mốc -1.56 m (n=69), Pedestrian -1.140 m so với -1.46 m (n=9). Sửa XY đã giảm E6 18→5. |
| lo2 | Rework | L-SIZE, Cyclist | 3 | 0 | model | QC chỉ xem 2 Cyclist; batch sau sửa chỉ 16/30 Cyclist trong khoảng kích thước (0.533), thấp hơn các lô khác (0.928–0.974). L-XY riêng lẻ đã được audit xác minh là cờ nhầm. |
| lo3 | Hold | L-Z, Pedestrian chưa đủ bằng chứng | 2 | 1 | model | QC không có Pedestrian; batch sau sửa còn cảnh báo đáy Pedestrian trung vị -1.73 m so với mốc -1.46 m nhưng chỉ n=7. Yaw Cyclist đã cải thiện; cần mở mẫu Pedestrian trước khi quyết định lại. |
| lo4 | Rework | L-Z, Cyclist | 2 | 3 | model | QC E2: 5/11 (45.5%); đáy Cyclist sau sửa lệch trung vị khoảng +0.42 m so với mốc. Phép scale Car cải thiện tỷ lệ trong khoảng từ 0/135 lên 0.644 nhưng không sửa lỗi Cyclist. |
| lo5 | Rework | L-SIZE, Pedestrian | 0 | 1 | model | QC không có Pedestrian; batch sau sửa chỉ 2/10 trong khoảng kích thước (0.20), trung vị dài 0.982 m vượt giới hạn 0.9 m; audit đã đo một box dài 1.17 m. |
| lo6 | Rework | E2 lặp lại sau sửa L-Z | 3 | 2 | model | QC E2: 3/8 (37.5%), thêm 1 E1 nặng; fix log còn E2=73/192 sau khi giảm từ 135. |

## Luật quyết định

Áp dụng luật trong README trên **file cuối sau sửa**: Release khi cảnh báo đã được xác minh là nhầm hoặc chỉ còn lỗi lẻ; Hold khi cảnh báo còn lại chưa đủ bằng chứng; Rework khi một lỗi lặp theo class/lô vẫn còn sau sửa. Không lấy tổng số cờ script làm số box lỗi đã xác nhận. Vì QC được rút ngẫu nhiên theo lô, không có box Pedestrian ở lo3/lo5 và chỉ có hai Cyclist ở lo2; các tỷ lệ theo class trong `batch_report_sau_sua.json` cùng audit được dùng để không kết luận Release thiếu căn cứ.

Các ngưỡng phổ biến về kích thước Car còn xuất hiện ở nhiều lô nên không tự chúng quyết định Rework. Quyết định Rework ở lo2/lo4/lo5 dựa trên sai lệch riêng theo class còn lại sau sửa; lo3 giữ Hold vì cảnh báo Pedestrian chỉ dựa trên nhóm 7 box và chưa được QC trực tiếp. Chưa có đáp án công bố từ Coach; các quyết định là đánh giá nội bộ theo bằng chứng hiện có.
