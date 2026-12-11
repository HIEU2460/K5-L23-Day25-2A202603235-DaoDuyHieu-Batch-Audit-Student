# Báo cáo cá nhân · Phạm Hoàng Minh (2A202603064)

**Mã vai:** P3 · **Nhóm:** 03235 · **Lớp:** H209

## Phần việc đã làm

- Tổng hợp bằng chứng audit, viết báo cáo lỗi model và bốn ticket cho L-XY, L-YAW, L-SIZE và L-Z.
- So sánh cờ script với box đã được người mở xác minh; ghi rõ cờ tự động không đồng nghĩa box lỗi.
- Đã rút và chấm QC 60 box có seed `03235`, tối thiểu 8 box/lô, đối chiếu file cuối sau sửa; ghi code, mức độ và số liệu point cloud trong `ket-qua/qc.csv`.
- Hoàn thiện `decision.md` và `diagnosis.json`: lo1/lo2/lo4/lo5/lo6 Rework, lo3 Hold vì còn cảnh báo L-Z ở Pedestrian nhưng QC không có box class này.
- Nhật ký hiện ghi 34/40 lượt mở box đã dùng; trong đó P3 có 11 lượt mở theo T4.

## Tự đối chiếu T1–T4

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
|---|---|---|---|
| T1 · Frame đo mốc đối chiếu | Không thuộc phần được ghi cho P3 trong phân công hiện có. | Báo cáo T1 trong repo ghi 7 cờ E2, một E6 có 69 điểm chỉ là mặt đường, và 3 vật thể bị bỏ sót ở Day 24. | Đối chiếu T1 với người phụ trách P2 nếu cần đưa chi tiết vào slide. |
| Lô của tôi ở vòng 1 | lo5 ban đầu tưởng lỗi Pedestrian là lẻ, nhưng số liệu cuối cho thấy sai kích thước còn theo class; lo6 có L-Z trên nhiều class. | lo5 có Pedestrian dài `1.17 m`, batch sau sửa chỉ `2/10` trong khoảng kích thước; QC ngẫu nhiên không lấy Pedestrian. lo6 có `135/192` box E2 trước sửa. | Giữ Rework lo5 đến khi sửa và xác minh class Pedestrian; giữ Rework lo6 vì QC xác nhận E2 còn lặp. |
| Lô của tôi ở vòng 2 | lo3: Cyclist bị lật hướng; lo4: Car bị co nhỏ đồng loạt. | lo3 có mẫu lệch `170.5–172.0°`; lo4 median Car trước sửa `3.54×1.49×1.27 m`, `0/135` trong khoảng kích thước. | Đánh giá residual sau sửa trên mẫu QC mới, không dùng lại các box đã mở. |
| Lô của tôi ở vòng 3 | lo1: offset XY đã sửa; lo2: kiểm tra Truck hợp lệ và không sửa lô. | lo1 E6 giảm `18 → 5`, hai box xác minh tăng điểm trong box `468 → 1023` và `535 → 742`; lo2 Truck có 157 điểm, `dz=+0.18 m`. | Xác nhận file cuối lo2 và hoàn thành QC cho cả hai lô. |
| Một cảnh báo của script mà ban đầu tôi cho là nhầm | Tôi đổi nhận định: L-SIZE Pedestrian lo5 còn sai theo class. | Batch sau sửa có median dài `0.982 m`, chỉ `2/10` trong khoảng; audit đã mở box `s01f18/p21` dài `1.17 m`. | QC ngẫu nhiên không có Pedestrian, nên cần lấy mẫu phân tầng sau khi sửa để xác minh. |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | Cyclist ở lo3 không thể giữ hướng pre-label. | `s03f45/p29` lệch `172.0°` so với Car cùng chiều; áp dụng sửa yaw riêng cho Cyclist. | Kiểm tra box Cyclist ở frame mới sau sửa. |

**Một điều tôi đổi hoặc còn phân vân:** Tôi không còn xem cờ của script là kết luận. Ở lo4, phép scale cải thiện median Car rõ rệt nhưng không sửa sai lệch L-Z Cyclist còn lại. Tôi cũng phát hiện cần phân tầng theo class: mẫu ngẫu nhiên không có Pedestrian ở lo3/lo5 và chỉ có 2 Cyclist ở lo2.

## Trạng thái sau QC

- Quyết định hiện tại: lo1/lo2/lo4/lo5/lo6 Rework; lo3 Hold. Bằng chứng chi tiết ở `ket-qua/decision.md` và `ket-qua/diagnosis.json`.
- CVAT local không có task Day 25; theo xác nhận Coach, QC đã xem point cloud cục bộ. Không gửi dữ liệu ra dịch vụ ngoài.
- Chưa có đáp án công bố từ Coach để đối chiếu “điều nhóm bỏ sót”; slide nêu đây là nhận định nội bộ sau QC, không phải đáp án chính thức.

## Exit ticket

1. **Lỗi lô và lỗi một box khác nhau thế nào?** Lỗi lô lặp cùng hướng trên nhiều box/class trong cùng lô, còn lỗi một box là bất thường riêng lẻ. Ví dụ lo6 có L-Z với trung vị đáy lệch mặt đất `+0.535 m` và `135/192` box E2; đây không phải kết luận từ một box đơn.
2. **Bằng chứng nào giữ hay hoàn tác phép sửa?** Với lo3, tỷ lệ lật theo luật batch giảm `7/17 (41.2%) → 3/17 (17.6%)`; xác minh trên box khác cho thấy lệch yaw `177.3° → 2.8°` và `165.0° → 15.0°`, nên bằng chứng ủng hộ giữ sửa yaw. Dù vậy, lô vẫn Hold do cảnh báo L-Z Pedestrian chưa được mẫu QC kiểm tra.
3. **Nếu chỉ còn 7 box đủ điều kiện QC thì làm gì?** Giữ quyết định Hold vì chưa đủ 8 box/lô; ghi `qc_shortfall` và số box thực tế trong `decision.md`, đồng thời ghi bằng chứng/`final_file` và nguyên nhân nếu Hold trong `diagnosis.json`.
