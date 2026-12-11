# Pre-label có tiết kiệm công không · Nhóm `<điền mã nhóm>`

Frame Day 24 đã đo: `s01f24` · bản CSV sau khi sửa: `local/t1_final.csv` · lệnh: `python scripts/prelabel.py cost local/t1_pre.csv local/t1_final.csv --frame s01f24`

| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
|---|---:|---:|---:|---:|---:|
| pre-label → bản bạn sửa (`local/t1_final.csv`) | 30 | 1 | 0 | 3 | 3,5 |
| pre-label → Day 24 v1 (`local/day24_v1.csv`) | 19 | 3 | 9 | 3 | 7,2 |
| bản bạn sửa → Day 24 v1 | 22 | 3 | 9 | 0 | 4,2 |

Vẽ mới toàn bộ tốn 1 × số box (25,0 công cho 25 box ở Day 24 v1; 34,0 công cho 34 box ở `local/t1_final.csv`). Sửa pre-label tiết kiệm được: **71,2%** (`tiet_kiem = 0,712`, công sửa `7,2` so với `25,0` khi đối chiếu toàn frame với Day 24 v1; trong phạm vi xử lý 10 box đầu theo `pp_id` ở T1 và bổ sung 3 vật thể bị sót, công sửa là `3,5`, tiết kiệm **89,7%** `tiet_kiem = 0,897` và kéo phần lệch còn lại so với Day 24 v1 từ `7,2` xuống `4,2`).

Một lỗi `checks.py` bắt được: `s01f24/p31` (`pp_id=30`, `Car`, `pp_score=0,305`, `r=21,1 m`) có `69` điểm LiDAR bên trong hộp nhưng `0` điểm cao hơn `ground_z + 0,25 m`, bị luật `R_GROUND_ONLY` bắt đúng mã `E6` (box ma chỉ chứa điểm mặt đường `z ≈ -1,66 m`, đã bị xóa ở Day 24 v1); ngoài ra `R_DAY` bắt `7` cờ `E2` (ví dụ `p1` đáy lệch `+0,36 m`, `p18` bay `+1,59 m`). · Một lỗi nó bỏ sót: `3` vật thật model không dự đoán nên chưa có hộp (`E5`: `1 Bus` `r=19,9 m` với `1.041` điểm LiDAR và `2 Pedestrian` `r=14,8 m` & `15,2 m` với `107` và `121` điểm) vì `checks.py` chỉ kiểm trên danh sách hộp đầu vào; ngoài ra `p29` (`pp_id=28`, `Car` tại gốc xe `r=0,6 m`, `450` điểm thân xe) và `p26` (`pp_id=25`, `Pedestrian`, `r=45,0 m`, `18` điểm) là box ma bị xóa ở Day 24 v1 nhưng lọt qua `checks.py`.

## 3 box tôi tin

| Frame | box_id | Class | pp_score | Vì sao tin |
|---|---|---|---|---|
| s01f24 | p2 (`pp_id=1`) | Car | 0,951 | Xe cự ly gần `r=6,5 m`, chứa `2.021` điểm LiDAR (`2.015` điểm trên đất), đáy lệch mặt đất chỉ `+0,20 m` (`≤ 0,30 m`), giữ nguyên hoàn toàn (`dxyz=0,00 m`) ở `day24_v1.csv`. |
| s01f24 | p4 (`pp_id=3`) | Car | 0,928 | Xe cự ly gần `r=6,5 m`, chứa `1.978` điểm LiDAR (`1.962` điểm trên đất), đáy sát mặt đất (`+0,17 m`), giữ nguyên hoàn toàn ở `day24_v1.csv`. |
| s01f24 | p5 (`pp_id=4`) | Car | 0,925 | Xe cự ly `r=12,2 m`, chứa `1.333` điểm LiDAR (`1.328` điểm trên đất), kích thước `4,57 × 1,86 × 1,50 m` đúng Bảng 4.3, giữ nguyên hoàn toàn ở `day24_v1.csv`. |

## 3 box tôi không tin

| Frame | box_id | Class | pp_score | Vì sao không tin |
|---|---|---|---|---|
| s01f24 | p31 (`pp_id=30`) | Car | 0,305 | Bị `R_GROUND_ONLY` gắn cờ `E6`: `69` điểm trong hộp đều nằm trên mặt đường (`0` điểm trên đất), là box ma ở `r=21,1 m`, đã bị xóa ở `day24_v1.csv`. |
| s01f24 | p29 (`pp_id=28`) | Car | 0,331 | Nằm ngay sát tâm LiDAR (`r=0,6 m`, `x=-0,05, y=0,58`), kích thước nhỏ hơn chuẩn `3,91 × 1,66 × 1,53 m`, là hộp ma bám cụm điểm trên xe thu dữ liệu, đã bị xóa ở `day24_v1.csv`. |
| s01f24 | p28 (`pp_id=27`) | Car | 0,336 | Ở xa `r=36,7 m`, bị `R_PTS` gắn cờ `E6` vì chỉ có `4` điểm LiDAR bên trong hộp (`< 5` điểm) và `ground_z` quanh hộp quá thưa, đã bị xóa ở `day24_v1.csv`. |

Tôi tin model ở `Car` cự ly gần–trung bình (`r ≤ 30 m`) có `pp_score ≥ 0,80` vì trên `s01f24` có `9/10` box đầu (`p2–p10`, `pp_score` `0,803–0,951`) khớp nguyên vẹn `day24_v1.csv` (`dxyz=0,00 m`, riêng `p1` chỉ cần hạ `z` `-0,29` đến `-0,35 m`); ngược lại không tin các box có `pp_score < 0,68` (chiếm toàn bộ `9/9` box bị xóa ở Day 24 v1) và luôn phải rà thêm vật bị bỏ sót (`Bus`, `Pedestrian`).

> Ghi chú T1: Frame `s01f24` lấy từ dữ liệu Day 24 của nhóm (`local/pp_L2.json` và `r1_L2_T.csv`), không thuộc 6 lô Day 25 nên tốn `0` lượt từ ngân sách 40 lượt mở box.
