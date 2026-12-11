# Ghi chú script · Nhóm `<điền mã nhóm>`

## 1. Quy tắc script bắt được

`src/batch_checks.py` chạy trên toàn bộ 6 lô và xuất một mục báo cáo cho mỗi lô.

- Quy tắc box: E2 cho đáy box lệch mặt đất, E3 cho kích thước ngoài khoảng cho phép và E6 cho box có quá ít điểm LiDAR bên trong.
- `batch_rule_base`: cảnh báo `L-Z` khi trung vị đáy box theo class lệch hơn `0,25 m` so với `REF_BASE`, với tối thiểu 5 box.
- `batch_rule_size`: cảnh báo `L-SIZE` khi dưới 80% box của một class nằm trong Bảng 4.3, với tối thiểu 5 box.
- `batch_rule_xy`: cảnh báo `L-XY` khi trung vị độ lệch tâm box–tâm điểm LiDAR lớn hơn `0,30 m`, với tối thiểu 5 box đủ điểm.
- `batch_rule_yaw`: cảnh báo `L-YAW` khi có ít nhất 3 cặp Cyclist–Car gần nhau và ít nhất 50% Cyclist lệch yaw trên 135 độ so với Car gần nhất.

## 2. Cảnh báo nhầm cần kiểm tra bằng CVAT

- `E2` có thể cảnh báo nhầm khi vòng ground quanh box quá thưa, địa hình không phẳng hoặc box bị che.
- `E3` có thể cảnh báo nhầm với Truck/Bus có kích thước hợp lệ nhưng nằm gần biên khoảng tham chiếu.
- `E6` không phân biệt hoàn hảo box ma với vật bị che hoặc vật ở xa ít điểm.
- `L-YAW` chỉ là tín hiệu hình học; phải xem góc nhìn bên/camera trước khi kết luận lỗi cả lô.

Sau khi chạy trên dữ liệu thật, bổ sung lô, class, frame và số liệu của từng cảnh báo nhầm vào mục này.

## 3. Những thứ script có thể bỏ sót

- Lỗi class, box thiếu và box ma cần được phát hiện bằng đối chiếu CVAT/QC, không chỉ bằng các trung vị.
- Lỗi chỉ xuất hiện ở một hoặc vài box có thể không vượt ngưỡng batch.
- Class có dưới 5 box không đủ mẫu cho các luật trung vị.
- Điểm LiDAR bị che hoặc nằm ngoài box có thể làm yếu chỉ số `L-XY` và `E6`.
- Lỗi occlusion cần xem trực tiếp camera.

Các mục bỏ sót phải được bù bằng nhật ký mở box, `qc.csv` và ticket lỗi.
