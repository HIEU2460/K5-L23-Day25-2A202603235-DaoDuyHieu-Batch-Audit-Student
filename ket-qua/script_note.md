# Ghi chú script · Nhóm 03235

## 1. Quy tắc script bắt được

`src/batch_checks.py` chạy trên toàn bộ 6 lô và xuất một mục báo cáo cho mỗi lô.

- Quy tắc box: E2 cho đáy box lệch mặt đất, E3 cho kích thước ngoài khoảng cho phép và E6 cho box có quá ít điểm LiDAR bên trong.
- `batch_rule_base`: cảnh báo `L-Z` khi trung vị đáy box theo class lệch hơn `0,25 m` so với `REF_BASE`, với tối thiểu 5 box.
- `batch_rule_size`: cảnh báo `L-SIZE` khi dưới 80% box của một class nằm trong Bảng 4.3, với tối thiểu 5 box.
- `batch_rule_xy`: cảnh báo `L-XY` khi trung vị độ lệch tâm box–tâm điểm LiDAR lớn hơn `0,30 m`, với tối thiểu 5 box đủ điểm.
- `batch_rule_yaw`: cảnh báo `L-YAW` khi có ít nhất 3 cặp Cyclist–Car gần nhau và ít nhất 50% Cyclist lệch yaw trên 135 độ so với Car gần nhất.

## 2. Kết quả lượt chạy đầu và cảnh báo cần kiểm tra

Lượt chạy đầu trên dữ liệu có 516 cờ box và gắn `L-SIZE` cho cả sáu lô. Báo cáo JSON còn ghi các cờ bổ sung: `L-Z` ở lo1, lo3, lo4, lo6; `L-XY` ở lo1, lo2, lo6. Cờ `L-SIZE` đang được chọn làm loại chính nên phần evidence của các loại bổ sung chưa được giữ đầy đủ.

Không kết luận cả sáu lô đều lỗi kích thước từ kết quả này. Luật batch hiện yêu cầu box nằm trong khoảng Bảng 4.3 nguyên bản, trong khi E3 cho phép dung sai 15%; cần rà lại ngưỡng, chạy lại script và xác nhận các box trong CVAT. 516 cờ là cảnh báo của script, không phải số lượt mở box.

Đối chiếu với `audit_log.csv` và `fix_log.csv` sau khi mở box:

- **`L-SIZE` đúng ở lo4 (`Car`)**: 0/135 Car đạt Bảng 4.3, có 49 cờ E3; scale `1.1765` đưa trung vị từ 3.54 × 1.49 × 1.27 m lên 4.16 × 1.75 × 1.50 m và E3 giảm 49 → 2.
- **`L-SIZE` ở lo2/lo5 cần đánh giá lại theo class**: audit ban đầu mở một số box hợp lệ nên tạm xem cảnh báo là nhầm/lỗi lẻ. Đối chiếu file cuối cho thấy lo2 chỉ có `16/30` Cyclist trong khoảng kích thước; lo5 có `2/10` Pedestrian trong khoảng và median chiều dài `0.982 m`. Mẫu QC chỉ có 2 Cyclist ở lo2 và không có Pedestrian ở lo5, nên chưa phủ định được các sai lệch theo class. P3 giữ Rework cho hai lô trong `decision.md`; box audit đơn lẻ không đại diện cho toàn class.
- **`L-XY` nhầm ở lo2**: box kiểm tra khớp cụm xe; lệch centroid do mật độ/quét LiDAR, không phải dịch đồng bộ cả lô.
- **Script bỏ sót `L-YAW` ở lo3**: kiểm tra xác nhận 9/13 cặp Cyclist song song với Car lệch trên 135° (69,2%); luật script chỉ thấy 7/17 = 0,412, thấp hơn ngưỡng 0,5 nên không gắn cờ. Sau xoay Cyclist, tỷ lệ kiểm tra giảm còn 4/13 = 30,8%.
- Các chẩn đoán đã xác nhận khác: `L-XY` lo1 và `L-Z` lo6; chúng được sửa và xác minh theo `fix_log.csv`.

## 3. Cảnh báo nhầm cần kiểm tra bằng CVAT

- `E2` có thể cảnh báo nhầm khi vòng ground quanh box quá thưa, địa hình không phẳng hoặc box bị che.
- `E3` có thể cảnh báo nhầm với Truck/Bus có kích thước hợp lệ nhưng nằm gần biên khoảng tham chiếu.
- `E6` không phân biệt hoàn hảo box ma với vật bị che hoặc vật ở xa ít điểm.
- `L-YAW` chỉ là tín hiệu hình học; phải xem góc nhìn bên/camera trước khi kết luận lỗi cả lô.

Các kết quả trên là đối chiếu sau review; dùng audit log và QC cuối để hoàn tất đánh giá false positive/false negative.

## 4. Những thứ script có thể bỏ sót

- Lỗi class, box thiếu và box ma cần được phát hiện bằng đối chiếu CVAT/QC, không chỉ bằng các trung vị.
- Lỗi chỉ xuất hiện ở một hoặc vài box có thể không vượt ngưỡng batch.
- Class có dưới 5 box không đủ mẫu cho các luật trung vị.
- Điểm LiDAR bị che hoặc nằm ngoài box có thể làm yếu chỉ số `L-XY` và `E6`.
- Lỗi occlusion cần xem trực tiếp camera.

Các mục bỏ sót phải được bù bằng nhật ký mở box, `qc.csv` và ticket lỗi.
