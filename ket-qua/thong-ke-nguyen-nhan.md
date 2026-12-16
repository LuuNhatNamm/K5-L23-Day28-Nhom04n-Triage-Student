# Thống kê nguyên nhân lỗi · Lab 28

**NHOM04N** · v2 · 40 episode · BEV IoU ≥ 0,3

| Mã | Nguyên nhân | Số episode | Tỷ lệ trong mẫu |
|---|---|---:|---:|
| MDL | Mô hình | 20 | 50% |
| SNS | Cảm biến | 9 | 22,5% |
| LBL | Nhãn | 8 | 20% |
| PRC | Quy trình | 3 | 7,5% |
| **Tổng** | | **40** | **100%** |

Mô hình (MDL) chiếm tỷ lệ cao nhất trong mẫu, với 20/40 episode. Mẫu ưu tiên một số loại lỗi và các trường hợp kéo dài nên không thể suy rộng tỷ lệ này cho toàn bộ 1.009 episode của v2.

Sau phản biện, Quang xác nhận đổi mẫu #33 từ PRC sang LBL. Số mẫu LBL tăng từ 7 lên 8, số mẫu PRC giảm từ 4 xuống 3. Hai nhóm MDL và SNS giữ nguyên.

Nguồn dữ liệu trong repo nhóm gồm `ket-qua/triage.json` và `ket-qua/sample40.json`.
