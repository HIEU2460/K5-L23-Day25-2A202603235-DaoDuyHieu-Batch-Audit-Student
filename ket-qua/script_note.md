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

- `lo4` Car có trung vị kích thước 3.54 × 1.49 × 1.27 m và tỷ lệ trong Bảng 4.3 là 0/135; cần ưu tiên kiểm tra giả thuyết kích thước.
- `lo5` Pedestrian có trung vị chiều dài 0.98 m, vượt biên trên 0.9 m; kiểm tra đây có phải sai lệch lặp lại hay đặc điểm box đơn lẻ.
- Các cờ `L-Z`/`L-XY` nêu trên cũng cần xem bằng chứng theo class và xác nhận box trước khi kết luận.

## 3. Cảnh báo nhầm cần kiểm tra bằng CVAT

- `E2` có thể cảnh báo nhầm khi vòng ground quanh box quá thưa, địa hình không phẳng hoặc box bị che.
- `E3` có thể cảnh báo nhầm với Truck/Bus có kích thước hợp lệ nhưng nằm gần biên khoảng tham chiếu.
- `E6` không phân biệt hoàn hảo box ma với vật bị che hoặc vật ở xa ít điểm.
- `L-YAW` chỉ là tín hiệu hình học; phải xem góc nhìn bên/camera trước khi kết luận lỗi cả lô.

Sau khi chạy trên dữ liệu thật, bổ sung lô, class, frame và số liệu của từng cảnh báo nhầm vào mục này.

## 4. Những thứ script có thể bỏ sót

- Lỗi class, box thiếu và box ma cần được phát hiện bằng đối chiếu CVAT/QC, không chỉ bằng các trung vị.
- Lỗi chỉ xuất hiện ở một hoặc vài box có thể không vượt ngưỡng batch.
- Class có dưới 5 box không đủ mẫu cho các luật trung vị.
- Điểm LiDAR bị che hoặc nằm ngoài box có thể làm yếu chỉ số `L-XY` và `E6`.
- Lỗi occlusion cần xem trực tiếp camera.

Các mục bỏ sót phải được bù bằng nhật ký mở box, `qc.csv` và ticket lỗi.
