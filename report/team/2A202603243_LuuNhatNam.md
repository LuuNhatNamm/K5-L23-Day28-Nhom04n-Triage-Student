# Báo cáo cá nhân · Day 28

- **MSSV** 2A202603243
- **Họ và tên** Lưu Nhật Nam
- **Nhóm** 04n · `NHOM04N`
- **Vai trò** Trưởng nhóm, P3 phụ trách sửa nhãn và P5 điều phối

## Việc đã thực hiện

| Chặng | Phần việc và kết quả |
| --- | --- |
| T1 · Điều phối | Ghi mã nhóm, phân công 4 thành viên và lịch phản biện trong [TEAM.md](../../TEAM.md). Chạy `check_setup.py` trên máy làm bài, kết quả “Sẵn sàng.” |
| T4 · Phân loại | Đối chiếu [mẫu 40 episode](../../ket-qua/sample40.json) với mẫu của công cụ ở v2, IoU BEV 0,3. Phụ trách #01–10 trong [bản phân loại](../../ket-qua/triage.json). Trong 10 mục, tôi đề xuất 8 MDL, 1 SNS và 1 PRC. Cả 10 mục đều có bằng chứng bằng số. |
| T4 · Phản biện | So sánh 5 mục #11–15 với bản của Đức. Hai bản cùng mã ở 4/5 mục. Mục còn lại có dấu hiệu của cả lỗi mô hình và lỗi nhãn, cần thống nhất trước khi hợp nhất. |
| T5 · Sửa nhãn | Kiểm tra [fixes.csv](../../ket-qua/fixes.csv) theo thứ tự thực hiện. Dùng 7/30 thao tác, gồm 5 lần sửa hướng theo frame và 2 lần sửa kích thước theo track. |

## Kiểm chứng và điều đã học

**Hướng của vật.** Với các thao tác 1–5, số điểm LiDAR trong hộp có trung vị 203. Tôi bù chuyển động của xe thu rồi so hướng nhãn với hướng dịch chuyển của tâm hộp. Cả 4/4 bước liên tiếp lệch trên 170°. Khi xoay từng nhãn thêm π radian, trung vị độ lệch giảm từ 178,91° xuống 1,09°. Phép kiểm này giả định vật đi về phía trước. Hình chiếu BEV của hộp chữ nhật vẫn như cũ khi xoay 180°, nên IoU cao chưa đủ để kết luận hướng đúng.

**Kích thước của vật.** Với thao tác 6 và 7, tôi lấy trung vị từng chiều của 3 frame đầu trên mỗi track rồi kiểm tra phạm vi tác động trên cả 6 và 7 frame tương ứng. Mẫu BEV ở thao tác 6 quá thưa để xác nhận đường biên. Ở thao tác 7, 16/16 điểm chiếu trong hộp cũ ở đoạn mở rộng vẫn nằm trong hộp mới. BEV chỉ giúp kiểm tra mặt phẳng ngang. Chiều cao vẫn là ước lượng từ các frame đầu.

**Điều tôi rút ra.** Một episode có thể chứa nhiều dấu hiệu trái chiều. Tôi cần đối chiếu v1 và v2 ở cùng frame, kiểm tra tính liên tục của nhãn và nêu rõ phép đo còn thiếu trước khi đề xuất sửa.

**Hỗ trợ bằng AI.** Tôi dùng AI để hỗ trợ viết mã kiểm tra, tổng hợp bằng chứng và soạn báo cáo. Các kiểm tra trên máy gồm đối chiếu mẫu giữa `evalkit` và giao diện, tính lại góc sau bù chuyển động và so các tham số trong CSV với chuỗi nhãn. Các số trên mô tả phép kiểm nội bộ. Mức cải thiện chất lượng nhãn chờ coach đánh giá.
