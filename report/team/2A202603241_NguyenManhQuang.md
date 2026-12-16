# Báo cáo cá nhân · Day 28

- MSSV: 2A202603241
- Họ và tên: Nguyễn Mạnh Quang
- Mã nhóm: NHOM04N
- Vai trò: P4 Trưởng báo cáo

## Việc đã thực hiện

- **T1–T3.** Tôi dựng khung 5 slide, đối chiếu số tái lập của Đức với số công bố và chọn các lát cần trình bày từ [slices.md](../../ket-qua/slices.md).
- **T4.** Tôi phân loại #31–40 và phản biện #01–05 của Nam (3 MDL, 1 SNS, 1 PRC). Sau phản biện của Thủy, tôi giữ mã SNS cho #31, #32, #34 và MDL cho #35. Tôi đổi #33 từ PRC sang LBL. Phần #31–40 có 2 MDL, 5 SNS, 1 LBL và 2 PRC.
- **T5.** Tôi tổng hợp căn cứ của [8 thao tác](../../ket-qua/fixes.csv). Dòng 1–5 và 8 sửa hướng ở #11 và #13. Dòng 6–7 sửa kích thước ở #17 và #21. Riêng #33 chưa đủ bằng chứng để thêm nhãn.
- **T6–T7.** Tôi tổng hợp [báo cáo nhóm](group_report.md), [quyết định](../../ket-qua/decision.md) và [5 slide](../../ket-qua/present.pdf), chuẩn bị mở bài và giải thích đề xuất Hold v2.

## Kiểm chứng và điều đã học

**Vì sao tôi đổi mã #33.** Cả hai bản đều có hộp dư cùng vị trí trong 3/3 frame và 2/3 frame nằm ngoài vùng gần khoảng đứt. Tôi nghi thiếu nhãn. Khi lùi nhãn 1 frame, số lần khớp tăng từ 0/3 lên 2/3 nên tôi vẫn cần kiểm tra chuyển động cụm điểm để loại trừ lệch thời gian.

[Bảng phân loại](../../ket-qua/triage.json) có 40/40 episode kèm bằng chứng định lượng, gồm **20 MDL, 9 SNS, 8 LBL và 3 PRC**. Trong 8 ca LBL, nhóm có đủ căn cứ đề xuất sửa 4 ca. Mẫu ưu tiên một số loại lỗi nên tôi chưa thể quy mức giảm recall cho từng nguyên nhân.

**Đối chiếu số liệu.** Recall 83,4% → 79,8%, precision 96,8% → 95,9%, IDSW 49 → 94 và Frag 207 → 225 đều khớp số công bố. Recall Class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), tức 40,2 điểm phần trăm. Class này chiếm 210/245 lượt khớp bị mất. Khi dùng trọng số 2 cho Class 5 và 1 cho Class 1–4, recall giảm 6,2 điểm phần trăm, từ 83,5% (6124/7338) xuống 77,3% (5669/7338).

Từ #33, tôi học được cách phân biệt hai quyết định. Chọn mã nguyên nhân dựa trên giả thuyết có nhiều bằng chứng nhất. Muốn sửa nhãn, tôi còn phải xác nhận vật và vị trí của nó qua các frame liền kề.
