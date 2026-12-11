# Kế hoạch kiểm định · Nhóm 03235

## 1. Giả thuyết

- **H1 · L-Z:** Một số lô có độ cao đáy box lệch có hệ thống theo class. Bác bỏ nếu trung vị `z - h/2` lệch không quá `0,25 m` so với `REF_BASE`, hoặc khi mở box xác nhận không lặp lại cùng hướng.
- **H2 · L-SIZE:** Một số lô có kích thước box lệch có hệ thống. Bác bỏ nếu ít nhất 80% box của mỗi class đủ mẫu nằm trong Bảng 4.3 và trung vị không tạo cảnh báo.
- **H3 · L-XY:** Một số lô có tâm box lệch so với tâm điểm LiDAR bên trong box. Bác bỏ nếu trung vị độ lệch ngang không quá `0,30 m` hoặc có dưới 5 box đủ điểm để tính.
- **H4 · L-YAW:** Một số lô có Cyclist quay ngược so với Car gần nhất. Đây chỉ là tín hiệu; cần mở box và xem camera để xác nhận. Bác bỏ nếu có dưới 3 cặp Cyclist–Car hoặc tỷ lệ flip dưới 50%.

**Lưu ý hiệu chỉnh sau lượt chạy đầu:** `batch_rule_size` hiện dùng khoảng Bảng 4.3 nguyên bản, còn E3 cho phép dung sai 15%. Vì lượt chạy đầu gắn `L-SIZE` cho cả sáu lô, coi cờ này là tín hiệu sơ bộ; chưa dùng để kết luận lô cho tới khi đối chiếu ngưỡng và xác nhận box trong CVAT.

## 2. Chỉ số sẽ tính

| Chỉ số | Theo class/lô | Ngưỡng cảnh báo | Nguồn |
|---|---|---:|---|
| Trung vị đáy box `z - h/2` | Có, nếu tối thiểu 5 box | Lệch `> 0,25 m` | `REF_BASE`, `ctx.ground_z` |
| Trung vị dài/rộng/cao | Có | Đối chiếu Bảng 4.3 | `SIZES` |
| Tỷ lệ box trong Bảng 4.3 | Có | `< 80%` | `SIZES` |
| Độ lệch tâm box–LiDAR | Có, nếu tối thiểu 5 box đủ điểm | Khoảng cách `> 0,30 m` | `ctx.points_in` |
| Cyclist flip so với Car gần nhất | Theo lô | Tối thiểu 3 cặp và tỷ lệ `>= 50%` | `ctx.neighbors` |
| Tỷ lệ lỗi E1–E8 | Theo lô | Dùng để chọn box kiểm tra | `flags.csv` |

## 3. Ngân sách 40 lượt mở box

T1 dùng frame Day 24, không trừ ngân sách 6 lô hôm nay. Phân bổ ban đầu:

| Lô | T1 | Vòng 1 | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| lo1 | 0 | 2 | 2 | 0 | 3 | 7 |
| lo2 | 0 | 2 | 2 | 0 | 3 | 7 |
| lo3 | 0 | 2 | 2 | 0 | 3 | 7 |
| lo4 | 0 | 2 | 2 | 0 | 3 | 7 |
| lo5 | 0 | 2 | 2 | 0 | 2 | 6 |
| lo6 | 0 | 2 | 2 | 0 | 2 | 6 |
| **Cộng** | **0** | **12** | **12** | **0** | **16** | **40** |

Nếu thực tế T1 có mở box thuộc 6 lô, phải trừ số đó khỏi cột dự phòng và ghi thay đổi ở cuối file trước khi tiếp tục.

Cách chọn box: ưu tiên box có cảnh báo nặng nhất, sau đó chọn box khác frame/class để tránh kết luận từ một mẫu. Khi nghi lỗi cả lô, mở tối đa 3 box để xác nhận trước khi sửa. Sau sửa, mở ít nhất 2 box khác để xác minh.

## 4. Điều kiện dừng và kết luận

- Không kết luận lỗi cả lô chỉ từ một box.
- Chỉ sửa cả lô khi chỉ số script vượt ngưỡng và box mở xác nhận cùng một hướng/sai số.
- Nếu chỉ còn lỗi lẻ, ghi mã E tương ứng vào ticket và không gán lỗi cả lô.
- Nếu sau sửa vẫn còn lỗi cả lô, dùng `Rework` hoặc `Hold` theo bằng chứng sau sửa; nếu đã sửa hết lỗi cả lô thì đánh giá theo file cuối.
- Không vượt tổng ngân sách 40 lượt `opened=Y`.

## 5. Thay đổi sau khóa

- Chưa có.
