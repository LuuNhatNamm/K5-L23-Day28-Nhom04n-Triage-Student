# Quyết định — Nhóm 04n

**Giữ v2 ở trạng thái Hold.** Recall giảm 3,6 điểm phần trăm (5683/6816 → 5438/6816) và IDSW tăng 45 lần đổi ID (49 → 94). Mẫu 40 episode có 20 MDL, 9 SNS, 8 LBL và 3 PRC.

| Đối tượng | Quyết định | Căn cứ | Việc cần làm và người phụ trách |
| --- | --- | --- | --- |
| Mô hình v2 · Class 5 | Hold | Recall Class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), giảm 40,2 điểm phần trăm. Class 5 chiếm 210/245 lượt khớp bị mất (85,7%). | Đức đối chiếu v1 và v2 trên cùng hộp và frame. Ưu tiên ca v1 khớp nhưng v2 bỏ sót khi nhãn đúng và cụm điểm rõ. Đánh giá riêng các lần đổi ID. |
| Bộ nhãn | Hold | 8/40 episode thuộc LBL. [8 thao tác](fixes.csv) chỉ tác động đến 4 ca, gồm 6 lần sửa hướng ở #11 và #13, 2 lần sửa kích thước ở #17 và #21. | Nam kiểm tra hướng chuyển động, kích thước và biên LiDAR theo track. #18, #20, #30 và #33 chưa có thao tác sửa. Chờ coach chấm chất lượng khôi phục. |
| sequence_03 · #33 | Hold | Quang đổi PRC sang LBL. Cả hai bản đều dư hộp cùng vị trí ở 3/3 frame, trong đó 2/3 ngoài vùng gần gap. Lùi nhãn 1 frame giúp khớp 2/3. | Quang và Thủy kiểm tra chuyển động cụm điểm qua các frame kề nhau để phân biệt thiếu nhãn và lệch thời gian. Vùng gần gap chỉ có 6 frame, dù số track lỗi/frame cao hơn ngoài gap ở cả v1 (13,5 so với 6,6) và v2 (15,2 so với 8,1). |
| Các ca còn lại trong #31–35 | Hold | Sau phản biện, 4/5 mã giữ nguyên. #31, #32 và #34 có 3/4, 4/4 và 12/12 frame không có điểm (SNS). Ở #35, v1 khớp 3/3 và v2 bỏ cả 3 (MDL). | Thủy kiểm tra vùng mất điểm ở ba ca SNS và độ bám của nhãn vào vật ở #35. Quang tổng hợp kết quả. |

## Điều kiện thay đổi quyết định

- **Rework** nếu đối chiếu xác nhận lỗi mô hình ở Class 5. Đội mô hình hiệu chỉnh bộ phát hiện và xử lý lỗi liên kết ID đã xác nhận.
- **Tiếp tục Hold** nếu chưa tách được ảnh hưởng của nhãn, cảm biến hoặc lệch thời gian. Ghi rõ phép đo còn thiếu cho từng ca.
- **Xét Release** sau khi kiểm chứng nhãn và chạy lại cả 5 sequence theo cùng giao thức BEV IoU ≥ 0,3. Đối chiếu recall gộp, recall Class 5, precision, IDSW và Frag với v1. Kiểm tra thêm recall có trọng số (Class 5 nhân 2, Class 1–4 nhân 1), hiện giảm 6,2 điểm phần trăm từ 83,5% (6124/7338) xuống 77,3% (5669/7338). Chỉ đề xuất phát hành khi các suy giảm đã được xử lý và kết quả đo lại được chấp nhận.
