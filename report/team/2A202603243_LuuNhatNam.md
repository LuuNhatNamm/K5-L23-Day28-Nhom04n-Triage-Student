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
| T4 · Phản biện | Khi đối chiếu #11–15 với Đức, ban đầu tôi đồng ý ở 4/5 mục. Riêng #13, tôi nghi ngờ lỗi mô hình. Sau khi kiểm tra chuyển động của cụm điểm LiDAR, tôi đồng ý với nhận định lỗi nhãn (LBL) ở một frame. |
| T5 · Sửa nhãn | Tôi đã kiểm tra lần lượt 8/30 thao tác trong [fixes.csv](../../ket-qua/fixes.csv). Có 6 lần sửa hướng theo frame (`set_yaw`, dòng 1–5 và 8) và 2 lần sửa kích thước theo track (`set_size`, dòng 6–7). Cả 8 dòng đều qua kiểm tra định dạng của công cụ. |

## Kiểm chứng và điều đã học

**Dòng 1–5 · Sửa hướng ở #11.** Số điểm LiDAR trong hộp có trung vị 203. Tôi bù chuyển động của xe thu rồi so hướng nhãn với hướng dịch chuyển của tâm hộp. Cả 4/4 bước liên tiếp lệch trên 170°. Khi xoay từng nhãn thêm π radian, trung vị độ lệch giảm từ 178,91° xuống 1,09°. Phép kiểm này giả định vật đi về phía trước. Hình chiếu BEV của hộp chữ nhật vẫn như cũ khi xoay 180°, nên IoU cao chưa đủ để kết luận hướng đúng.

**Dòng 6–7 · Sửa kích thước ở #17 và #21.** Tôi lấy trung vị từng chiều của 3 frame đầu trên mỗi track rồi kiểm tra phạm vi tác động trên cả 6 và 7 frame tương ứng. Mẫu BEV ở dòng 6 quá thưa để xác nhận đường biên. Ở dòng 7, 16/16 điểm chiếu trong hộp cũ ở đoạn mở rộng vẫn nằm trong hộp mới. BEV chỉ giúp kiểm tra mặt phẳng ngang. Chiều cao vẫn là ước lượng từ các frame đầu.

**Dòng 8 · Sửa hướng ở #13.** Công cụ báo lệch hướng giữa v2 và nhãn ở 3 frame. Tôi bù chuyển động của xe thu và dùng hướng dịch chuyển của tâm cụm điểm LiDAR lấy mẫu trên BEV từ frame đầu đến frame cuối làm mốc. Trong 4 frame liên tiếp, chỉ 1 nhãn ngược hướng di chuyển. Tôi xoay riêng nhãn đó thêm π radian. Độ lệch lớn nhất so với hướng di chuyển của cụm điểm giảm từ 162,68° xuống 17,32°. Kết luận này giả định vật đi về phía trước.

**Điều tôi rút ra.** Một episode có thể chứa nhiều dấu hiệu trái chiều. Tôi cần đối chiếu v1 và v2 ở cùng frame, kiểm tra tính liên tục của nhãn và nêu rõ phép đo còn thiếu trước khi đề xuất sửa.
