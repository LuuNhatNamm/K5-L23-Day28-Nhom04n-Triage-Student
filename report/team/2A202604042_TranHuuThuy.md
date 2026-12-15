# Báo cáo cá nhân · Day 28

- **MSSV** 2A202604042
- **Họ và tên** Trần Hữu Thủy
- **Mã nhóm** NHOM04N
- **Vai trò** P2 – Trưởng phân loại

## Việc đã thực hiện

**T1–T3 · Chuẩn bị và chọn mẫu.** Em kiểm tra giao diện `error_triage.html`, dùng mã nhóm NHOM04N để lấy 40 episode lỗi của v2 với ngưỡng BEV IoU 0,3 và đối chiếu thứ tự trên giao diện với [danh sách mẫu](../../ket-qua/sample40.json). Từ kết quả phân tích của Đức, em chọn hai yếu tố cần kiểm tra khi phân loại là số điểm LiDAR trong hộp và vị trí của lỗi so với khoảng đứt dữ liệu.

**T4 · Phân loại và phản biện.** Em phụ trách 10 episode và phản biện 5 episode của Quang. Với các ca bỏ sót, em so sánh v1 và v2 trên cùng nhãn, cùng frame. Với ca dự đoán dư, em đối chiếu vị trí các hộp và số track cùng gặp lỗi quanh khoảng đứt. Kết quả đo ủng hộ việc giữ tạm 4/5 nhận định. Một trường hợp còn cần Quang xác nhận vì lỗi xuất hiện cả ngoài vùng đứt dữ liệu.

**T4 · Hợp nhất kết quả.** Khi nhập các phần, em phát hiện giao diện giữ lại nội dung đã có nếu hai người ghi khác nhau cho cùng một episode. Em sao lưu bản cũ, ghép theo mã episode và đối chiếu từng phần với file của người phụ trách. Trong 10 mẫu của Đức, 6 mẫu chỉ khác cách ghi bằng chứng và 4 mẫu khác cả mã nguyên nhân. Em cập nhật [bản tổng hợp](../../ket-qua/triage.json) theo phần Đức phụ trách và kiểm tra 30 mẫu còn lại vẫn giữ nguyên.

## Kiểm chứng và điều đã học

Em kiểm tra cả mã nguyên nhân và nội dung bằng chứng của từng dòng sau khi gộp. Kết quả khớp đủ 10/10 mẫu của mỗi thành viên, có 40 ID duy nhất đúng danh sách và 40/40 bằng chứng có số liệu.

| Nguyên nhân được gán | Số episode | Tỷ lệ trong mẫu |
|---|---:|---:|
| Mô hình (MDL) | 20/40 | 50% |
| Cảm biến (SNS) | 9/40 | 22,5% |
| Nhãn (LBL) | 7/40 | 17,5% |
| Quy trình (PRC) | 4/40 | 10% |

Điều em rút ra khi tổng hợp là hai bản đều có thể hiển thị đủ 40/40 nhưng vẫn khác nhau về kết luận. Sau khi đối chiếu, số ca LBL tăng từ 4 lên 7 và PRC giảm từ 7 xuống 4. Vì vậy, em cần kiểm tra từng mã và lập luận trước khi chuyển danh sách cho người sửa nhãn.

MDL chiếm 20/40 trong mẫu này. Cách lấy mẫu ưu tiên lỗi đổi ID, sai lớp, lệch hướng và lệch kích thước, sau đó ưu tiên các ca bỏ sót hoặc dự đoán dư kéo dài. Vì vậy, em không dùng tỷ lệ 50% để ước tính tỷ lệ lỗi do mô hình trong toàn bộ 1.009 episode của v2.
