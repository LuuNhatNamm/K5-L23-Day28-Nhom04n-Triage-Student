# Phản biện chéo #31–35 · Thủy → Quang

NHOM04N · T4 · Chỉ dùng trong kênh nội bộ được lớp duyệt.

Sau phản biện, Quang xác nhận đổi #33 từ PRC sang LBL. Bốn mẫu còn lại giữ nguyên mã. Các trích dẫn bên dưới ghi lại nhận định ban đầu của Quang để đối chiếu với số liệu tính lại bằng evalkit.

## Kết quả rà soát

- Có căn cứ giữ MDL tạm — 1/5
- Đổi từ PRC sang LBL sau phản biện — 1/5
- Có căn cứ giữ SNS tạm — 3/5

## #31 · miss · Có căn cứ giữ SNS tạm

**Bản Quang · SNS**

> Hai bản cùng bỏ 4 frame, trong đó 3 frame có 0 điểm. Có 44/58 hộp khác cùng vùng góc cũng mất hết điểm.

**Đối chiếu độc lập**

- Trên cùng nhãn và đúng 4 frame v2 bỏ sót, v1 khớp 0/4. Ở 4 frame v2 khớp được trên cùng track, trung vị là 62.5 điểm. Quanh lỗi, diện tích nhãn thay đổi tối đa 1.39 m², hướng thay đổi tối đa 3.6°.
- Hộp nhãn có trung vị 0 điểm, tối thiểu 0, khoảng cách trung vị 31.0 m. 3/4 frame lỗi dưới 8 điểm. Trung vị 3 frame có hộp ngay trước là 41 điểm.
- Không frame lỗi nào trong 4 frame nằm trong vùng ±1 quanh khoảng đứt.

**Góp ý cho Quang** — Điểm thưa ở đa số frame lỗi và v1 cũng thường bỏ sót. Điều này làm yếu giả thuyết lỗi riêng ở v2. Quang bổ sung tỷ lệ dưới 8 điểm và tỷ lệ v1 khớp. Kiểm tra cụm điểm có lệch hẳn khỏi hộp nhãn hay không để phân biệt với LBL.

## #32 · miss · Có căn cứ giữ SNS tạm

**Bản Quang · SNS**

> Cả 4 frame bị bỏ sót đều có 0 điểm ở khoảng 45,7 m. Cùng vùng góc có 18/25 hộp khác cũng mất điểm.

**Đối chiếu độc lập**

- Trên cùng nhãn và đúng 4 frame v2 bỏ sót, v1 khớp 0/4. Ở 2 frame v2 khớp được trên cùng track, trung vị là 1702.5 điểm. Quanh lỗi, diện tích nhãn thay đổi tối đa 1.28 m², hướng thay đổi tối đa 6.6°.
- Hộp nhãn có trung vị 0 điểm, tối thiểu 0, khoảng cách trung vị 45.7 m. 4/4 frame lỗi dưới 8 điểm. Trung vị 2 frame có hộp ngay trước là 1702.5 điểm.
- Không frame lỗi nào trong 4 frame nằm trong vùng ±1 quanh khoảng đứt.

**Góp ý cho Quang** — Điểm thưa ở đa số frame lỗi và v1 cũng thường bỏ sót. Điều này làm yếu giả thuyết lỗi riêng ở v2. Quang bổ sung tỷ lệ dưới 8 điểm và tỷ lệ v1 khớp. Kiểm tra cụm điểm có lệch hẳn khỏi hộp nhãn hay không để phân biệt với LBL.

## #33 · fp · Quang xác nhận giữ LBL sau phản biện

**Kết luận sau phản biện.** Hai phiên bản cùng có dự đoán ở vị trí này trong 3/3 frame lỗi, với 2/3 frame ngoài vùng đứt. Nhóm xếp mẫu vào LBL do nghi thiếu nhãn. Cần kiểm tra thêm cụm điểm trên BEV trước khi đề xuất sửa nhãn. Phần dưới ghi lại căn cứ và góp ý ở thời điểm mẫu còn được gán PRC.

**Bản Quang · PRC**

> Sau khoảng đứt, ghép với nhãn lùi 1 frame giúp track khớp từ 0 lên 2/3 lần. Tổng cặp khớp trong đoạn tăng từ 4 lên 52.

**Đối chiếu độc lập**

- Trong 3 frame v2 dư hộp, 3/3 có dự đoán v1 cùng vị trí với IoU ≥ 0,3, trong đó 3 frame có hộp v1 cũng dư. IoU cao nhất với nhãn là 0.000. 0/3 frame có hộp v2 dư chồng lên nhãn đã ghép ở IoU ≥ 0,3. 2/3 frame lỗi nằm ngoài vùng ±1 quanh khoảng đứt.
- Hộp dự đoán có trung vị 22 điểm, tối thiểu 16, khoảng cách trung vị 56.8 m. 0/3 frame lỗi dưới 8 điểm. Trung vị 1 frame có hộp ngay trước là 54 điểm.
- v2 có 66.0 track lỗi/frame trên 1 frame trùng vùng đứt và 6.8 trên 52 frame đối chứng. v1 có 71.0 track lỗi/frame trên 1 frame trùng vùng đứt và 5.2 trên 52 frame đối chứng.

**Góp ý cho Quang** — Số track lỗi tăng ở cả hai bản tại vùng đứt. Sự trùng thời điểm chưa chứng minh dữ liệu bị lệch frame. Lỗi xuất hiện cả ngoài vùng đứt, nên cần giải thích các frame đó trước khi chốt PRC. Cả hai bản đều có hộp dư trùng vị trí ở một số frame. Quang kiểm tra cụm điểm chuyển động liên tục để loại trừ thiếu nhãn (LBL). Đối chiếu thời điểm của hộp với cụm điểm ở frame liền trước và sau để kiểm tra PRC.

## #34 · miss · Có căn cứ giữ SNS tạm

**Bản Quang · SNS**

> Hai bản cùng bỏ 12 frame có 0 điểm. Trong cùng vùng góc, 88/88 hộp khác mất điểm, phía đối diện là 0/63.

**Đối chiếu độc lập**

- Trên cùng nhãn và đúng 12 frame v2 bỏ sót, v1 khớp 0/12. Ở 13 frame v2 khớp được trên cùng track, trung vị là 78 điểm. Quanh lỗi, diện tích nhãn thay đổi tối đa 1.23 m², hướng thay đổi tối đa 1.3°.
- Hộp nhãn có trung vị 0 điểm, tối thiểu 0, khoảng cách trung vị 22.3 m. 12/12 frame lỗi dưới 8 điểm. Trung vị 3 frame có hộp ngay trước là 25 điểm. Trung vị 3 frame có hộp ngay sau là 78 điểm.
- Không frame lỗi nào trong 12 frame nằm trong vùng ±1 quanh khoảng đứt.

**Góp ý cho Quang** — Điểm thưa ở đa số frame lỗi và v1 cũng thường bỏ sót. Điều này làm yếu giả thuyết lỗi riêng ở v2. Quang bổ sung tỷ lệ dưới 8 điểm và tỷ lệ v1 khớp. Kiểm tra cụm điểm có lệch hẳn khỏi hộp nhãn hay không để phân biệt với LBL.

## #35 · miss · Có căn cứ giữ MDL tạm

**Bản Quang · MDL**

> V1 khớp 3/3 frame, v2 bỏ cả 3 dù trung vị 25 điểm. Gần khoảng đứt, cần kiểm tra lỗi đồng loạt để loại trừ PRC.

**Đối chiếu độc lập**

- Trên cùng nhãn và đúng 3 frame v2 bỏ sót, v1 khớp 3/3. Không có frame v2 khớp trên cùng track để làm mốc. Quanh lỗi, diện tích nhãn thay đổi tối đa 0.0 m², hướng thay đổi tối đa 4.0°.
- Hộp nhãn có trung vị 25 điểm, tối thiểu 23, khoảng cách trung vị 33.8 m. 0/3 frame lỗi dưới 8 điểm.
- v2 có 3.0 track lỗi/frame trên 2 frame trùng vùng đứt và 8.2 trên 53 frame đối chứng. v1 có 2.5 track lỗi/frame trên 2 frame trùng vùng đứt và 6.7 trên 53 frame đối chứng.

**Góp ý cho Quang** — v1 vẫn khớp phần lớn các frame trên cùng nhãn, và đa số frame có ít nhất 8 điểm. Quang bổ sung tỷ lệ khớp v1 và kiểm tra nhãn có bám đúng vật để loại trừ LBL.

## Cách kiểm lại

Ghép một đối một theo BEV IoU ≥ 0,3, bỏ qua lớp. Chỉ tính trên đúng frame lỗi, bỏ qua frame trống giữa hai sự kiện. Với hộp dư, so vị trí giữa hai phiên bản ở cùng frame, không đồng nhất ID dự đoán. Ngưỡng 8 điểm theo lát của nhóm chỉ giúp phân tích độ thưa, không quyết định mã.

Vùng đứt gồm frame g−1, g và g+1. Đếm mỗi track có lỗi một lần mỗi frame, tách phía nhãn và dự đoán. Loại track đang xét trên v2 và nhãn tương ứng trên v1 nếu có. Frame đối chứng nằm ngoài vùng đứt và ngoài các frame lỗi của mẫu trong cùng sequence. Nhóm cần kiểm tra lại các giả thuyết và chốt mã sau phản biện.
