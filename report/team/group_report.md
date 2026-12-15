# Báo cáo gửi đội mô hình — Nhóm 04n

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Nhóm tái lập đúng toàn bộ chỉ số công bố: recall gộp giảm từ **83,4% (5683/6816)** ở v1 xuống **79,8% (5438/6816)** ở v2, trong khi IDSW tăng từ 49 lên 94. Suy giảm tập trung ở class 5 và chưa đủ bằng chứng để quy toàn bộ lỗi cho nhãn, vì vậy đề xuất **Hold** v2 cho đến khi hoàn tất kiểm tra episode class 5 và các ca nhãn nghi ngờ.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = **83,4% (5683/6816)**, v2 = **79,8% (5438/6816)**. Chênh lệch = **−3,6 điểm phần trăm**.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 20 | 40 |
| LBL | 4 | 40 |
| SNS | 9 | 40 |
| PRC | 7 | 40 |

Phần Quang đảm nhận: mẫu #31–40 gồm 2 MDL, 5 SNS và 3 PRC; phản biện mẫu #01–05 gồm 3 MDL, 1 SNS và 1 PRC. Cả 40 episode đều có mã nguyên nhân và bằng chứng chứa ít nhất một con số. Chưa đủ bằng chứng để quy phần chênh lệch recall cho từng nguyên nhân; kết quả hiện chỉ mô tả cấu trúc mẫu v2.

## Căn cứ sửa nhãn

`fixes.csv` có 7 thao tác, gồm 2 sửa yaw và 5 sửa kích thước. Hai thao tác yaw trên track 1121 ở frame 0–4 và các thao tác size trên track 1305/1420 được căn cứ bằng biên LiDAR và tính nhất quán theo track; không sửa nhãn để làm khớp dự đoán v2. Chất lượng nhãn khôi phục sẽ cập nhật sau khi coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL | Class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), mất 210/245 TP của toàn tập | Kiểm episode class 5 trên đúng hộp và frame; ưu tiên sửa/đào tạo mô hình theo lỗi đã xác nhận | Cao |
| 2 | SNS/LBL | Hộp `< 8` điểm LiDAR chỉ đạt 8,0% (71/888) ở v2 và 8,2% (73/888) ở v1 | Kiểm điểm LiDAR, che khuất và biên nhãn trước khi quy cho mô hình | Cao |
| 3 | PRC | Recall gần gap và ngoài gap đều giảm 3,6 điểm; gộp 5 sequence có 4,0 so với 5,0 track lỗi/frame gần gap ở v1 và 5,6 so với 6,9 ở v2 | Không kết luận gap là nguyên nhân gộp; kiểm riêng sequence_03 với 6 frame gần gap | Trung bình |

## Recall có trọng số theo class

Chọn trọng số **2** cho class 5 vì class này chịu 86% TP mất đi; class 1–4 được trọng số **1**. Dùng cùng bộ trọng số và giao thức khớp cho v1/v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 6124 | 7338 | 83,5% |
| v2 | 5669 | 7338 | 77,3% |

Recall có trọng số giảm **6,2 điểm** (83,5% → 77,3%), lớn hơn mức giảm recall thường 3,6 điểm. IDSW riêng tăng từ 49 lên 94.

## Quyết định: Hold — điều kiện

Chưa phát hành v2 rộng rãi cho đến khi kiểm tra các episode class 5 và các ca nhãn nghi ngờ, xác nhận nguyên nhân bằng so sánh v1/v2 trên cùng hộp/frame, và chạy lại recall có trọng số sau khi sửa nhãn. Nếu kiểm tra xác nhận lỗi mô hình ở class 5, chuyển sang **Rework** với đội mô hình; nếu chỉ còn bất định về dữ liệu, tiếp tục **Hold** và bổ sung phép đo.

Chi tiết trong `ket-qua/decision.md`.
