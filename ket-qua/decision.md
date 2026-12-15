# Quyết định — Nhóm 04n

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | Hold | Recall gộp giảm 3,6 điểm (5683/6816 → 5438/6816); IDSW tăng 45 (49 → 94). Class 5 giảm 40,2 điểm và mất 210/245 TP. Phản biện #31–35 khớp 5/5 mã nhưng các mã vẫn ở mức tạm hoặc cần kiểm thêm. | Kiểm episode class 5 và các ca MDL/LBL/SNS/PRC trên cùng hộp, frame và phiên bản; chạy lại metrics và recall có trọng số sau kiểm tra. |
| Bộ nhãn các sequence | Hold | 7 episode LBL trong mẫu 40 có bằng chứng; 7 thao tác sửa nhãn đã ghi trong `fixes.csv`, nhưng chất lượng khôi phục chưa được coach xác nhận. | Kiểm biên LiDAR và tính nhất quán theo track; chỉ áp dụng thao tác có căn cứ, không sửa để khớp v2. |
| sequence_03 gần gap | Hold | Vùng gap có 13,5 → 15,2 track lỗi/frame ở v1/v2, cao hơn ngoài gap (6,6 → 8,1), nhưng chỉ có 6 frame và v1 cũng lỗi. Episode #33: 3/3 hộp dư có dự đoán v1 cùng vị trí; 2/3 frame lỗi ngoài vùng gap. | Kiểm cụm điểm ở frame liền trước/sau, chuyển động liên tục và lệch frame; chưa chốt PRC chỉ vì trùng thời điểm gap. Nếu xác nhận lỗi quy trình, chuyển sang Rework cho pipeline dữ liệu. |
| Mô hình v2 sau kiểm tra class 5 | Rework nếu lỗi đã xác nhận | Suy giảm class 5 chiếm 86% TP mất đi; recall có trọng số giảm 6,2 điểm (83,5% → 77,3%). | Đội mô hình tái huấn luyện/hiệu chỉnh class 5 và tracker; chạy lại 5 sequence với cùng giao thức trước khi Release. |
