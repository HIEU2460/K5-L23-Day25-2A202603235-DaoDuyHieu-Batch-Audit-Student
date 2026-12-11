# Báo cáo cá nhân · Day 25 · Đào Duy Hiếu (`P1`)

- **Họ và tên:** Đào Duy Hiếu
- **MSSV:** `2A202603235` *(tên file dùng tiền tố số `202603235` để khớp kiểm tra báo cáo của labkit)*
- **Mã vai:** `P1` (kế hoạch audit, script batch, đọc kết quả và kiểm tra các lô theo vòng T4)

## Phần việc đã làm

- Viết kế hoạch audit và phân bổ ngân sách mở box 40 lượt trong `ket-qua/audit_plan.md`.
- Hoàn thiện các luật batch trong `src/batch_checks.py`, chạy trên sáu lô và ghi kết quả vào `ket-qua/batch_report.json` cùng `ket-qua/flags.csv`.
- Đọc cảnh báo ở vòng 1 cho `lo1`, `lo2`; tham gia sửa `lo5`, `lo6` ở vòng 2; xác minh sau sửa `lo3`, `lo4` ở vòng 3. Các lượt được ghi với reviewer `P1` trong `ket-qua/audit_log.csv`.
- Cập nhật `ket-qua/script_note.md` bằng cách đối chiếu cảnh báo với nhật ký mở box và sửa.

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
|---|---|---|---|
| T1 · Frame đo mốc đối chiếu | T1 do Phạm Vũ Tùng Dương (P2) thực hiện trên frame Day 24; tôi không trực tiếp đo frame này. | Kết quả T1 và bằng chứng được ghi trong `ket-qua/prelabel_report.md`. | Đối chiếu phần báo cáo T1 với template trước khi khóa bài. |
| Lô của tôi ở vòng 1 (`lo1`, `lo2`) | `lo1` có lệch XY theo lô; `lo2` không có lỗi cả lô được xác nhận. | `lo1/s01f29:p4` và `lo1/s03f21:p2` rỗng điểm do hộp lệch; `lo2/s01f05:p4` là cảnh báo E3 nhầm class xe lớn, còn `lo2/s01f05:p3` là lỗi E2 lẻ. | Không sửa toàn lô lo2; dùng mẫu QC để kiểm tra lỗi lẻ còn lại. |
| Lô của tôi ở vòng 2 (`lo5`, `lo6`) | Giữ nguyên lo5; sửa độ cao cả lô lo6 xuống `0,45 m`. | Lo5 có Car hợp lệ (`dz=+0,09 m`, `+0,20 m`); lo6 có 135/192 box E2 và hai box kiểm tra bay `+0,45–0,50 m`. Sau sửa, trung vị `base-ground` giảm `+0,535 → +0,085 m`, E2 giảm `135 → 73`. | QC file cuối của lo5 và `lo6_fixed.json`; xem lại các E2 còn lại trong lo6. |
| Lô của tôi ở vòng 3 (`lo3`, `lo4`) | Xác minh phép sửa yaw của Cyclist ở lo3 và scale Car ở lo4 có cải thiện trên box mới. | Lo3: yaw sai so với xe cùng làn giảm `177,3° → 2,8°` và `165,0° → 15,0°`. Lo4: Car tăng từ `3,54×1,49×1,26 m` lên `4,16×1,75×1,48 m`; điểm bên trong tăng ở hai box xác minh. | Tỷ lệ flip lo3 vẫn `4/13`; cần dùng QC/camera để phân biệt xe đạp ngược chiều thật với lỗi còn sót. |
| Một cảnh báo của script mà tôi cho là nhầm | `L-SIZE` không đúng ở lo2 và lo5; `L-XY` không đúng ở lo2. | Audit xác nhận box kích thước lo2 hợp lệ, box lo5 chủ yếu bình thường (chỉ có lỗi Pedestrian lẻ), và Car lo2 khớp cụm điểm dù centroid bị lệch do quét LiDAR. | Hiệu chỉnh ngưỡng batch theo bằng chứng; không kết luận lỗi cả lô chỉ từ tỷ lệ nằm trong Bảng 4.3 nguyên bản. |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `lo1/s01f29:p4` ban đầu có thể bị coi là box ma vì không có điểm bên trong; review cho thấy lỗi do lệch XY đồng bộ của lô. | Sau thử dịch `dx=-0,4 m`, `dy=+0,4 m`, box có điểm LiDAR trở lại; toàn lô có E6 giảm `18 → 5`. | Giữ phép dịch có điều kiện theo xác minh box mới và theo dõi E6 còn lại. |

**Điều tôi còn phân vân sau khi đối chiếu:** lo3 còn `4/13` cặp Cyclist–Car lệch hướng trên 135° sau sửa. Chưa đủ bằng chứng để kết luận tất cả là lỗi model; cần đối chiếu QC và camera nếu được phép.

## Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào?** Lỗi cả lô lặp cùng hướng trên nhiều box trong cùng class/lô; lỗi một box chỉ xuất hiện riêng lẻ. Ví dụ `L-Z` lo6: trung vị `base-ground` ban đầu là `+0,535 m`, và 135/192 box có E2; sau dịch `dz=-0,45 m`, trung vị còn `+0,085 m`.

2. **Khi nào giữ phép sửa?** Giữ khi chỉ số theo lô cải thiện và các box mới chưa dùng lúc chẩn đoán cũng xác nhận cải thiện. Ở lo6, E2 giảm `135 → 73`, trung vị `base-ground` giảm `+0,535 → +0,085 m`; hai box xác minh mới có `dz` từ `+0,59 m` xuống `+0,14 m`. Nếu chỉ số hoặc box kiểm tra xấu đi thì hoàn tác.

3. **Nếu sau sửa chỉ còn 7 box đủ điều kiện QC thì làm gì?** Chọn `Hold`, xem hết 7 box và ghi `qc_shortfall` cùng `root_cause` hợp lệ trong `ket-qua/diagnosis.json`; giải thích trong `ket-qua/decision.md` và bù mẫu từ lô khác để đạt tổng QC theo quy định.
