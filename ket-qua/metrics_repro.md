# Tái lập số liệu — Nhóm 04n

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0 | 5683/6816 | Khớp công bố, dùng đúng giao thức của đội mô hình (BEV IoU ≥ 0,3, khớp 1–1 tham lam, không xét class). |
| Recall | v2 | 79,8% | 79,8% | 0 | 5438/6816 | Khớp công bố. Mẫu số không đổi (6816) nên recall giảm hoàn toàn do TP giảm 245 (5683 → 5438). |
| Precision | v1 | 96,8% | 96,8% | 0 | 5683/5869 | Khớp công bố. |
| Precision | v2 | 95,9% | 95,9% | 0 | 5438/5673 | Khớp công bố. Số hộp dự đoán giảm 196 nhưng TP giảm 245, nên số hộp dự đoán không khớp tăng từ 186 lên 235. |
| IDSW | v1 | 49 | 49 | 0 | 18+0+12+10+9 = 49 | Khớp công bố. Số đếm lần pred ID đổi giữa hai lần khớp của cùng track nhãn, cộng 5 sequence. |
| IDSW | v2 | 94 | 94 | 0 | 25+11+22+20+16 = 94 | Khớp công bố. Cách đếm như v1. |
| Frag | v1 | 207 | 207 | 0 | 57+26+33+50+41 = 207 | Khớp công bố. Số đoạn nhãn liên tiếp được khớp trừ một cho mỗi track đã từng khớp, cộng 5 sequence. |
| Frag | v2 | 225 | 225 | 0 | 62+32+34+54+43 = 225 | Khớp công bố. Cách đếm như v1. |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện, ghi số đếm và cách đếm vào cột bằng chứng.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |
| **Gộp** | 6816 | 5869 | 5683 | 83,4% | 96,8% | 49 | 207 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |
| **Gộp** | 6816 | 5673 | 5438 | 79,8% | 95,9% | 94 | 225 |

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3 (mặc định của `evalkit`).
- Cách khớp: khớp 1–1 tham lam theo IoU trên từng frame (cặp IoU cao nhất khớp trước).
- Có xét class không: không, bỏ qua class khi ghép.
- Cách gộp sequence: cộng tử số và mẫu số của 5 sequence rồi mới chia (không lấy trung bình các tỉ lệ). IDSW và Frag cộng số đếm.
- Nếu có số không khớp công bố: không có số nào lệch (chênh lệch 0 ở cả 8 chỉ số, v1 và v2), nên chưa cần đổi `--iou` hay `--consecutive-idsw` để giải thích. Các phép thử độ nhạy này chưa chạy.   