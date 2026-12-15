# Cắt lát — Nhóm 04n

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số, ví dụ `71,2% (412/579)`. Lát có mẫu số dưới 30 thì ghi rõ là ít mẫu. Dùng cùng điều kiện lọc hộp nhãn cho v1 và v2. Một hộp được tính vào tử số khi `lab_match >= 0`. Xem ví dụ ở mục 5 của `docs/lab-day28.html`.

Gộp 5 sequence, mẫu số chung 6816 hộp nhãn, BEV IoU ≥ 0,3. Không lát nào có mẫu số dưới 30 (nhỏ nhất là Class 3: 155).

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Khoảng cách 0–10 m | khoảng cách BEV từ tâm hộp nhãn tới xe ego, < 10 m | 92,3% (492/533) | 91,2% (486/533) | Giảm 1,1 điểm (−6 TP). Gần như không đổi. |
| Khoảng cách 10–25 m | 10 m ≤ khoảng cách < 25 m | 87,7% (1594/1818) | 79,8% (1451/1818) | Giảm 7,9 điểm (−143 TP), nhiều nhất trong trục khoảng cách. |
| Khoảng cách ≥ 25 m | khoảng cách ≥ 25 m | 80,6% (3597/4465) | 78,4% (3501/4465) | Giảm 2,2 điểm (−96 TP). Thấp nhất ở cả hai bản. |
| Class 1 | `cls == 1` | 82,8% (3808/4597) | 82,4% (3787/4597) | Giảm 0,4 điểm. Lát lớn nhất (67% số hộp). |
| Class 2 | `cls == 2` | 91,0% (202/222) | 91,0% (202/222) | Không đổi. |
| Class 3 | `cls == 3` | 80,6% (125/155) | 80,6% (125/155) | Không đổi. |
| Class 4 | `cls == 4` | 83,9% (1107/1320) | 82,8% (1093/1320) | Giảm 1,1 điểm (−14 TP). |
| Class 5 | `cls == 5` | 84,5% (441/522) | 44,3% (231/522) | **Giảm 40,2 điểm (−210 TP).** Chiếm khoảng 86% mức giảm của cả tập. |
| < 8 điểm LiDAR trong hộp | theo cột `n_points` với `src=label` của `support.csv` | 8,2% (73/888) | 8,0% (71/888) | Thấp ở cả hai bản, hầu như không đổi. |
| ≥ 8 điểm LiDAR trong hộp | như trên, `n_points ≥ 8` | 94,6% (5610/5928) | 90,5% (5367/5928) | Giảm 4,1 điểm (−243 TP). |
| Gần khoảng đứt dữ liệu | trong vòng 1 frame quanh một khoảng đứt (gap − 1, gap, gap + 1) | 88,8% (757/852) | 85,2% (726/852) | Cao hơn vùng ngoài gap ở cả hai bản. Giảm 3,6 điểm. |
| Ngoài vùng gap | các frame còn lại | 82,6% (4926/5964) | 79,0% (4712/5964) | Giảm 3,6 điểm, bằng vùng gần gap. |
| Frame 0–19 | `frame < 20` | 88,0% (2427/2758) | 83,8% (2310/2758) | Giảm 4,2 điểm. |
| Frame 20–39 | `20 ≤ frame < 40` | 83,2% (1808/2174) | 79,2% (1722/2174) | Giảm 4,0 điểm. |
| Frame 40–59 | `frame ≥ 40` | 76,9% (1448/1884) | 74,6% (1406/1884) | Giảm 2,3 điểm. Thấp nhất ở cả hai bản. |
| Thiếu số điểm | không có dòng `src=label` trong `support.csv` | 0/0 | 0/0 | Lát rỗng: mọi hộp nhãn đều có số điểm. |

Kiểm tra: mẫu số của từng trục (khoảng cách, số điểm, frame, gap, class) đều cộng ra 6816. Tử số cộng ra 5683 (v1) và 5438 (v2), khớp `metrics_repro.md`.

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

**Class 5**: 84,5% (441/522) → 44,3% (231/522), giảm 40,2 điểm, tức 210 trong tổng 245 TP mất đi. Các class khác gần như không đổi (Class 1 −21 TP, Class 4 −14 TP, Class 2 và 3 bằng 0). Bỏ Class 5 thì recall gộp chỉ giảm từ 83,3% (5242/6294) xuống 82,7% (5207/6294), tức 0,6 điểm. Vì vậy kết luận "recall v2 giảm 3,6 điểm" chủ yếu là sự cố của một class, không phải suy giảm đều.

Trục khoảng cách cho thấy mức giảm tập trung ở 10–25 m (−7,9 điểm, −143 TP), nhiều gấp rưỡi khoảng ≥ 25 m (−96 TP) dù khoảng này ít hộp hơn. Chưa kiểm xem Class 5 có dồn ở dải 10–25 m hay không.

Khớp ghép không xét class, nên hộp Class 5 bị tính là miss khi v2 không có hộp dự đoán nào đủ IoU ở vị trí đó, chứ không phải do nhầm class. Đây là giả thuyết cần kiểm ở T4: v2 mất khả năng phát hiện vật Class 5 (nghiêng MDL) hay nhãn Class 5 có vấn đề (LBL).

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **< 8 điểm LiDAR trong hộp**: 8,2% (73/888) ở v1 và 8,0% (71/888) ở v2. Có 888 hộp (13% số nhãn) mà cả hai bản gần như không bắt được. Chúng gây 815/1133 lần miss của v1 (72%) và 817/1378 lần miss của v2 (59%). Ít điểm thì thường do cảm biến (SNS) hoặc nhãn đặt vào vật gần như không có điểm (LBL), nên khó quy cho mô hình.
- **Frame 40–59**: 76,9% (v1) và 74,6% (v2), thấp nhất theo thời gian ở cả hai bản. Recall giảm dần theo vị trí trong sequence ở cả v1 (88,0% → 83,2% → 76,9%) lẫn v2, nên hiện tượng này có từ trước v2.
- **≥ 25 m**: 80,6% và 78,4%, thấp nhất theo khoảng cách ở cả hai bản. Xa thì điểm thưa, hướng SNS.

## Phân tích theo thời gian và khoảng đứt dữ liệu

- Vùng gần gap (±1 frame) có recall **cao hơn** vùng ngoài gap (88,8% so với 82,6% ở v1, 85,2% so với 79,0% ở v2), và mức giảm v1 → v2 bằng nhau (3,6 điểm). Về recall, khoảng đứt không giải thích được lỗi của v2.
- Mức giảm v1 → v2 lớn nhất ở đầu và giữa sequence (4,2 và 4,0 điểm), nhỏ hơn ở cuối (2,3 điểm).

## Số track lỗi quanh khoảng đứt dữ liệu

Đếm số track (nhãn hoặc dự đoán) có ít nhất một sự kiện lỗi (miss, fp, id, cls, yaw, size) ở mỗi frame, trung bình theo frame. Vùng gap là gap ± 1 frame (3 frame mỗi gap). IoU ≥ 0,3. Ô ghi `tổng track-frame lỗi / số frame = trung bình`.

| Sequence | Gap (frame) | v1 trong gap | v1 ngoài gap | v2 trong gap | v2 ngoài gap |
| --- | --- | --- | --- | --- | --- |
| sequence_01 | không có | 0/0 | 324/60 = 5,4 | 0/0 | 476/60 = 7,9 |
| sequence_02 | 28, 49, 52 | 9/9 = 1,0 | 83/51 = 1,6 | 12/9 = 1,3 | 204/51 = 4,0 |
| sequence_03 | 5, 21 | 81/6 = 13,5 | 357/54 = 6,6 | 91/6 = 15,2 | 440/54 = 8,1 |
| sequence_04 | 4, 7 | 17/6 = 2,8 | 334/54 = 6,2 | 30/6 = 5,0 | 414/54 = 7,7 |
| sequence_05 | 3, 20, 26, 29, 36 | 38/15 = 2,5 | 226/45 = 5,0 | 68/15 = 4,5 | 289/45 = 6,4 |
| **Gộp** | | 145/36 = 4,0 | 1324/264 = 5,0 | 201/36 = 5,6 | 1823/264 = 6,9 |

- Gộp 5 sequence, vùng gap có ít track lỗi mỗi frame hơn ngoài gap (v1: 4,0 so với 5,0; v2: 5,6 so với 6,9). Khoảng đứt dữ liệu không giải thích được mức tăng lỗi của v2. Giả thuyết PRC không được ủng hộ ở mức toàn tập.
- Mức tăng lỗi chủ yếu nằm ngoài vùng gap: tổng track-frame lỗi tăng 555 (1469 → 2024), trong đó 499 ở ngoài gap.
- sequence_01 không có gap nhưng có số track lỗi mỗi frame cao nhất (5,4 → 7,9) và tăng nhiều nhất (+152 track-frame). Lỗi tăng của v2 không gắn với khoảng đứt.
- Ngoại lệ: sequence_03, vùng gap có số track lỗi gấp khoảng 2 lần ngoài gap ở cả hai bản (13,5 so với 6,6 ở v1; 15,2 so với 8,1 ở v2). Vì v1 cũng lỗi đúng vùng này, đó có thể là vấn đề của dữ liệu hoặc quy trình chứ không riêng v2. Hạn chế: chỉ 6 frame (2 gap), không đủ để kết luận.
- Cần kiểm ở T4: các episode sequence_03 có cột `gap` = "có" (`python -m evalkit --episodes sequence_03`), so v1 và v2 trên cùng hộp nhãn và frame, rồi đo số track lỗi quanh frame 5 và 21.
- Ngoại lệ: sequence_03, vùng gap có số track lỗi gấp khoảng 2 lần ngoài gap ở cả hai bản (13,5 so với 6,6 ở v1; 15,2 so với 8,1 ở v2). Vì v1 cũng lỗi đúng vùng này, đó có thể là vấn đề của dữ liệu hoặc quy trình chứ không riêng v2. Hạn chế: chỉ 6 frame (2 gap), không đủ để kết luận.

