# Thành viên và phân công · Day 28

- **Tên nhóm** 04n
- **Mã nhóm dùng cho `evalkit` và `error_triage.html`** `NHOM04N`

| Họ và tên | MSSV | Vai trò | Phần việc |
| --- | --- | --- | --- |
| Lưu Nhật Nam | 2A202603243 | Trưởng nhóm · P3 – Trưởng sửa nhãn kiêm P5 – Điều phối | Chốt mã nhóm, theo dõi các checkpoint, kiểm căn cứ LiDAR và chốt `fixes.csv`. Nộp tag `fixes-d28` ở phút 110 và `nop-d28` cùng nhánh nộp ở phút 135. |
| Lê Hoàng Đức | 2A202603334 | P1 – Trưởng đánh giá | Tái lập chỉ số v1/v2, phân tích theo lát và thời gian. Bàn giao `metrics_repro.md` ở phút 30, `slices.md` ở phút 45 và cùng Quang kiểm recall có trọng số. |
| Trần Hữu Thủy | 2A202604042 | P2 – Trưởng phân loại | Đối chiếu mẫu 40 episode, hợp nhất các bản phân loại, xử lý xung đột và kiểm bằng chứng có số. Gửi `triage.json` và `sample40.json` ở phút 90. |
| Nguyễn Mạnh Quang | 2A202603241 | P4 – Trưởng báo cáo | Tổng hợp phát hiện, căn cứ sửa nhãn và quyết định. Hoàn thiện `group_report.md`, `decision.md` và `present.pdf` gồm 5 slide, tập hợp 4 báo cáo cá nhân để Nam nộp. |

## T4 · Phân loại và phản biện chéo

Dùng số thứ tự trong mẫu 40 episode của mã `NHOM04N` ở thẻ 3. Mỗi người phân loại 10 episode và phản biện ít nhất 5 episode của thành viên khác.

| Thành viên | Phân loại | Phản biện chéo |
| --- | --- | --- |
| Nam | #01–10 | #11–15 của Đức |
| Đức | #11–20 | #21–25 của Thủy |
| Thủy | #21–30 | #31–35 của Quang |
| Quang | #31–40 | #01–05 của Nam |

## Trách nhiệm theo vai trò

| Mã | Vai trò | Dẫn chặng | Việc chính |
| --- | --- | --- | --- |
| P1 | Trưởng đánh giá | T2–T3 (10–45′) | Chạy `evalkit`, giữ `metrics_repro.md` và `slices.md`; mọi số đều có tử số và mẫu số |
| P2 | Trưởng phân loại | T4 (45–90′) | Giữ `triage.json`; mỗi nguyên nhân gốc có bằng chứng bằng số |
| P3 | Trưởng sửa nhãn | T5 (90–110′) | Giữ `fixes.csv`; mỗi thao tác sửa có bằng chứng LiDAR ghi kèm |
| P4 | Trưởng báo cáo | T6 (110–135′) | Giữ `report/team/group_report.md`, `decision.md`, `present.pdf` |
| P5 | Điều phối | cả buổi | Giữ giờ, kiểm mốc nộp và tag, giữ quy tắc bảo mật dữ liệu |

Giữ nguyên mã nhóm đến lúc nộp. Mỗi thành viên sao chép [mẫu báo cáo cá nhân](templates/individual_report.md) vào `report/team/`, ghi phần đóng góp, cách kiểm chứng và điều đã học.
