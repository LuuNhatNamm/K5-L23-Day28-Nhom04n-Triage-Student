# Báo cáo gửi đội mô hình — Nhóm 04n

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Nhóm tái lập đúng toàn bộ chỉ số công bố: recall gộp giảm từ **83,4% (5683/6816)** ở v1 xuống **79,8% (5438/6816)** ở v2, trong khi IDSW tăng từ 49 lên 94. Suy giảm tập trung ở class 5; phản biện #31–35 cho thấy các mã giữ nguyên nhưng còn cần kiểm thêm ở SNS, PRC và MDL. Vì vậy đề xuất **Hold** v2 cho đến khi hoàn tất kiểm tra episode class 5 và các ca nhãn nghi ngờ.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = **83,4% (5683/6816)**, v2 = **79,8% (5438/6816)**. Chênh lệch = **−3,6 điểm phần trăm**.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 20 | 40 |
| SNS | 9 | 40 |
| LBL | 7 | 40 |
| PRC | 4 | 40 |

Phần Quang đảm nhận: mẫu #31–40 gồm 2 MDL, 5 SNS và 3 PRC; phản biện mẫu #01–05 gồm 3 MDL, 1 SNS và 1 PRC. Phản biện #31–35 của Thủy khớp 5/5 mã: 3 SNS được giữ tạm, 1 PRC có tín hiệu nhưng cần kiểm thêm, 1 MDL được giữ tạm. Cả 40 episode đều có mã nguyên nhân và bằng chứng chứa ít nhất một con số. Mẫu ưu tiên một số loại lỗi và episode kéo dài, nên tỷ lệ 20 MDL/9 SNS/7 LBL/4 PRC không suy rộng cho toàn bộ 1.009 episode; chưa đủ bằng chứng để quy phần chênh lệch recall cho từng nguyên nhân.

## Căn cứ sửa nhãn

`fixes.csv` có 7 thao tác, gồm 2 sửa yaw và 5 sửa kích thước. Hai thao tác yaw trên track 1121 ở frame 0–4 và các thao tác size trên track 1305/1420 được căn cứ bằng biên LiDAR và tính nhất quán theo track; không sửa nhãn để làm khớp dự đoán v2. Chất lượng nhãn khôi phục sẽ cập nhật sau khi coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL | Class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), mất 210/245 TP của toàn tập | Kiểm episode class 5 trên đúng hộp và frame; ưu tiên sửa/đào tạo mô hình theo lỗi đã xác nhận | Cao |
| 2 | SNS/LBL | Các episode #31, #32 và #34 có 0 điểm ở 3/4, 4/4 và 12/12 frame lỗi; v1 cũng bỏ sót 0/4, 0/4 và 0/12 frame tương ứng | Kiểm cụm điểm và biên nhãn để phân biệt SNS với LBL; chỉ giữ SNS khi dữ liệu thực sự thiếu hoặc lệch khỏi hộp | Cao |
| 3 | PRC | Episode #33: 3/3 hộp dư có dự đoán v1 cùng vị trí, 2/3 frame lỗi ngoài vùng gap; lỗi tăng ở cả v1 và v2 tại vùng đứt | Kiểm cụm điểm ở frame liền trước/sau và chuyển động liên tục; chưa chốt PRC chỉ vì trùng thời điểm với gap | Trung bình |
| 4 | MDL | Episode #35: v1 khớp 3/3 frame, v2 bỏ 3/3; 0/3 frame lỗi dưới 8 điểm và diện tích nhãn không đổi | Kiểm bám LiDAR của nhãn và so đúng hộp/frame; giữ MDL tạm nếu nhãn được xác nhận đúng | Cao |
| 5 | LBL | Trong mẫu 40 có 7 episode LBL; các ca yaw/size và track dự đoán thiếu nhãn được kiểm bằng hình học, điểm LiDAR và tính nhất quán theo track | Tiếp tục kiểm biên LiDAR và các ca nhãn nghi ngờ; không sửa để làm mô hình khớp hơn | Cao |

## Recall có trọng số theo class

Chọn trọng số **2** cho class 5 vì class này chịu 86% TP mất đi; class 1–4 được trọng số **1**. Dùng cùng bộ trọng số và giao thức khớp cho v1/v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 6124 | 7338 | 83,5% |
| v2 | 5669 | 7338 | 77,3% |

Recall có trọng số giảm **6,2 điểm** (83,5% → 77,3%), lớn hơn mức giảm recall thường 3,6 điểm. IDSW riêng tăng từ 49 lên 94.

## Quyết định: Hold — điều kiện

Chưa phát hành v2 rộng rãi cho đến khi kiểm tra các episode class 5, xác nhận các ca nhãn nghi ngờ và hoàn tất phản biện #31–35 bằng so sánh v1/v2 trên cùng hộp/frame. Đặc biệt, #33 chưa đủ bằng chứng để chốt PRC; #31/#32/#34 cần phân biệt SNS với LBL; #35 cần xác nhận nhãn bám đúng vật. Nếu kiểm tra xác nhận lỗi mô hình ở class 5, chuyển sang **Rework** với đội mô hình; nếu chỉ còn bất định về dữ liệu, tiếp tục **Hold** và bổ sung phép đo.

Chi tiết trong `ket-qua/decision.md`.
