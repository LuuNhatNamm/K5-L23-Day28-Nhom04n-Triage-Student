# Báo cáo cá nhân · Day 28

- **MSSV** 2A202604042
- **Họ và tên** Trần Hữu Thủy
- **Mã nhóm** NHOM04N
- **Vai trò** P2 – Trưởng phân loại

## Việc đã thực hiện

**T1–T3 · Chuẩn bị và chọn mẫu.** Em kiểm tra giao diện `error_triage.html`, dùng mã nhóm NHOM04N để lấy 40 episode lỗi của v2 với ngưỡng BEV IoU 0,3 và đối chiếu thứ tự trên giao diện với [danh sách mẫu](../../ket-qua/sample40.json). Từ kết quả phân tích của Đức, em chọn hai yếu tố cần kiểm tra khi phân loại là số điểm LiDAR trong hộp và vị trí của lỗi so với khoảng đứt dữ liệu.

**T4 · Phân loại và phản biện.** Em phụ trách 10 episode và phản biện 5 episode của Quang. Với các ca bỏ sót, em so sánh v1 và v2 trên cùng nhãn, cùng frame. Sau phản biện, 4/5 mẫu giữ nguyên mã, gồm 3 SNS và 1 MDL.

**Kết quả phản biện mẫu #33.** Ban đầu, nhóm nghi ngờ lỗi quy trình (PRC) vì nhiều track cùng gặp lỗi gần khoảng đứt dữ liệu. Khi đối chiếu, em thấy cả hai phiên bản đều có dự đoán ở cùng vị trí trong 3/3 frame lỗi, trong đó 2/3 frame nằm ngoài vùng đứt. Quang xác nhận đổi mã từ PRC sang LBL vì nhóm nghi ngờ thiếu nhãn. Trước khi đề xuất bổ sung nhãn, vẫn cần kiểm tra cụm điểm LiDAR qua các frame liền kề để phân biệt vật thật với nền mà cả hai mô hình cùng nhận nhầm.

**T4 · Hợp nhất kết quả.** Khi nhập các phần, em phát hiện giao diện giữ lại nội dung đã có nếu hai người ghi khác nhau cho cùng một episode. Em sao lưu bản cũ, ghép theo mã episode và đối chiếu từng phần với file của người phụ trách. Trong 10 mẫu của Đức, 6 mẫu chỉ khác cách ghi bằng chứng và 4 mẫu khác cả mã nguyên nhân. Em cập nhật [bản tổng hợp](../../ket-qua/triage.json) theo phần Đức phụ trách và kiểm tra 30 mẫu còn lại vẫn giữ nguyên.

## Kiểm chứng và điều đã học

Em đối chiếu 10 mẫu của từng thành viên khi hợp nhất, sau đó cập nhật riêng mẫu #33 theo kết quả phản biện. Bản cuối có 40 ID duy nhất đúng danh sách và 40/40 bằng chứng có số liệu.

| Nguyên nhân được gán | Số episode | Tỷ lệ trong mẫu |
|---|---:|---:|
| Mô hình (MDL) | 20/40 | 50% |
| Cảm biến (SNS) | 9/40 | 22,5% |
| Nhãn (LBL) | 8/40 | 20% |
| Quy trình (PRC) | 3/40 | 7,5% |

Qua mẫu #33, em học được rằng một lỗi xuất hiện gần khoảng đứt chưa đủ để quy nguyên nhân cho quy trình. Em cần kiểm tra cả những frame ngoài vùng đứt và so sánh hai phiên bản. Chỉ một lần đổi mã đã làm tỷ lệ LBL tăng 2,5 điểm phần trăm và tỷ lệ PRC giảm tương ứng, dù cả hai bản đều đủ 40/40 mẫu.

MDL chiếm 20/40 trong mẫu này. Cách lấy mẫu ưu tiên lỗi đổi ID, sai lớp, lệch hướng và lệch kích thước, sau đó ưu tiên các ca bỏ sót hoặc dự đoán dư kéo dài. Vì vậy, em không dùng tỷ lệ 50% để ước tính tỷ lệ lỗi do mô hình trong toàn bộ 1.009 episode của v2.
