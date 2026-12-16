# Báo cáo gửi đội mô hình — Nhóm 04n

**Hold v2.** Recall gộp giảm 3,6 điểm phần trăm, từ **83,4% (5683/6816)** xuống **79,8% (5438/6816)**. Class 5 chiếm **210/245** lượt khớp bị mất (85,7%), còn IDSW tăng 45 lần đổi ID (49 → 94).

## Phân loại nguyên nhân

| Mô hình (MDL) | Cảm biến (SNS) | Nhãn (LBL) | Quy trình (PRC) |
| --- | --- | --- | --- |
| 20/40 (50%) | 9/40 (22,5%) | 8/40 (20%) | 3/40 (7,5%) |

Sau phản biện #31–35, nhóm giữ 4 mã và đổi #33 từ PRC sang LBL theo nhận định của Quang. [Mẫu v2](../../ket-qua/triage.json) ưu tiên một số loại lỗi và ca kéo dài nên chưa đủ chứng cứ để quy phần chênh lệch recall cho từng nguyên nhân hay suy rộng cho cả 1.009 episode.

## Phát hiện và khuyến nghị

| # | Giả thuyết | Bằng chứng | Việc cần làm | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL · Class 5 | Recall giảm 40,2 điểm, từ 84,5% (441/522) xuống 44,3% (231/522). Các lớp khác gộp lại chỉ giảm 0,6 điểm. | So cùng hộp và frame ở hai bản, ưu tiên ca v1 khớp nhưng v2 bỏ sót. | Cao |
| 2 | SNS · #31, #32, #34 | Lần lượt 3/4, 4/4 và 12/12 frame lỗi có 0 điểm. V1 khớp 0/4, 0/4 và 0/12. | Kiểm tra điểm quanh hộp để loại trừ nhãn lệch. | Cao |
| 3 | LBL · #33 | Hai bản cùng dư hộp tại cùng vị trí ở 3/3 frame, 2/3 ngoài vùng gần gap. Lùi nhãn 1 frame khớp 2/3. | Kiểm tra chuyển động cụm điểm để loại trừ lệch thời gian. Nếu xác nhận thiếu hộp, đề nghị đội gán nhãn bổ sung vì T5 không hỗ trợ tạo hộp mới. | Cao |
| 4 | MDL · #35 | V1 khớp 3/3, v2 bỏ cả 3 dù mỗi hộp có ít nhất 23 điểm. | Kiểm tra nhãn có bám đúng vật. | Cao |
| 5 | LBL · Hướng và kích thước | 4/8 ca LBL có đề xuất sửa. #18, #20, #30 và #33 chưa sửa. | Xác minh lớp, ID và tính liên tục của vật ở 4 ca còn lại. | Cao |

## Căn cứ cho 8 thao tác trong [fixes.csv](../../ket-qua/fixes.csv)

- **Dòng 1–5 và 8 · 6 lần sửa hướng.** Giả định vật đi tới. Ở #11, sau bù chuyển động xe, xoay 5 nhãn thêm 180° giúp trung vị độ lệch giảm từ 178,91° xuống 1,09°. Ở #13, xoay 1/4 nhãn giúp độ lệch lớn nhất so với hướng đi của cụm điểm LiDAR giảm từ 162,68° xuống 17,32°.
- **Dòng 6–7 · 2 lần sửa kích thước.** Lấy trung vị từng chiều của 3 frame đầu mỗi track. Điểm ở #17 quá thưa để xác nhận biên. Hộp mới ở #21 giữ 16/16 điểm BEV đã lấy mẫu. Chiều cao còn là ước lượng. Chất lượng sau sửa chờ coach chấm.

## Recall có trọng số và quyết định

Vì [Class 5](../../ket-qua/slices.md) giảm nhiều nhất, nhóm đặt trọng số 2 cho Class 5 và 1 cho từng Class 1–4. Cả hai bản ghép một đối một theo BEV IoU ≥ 0,3, bỏ qua lớp.

| Phiên bản | Trọng số hộp khớp | Trọng số mọi hộp nhãn | Recall |
| --- | ---: | ---: | ---: |
| v1 | 5683 + 441 = 6124 | 6816 + 522 = 7338 | 83,5% |
| v2 | 5438 + 231 = 5669 | 6816 + 522 = 7338 | 77,3% |

Recall có trọng số giảm **6,2 điểm phần trăm**, so với 3,6 điểm khi tính thường. Nếu xác nhận lỗi mô hình ở Class 5, đội mô hình chuyển sang **Rework**. Nếu còn nghi ngờ dữ liệu, tiếp tục **Hold** theo [bảng quyết định](../../ket-qua/decision.md).
