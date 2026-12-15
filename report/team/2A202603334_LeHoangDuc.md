# Báo cáo cá nhân · Day 28

- MSSV: 2A202603334
- Họ và tên: Lê Hoàng Đức
- Mã nhóm và vai trò: NHOM04N · P1 Trưởng đánh giá

## Việc đã thực hiện

**T2 · Tái lập số liệu** (`ket-qua/metrics_repro.md`). Chạy `python -m evalkit --metrics all` cho v1 và v2 với giao thức của đội mô hình (BEV IoU ≥ 0,3, khớp 1–1 tham lam, không xét class, gộp bằng cách cộng tử số và mẫu số 5 sequence). Số của nhóm khớp hoàn toàn số công bố ở cả 8 chỉ số: recall 83,4% (5683/6816) → 79,8% (5438/6816), precision 96,8% (5683/5869) → 95,9% (5438/5673), IDSW 49 → 94, Frag 207 → 225. Đã bàn giao bảng gộp và giao thức cho Quang.

**T3 · Cắt lát** (`ket-qua/slices.md`). Cắt recall của v1 và v2 theo khoảng cách, class 1–5, số điểm LiDAR trong hộp, vị trí trong sequence và vùng gần khoảng đứt dữ liệu, mỗi ô có tử số và mẫu số. Thêm một phép đo về số track lỗi mỗi frame trong vùng gap (gap ± 1 frame) so với ngoài gap. Đã gửi Thủy các lát và vùng thời gian cần chú ý, gửi Quang bảng theo class.

**T4 · Phân loại.** Phân loại mẫu #11–20 trên `error_triage.html` bằng mã nhóm đã thống nhất. Với mỗi episode, đối chiếu số điểm LiDAR, khoảng cách, độ nhảy kích thước/hướng của nhãn, và việc v1 có lỗi ở cùng chỗ hay không. Đã xuất phần `triage.json` của mình và gửi Thủy qua kênh nội bộ để hợp nhất (`ket-qua/triage.json`). Đã đồng ý với kết quả mẫu #21–25 của Thủy

**T5–T7.** Hỗ trợ Nam đối chiếu hình học và đơn vị cho `fixes.csv`. Cùng Quang chốt trọng số và tính recall có trọng số. 


Sản phẩm của mình nằm ở `ket-qua/metrics_repro.md` và `ket-qua/slices.md` trên nhánh riêng, đã được gộp vào nhánh nộp của nhóm.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm.** Recall gộp giảm 3,6 điểm từ v1 sang v2 (mất 245 hộp nhãn được khớp), và mức giảm này gần như nằm hoàn toàn ở một class. Class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), tức mất 210 trong 245 hộp (khoảng 86%). Bốn class còn lại thay đổi rất ít. Nếu loại Class 5, recall gộp chỉ giảm từ 83,3% (5242/6294) xuống 82,7% (5207/6294).

**Cách kiểm.** Chạy script cắt lát trên cùng tập hộp nhãn cho cả hai bản. Kiểm tính nhất quán: ở mỗi trục cắt (khoảng cách, số điểm, frame, gap, class), tổng mẫu số đều bằng 6816 và tổng tử số bằng 5683 (v1) và 5438 (v2), khớp với kết quả ở T2. Sau đó tính lại recall khi bỏ Class 5 để xem phần còn lại có giảm đáng kể không.

Mình cũng kiểm giả thuyết lỗi quy trình quanh khoảng đứt dữ liệu: gộp 5 sequence, vùng gap có 5,6 track lỗi mỗi frame, ít hơn ngoài gap (6,9). Điều này không ủng hộ giải thích "lỗi do khoảng đứt" ở mức toàn tập. Ngoại lệ là một sequence có vùng gap cao gấp khoảng 2 lần ngoài gap ở cả v1 và v2, nhưng chỉ có 6 frame nên chưa đủ để kết luận.

**Điều đã học.** Một chỉ số gộp như "recall giảm 3,6 điểm" có thể che đi việc sự suy giảm tập trung vào một nhóm nhỏ, và nếu chỉ tin vào con số đó thì sẽ tìm nguyên nhân ở sai chỗ. Cắt lát trước khi kết luận cho thấy đây chủ yếu là sự cố của một class chứ không phải suy giảm đều trên toàn bộ dữ liệu. Mình cũng học được rằng một giả thuyết hợp lý (khoảng đứt dữ liệu gây lỗi quy trình) vẫn phải kiểm bằng phép đo có đối chứng (trong gap so với ngoài gap) rồi mới dùng làm nguyên nhân, và rằng kết quả kiểm có thể bác bỏ nó.