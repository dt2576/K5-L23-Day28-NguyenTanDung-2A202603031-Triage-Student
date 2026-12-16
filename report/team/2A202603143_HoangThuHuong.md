# Báo cáo cá nhân · Day 28

- MSSV: 2A202603143
- Họ và tên: Hoàng Thu Hương
- Mã nhóm và vai trò: N01 · P3 – Trưởng sửa nhãn và kiểm soát `fixes.csv` (theo `TEAM.md`)

## Việc đã thực hiện

- **T4 · Phân loại nguyên nhân gốc (vị trí 17–24):** phân loại 8 episode trong mẫu 40 của nhóm, mỗi `root_cause` kèm `evidence` có số đo (điểm LiDAR, khoảng cách, so sánh với v1, khoảng cách tới khoảng đứt dữ liệu). File: `local/triage_in/huong_17_24.json` (phiếu cá nhân đã gửi người gộp).
- **T4 · Tổng hợp `triage.json` của nhóm:** chạy kiểm gộp 5 phiếu cá nhân bằng `local/merge_triage.py` — kết quả 40/40 mục, 40/40 evidence có số, không trùng `ep`, không cảnh báo gán hàng loạt theo loại lỗi; kết quả được ghi vào `ket-qua/triage.json` và commit (`e8f4f18`) cùng `ket-qua/sample40.json` (`9e66cff`).
- **Bàn giao T4 → T5:** lập danh sách 4 vị trí gán LBL (vị trí 17, 18, 22, 31 trong mẫu) kèm thao tác sửa nhãn đề xuất cho từng vị trí, chuyển cho người giữ `fixes.csv`.
- Phản biện chéo: đã thực hiện theo phân công (≥ 5 episode của thành viên khác) trên kênh nội bộ được lớp duyệt.

Đường dẫn: `ket-qua/triage.json`, `ket-qua/sample40.json`, phiếu cá nhân `local/triage_in/huong_17_24.json` (ngoài Git theo quy định).

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** bản gộp `ket-qua/triage.json` được kiểm ba lớp — (1) `merge_triage.py` báo "Đã gán 40/40 · evidence có số 40/40", không lỗi; (2) bảng loại lỗi × mã của script được đối chiếu khi lập danh sách LBL; (3) danh sách vị trí LBL được truy vấn lại trực tiếp từ `ket-qua/triage.json` sau khi ghi, phát hiện và sửa một nhầm lẫn khi đọc bảng (đúng 4 vị trí LBL, không phải 5).

**Một điều đã học:** kiểm tra phải đối chiếu với **tệp kết quả cuối**, không chỉ với bảng tổng hợp trung gian. Bảng phân bố loại × mã cho biết tổng số LBL là 4, nhưng mình đã ghép nhầm với danh sách 5 vị trí từ một nguồn khác; chỉ khi truy vấn lại `triage.json` theo từng vị trí mới phát hiện vị trí 24 thực tế là MDL. Với dữ liệu đánh giá, số tổng hợp cần được truy vết ngược về từng bản ghi trước khi dùng để ra quyết định tiếp theo (ở đây: danh sách sửa nhãn T5).

## Giới hạn

- Phần sửa nhãn T5 (`ket-qua/fixes.csv`, ≤ 30 thao tác) chưa thực hiện tại thời điểm viết báo cáo này; sẽ bổ sung kết quả và mức cải thiện chất lượng nhãn sau khi coach trả điểm tổng hợp.
- Phần ước lượng quy chênh lệch recall v1 → v2 cho từng nguyên nhân chưa đủ chứng cứ từ dữ liệu chỉ mô tả mẫu v2; ghi rõ giới hạn này trong báo cáo nhóm.
