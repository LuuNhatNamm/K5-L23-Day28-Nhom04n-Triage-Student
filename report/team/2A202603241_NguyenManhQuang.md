# Báo cáo cá nhân · Day 28

- MSSV: 2A202603241
- Họ và tên: Nguyễn Mạnh Quang
- Mã nhóm: NHOM04N
- Vai trò: P4 Trưởng báo cáo

## Việc đã thực hiện

- T1–T3: dựng khung 5 slide, tổng hợp số tái lập và các lát nổi bật từ [metrics_repro.md](../../ket-qua/metrics_repro.md) và [slices.md](../../ket-qua/slices.md).
- T4: phân loại mẫu #31–40, phản biện mẫu #01–05 của Nam, rồi bàn giao thống kê nguyên nhân cho Thủy.
- T5: tổng hợp căn cứ 7 thao tác sửa nhãn từ `fixes.csv` cho phần báo cáo.
- T6: hoàn thiện [group_report.md](group_report.md), [decision.md](../../ket-qua/decision.md) và [present.pdf](../../ket-qua/present.pdf).
- T7: chuẩn bị phần mở bài và chốt quyết định khi trình bày.

## Kiểm chứng và điều đã học

Đã kiểm tra `triage.json` gồm 40/40 episode, mỗi episode có mã nguyên nhân và bằng chứng chứa ít nhất một con số. Sau phản biện, mẫu #31–40 của tôi gồm 2 MDL, 5 SNS, 1 LBL và 2 PRC; phản biện #01–05 gồm 3 MDL, 1 SNS và 1 PRC. Episode #33 được phân loại lại từ PRC sang LBL vì lỗi dư xuất hiện ở cả v1/v2 và 2/3 frame ngoài vùng gap.

Đã đối chiếu số của nhóm với số công bố: recall 83,4% → 79,8%, precision 96,8% → 95,9%, IDSW 49 → 94 và Frag 207 → 225 đều khớp 100%. Khi dùng trọng số 2 cho class 5 và 1 cho class 1–4, recall có trọng số là 83,5% → 77,3%, tức giảm 6,2 điểm. Kết quả này cho thấy class 5 là lát cần ưu tiên kiểm tra, nhưng mẫu 40 chưa đủ để quy phần chênh recall cho từng nguyên nhân.

Điều đã học: không được kết luận từ loại episode hoặc một chỉ số duy nhất; cần giữ cùng giao thức, so đúng hộp/frame và dùng tử số/mẫu số để phân biệt lỗi mô hình, nhãn, cảm biến và quy trình.
