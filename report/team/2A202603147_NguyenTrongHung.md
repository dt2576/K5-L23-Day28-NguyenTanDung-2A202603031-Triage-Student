# Báo cáo cá nhân · Day 28

- MSSV: 2A202603147
- Họ và tên: Nguyễn Trọng Hùng
- Mã nhóm và vai trò: N01 — P4 (Trưởng báo cáo, quyết định và slide)

## Việc đã thực hiện

- **T1:** Clone repo nhóm, cài đặt môi trường Python và kiểm tra gói dữ liệu bằng `check_setup.py` đạt trạng thái `Sẵn sàng.`.
- **T4 (`judge4`):** Trực tiếp phân tích và phân loại nguyên nhân gốc cho 8/40 episode ở vị trí `#33`–`#40` của mẫu `N01` (`5 SNS`, `2 MDL`, `1 PRC`), kết hợp BEV, đồ thị số điểm LiDAR theo frame và đối chiếu `v1` vs `v2`; xuất tệp phần việc cá nhân gửi P2 gộp vào `ket-qua/triage.json`.
- **T4 (`peer4`):** Phản biện chéo ≥ 5/8 episode (vị trí `#1`–`#8`) của thành viên P5 qua kênh nội bộ được lớp duyệt, chỉ ra nguy cơ gán hàng loạt `MDL` và các ca có dấu hiệu nhãn nhảy hướng ~180°, nhảy diện tích kèm sát khoảng đứt hoặc cần xác minh trực quan trên BEV.
- **T6 (`report`, `decision`, `slides`):** Tổng hợp số liệu tái lập và cắt lát từ P1 (`ket-qua/metrics_repro.md`, `ket-qua/slices.md`), bản gộp 40/40 từ P2 (`ket-qua/triage.json`: `23 MDL`, `10 SNS`, `4 LBL`, `3 PRC`) và căn cứ 4 thao tác sửa nhãn từ P3 (`ket-qua/fixes.csv`) để hoàn thiện `report/team/group_report.md`, `ket-qua/decision.md` và 5 slide trình bày `ket-qua/present.pdf`.

Đường dẫn kết quả trong repo nhóm:
- `report/team/group_report.md`
- `ket-qua/decision.md`
- `ket-qua/present.pdf`
- `report/team/2A202603147_NguyenTrongHung.md`

## Kiểm chứng và điều đã học

Tôi đã tự đối chiếu bộ số liệu tổng hợp (`ket-qua/metrics_repro.md`, `ket-qua/slices.md`, `ket-qua/triage.json`, `ket-qua/fixes.csv`) với 8 episode phụ trách (`#33`–`#40`) bằng `evalkit` so sánh trực tiếp v1 và v2 trên cùng track và khoảng frame:
- Recall gộp giảm **3,59 điểm phần trăm** từ **83,38% (5683/6816)** xuống **79,78% (5438/6816)** (`-245 TP`, 0 TP mới), trong khi **Class 5** giảm **40,23 điểm phần trăm** (**84,48% → 44,25%**, đóng góp **210/245 = 85,71%** TP mất ròng) và **243/245** TP mất nằm ở lát **≥ 8 điểm LiDAR**.
- Với bộ trọng số `(1, 1, 1, 2, 2)`, recall có trọng số giảm mạnh hơn tới **5,42 điểm phần trăm** (**83,52% → 78,10%**, `7231/8658 → 6762/8658`), lớn hơn recall thường **1,82 điểm phần trăm**; **IDSW** báo riêng tăng **49 → 94** (`+45`).
- Trên mẫu 40 episode v2 đã gộp đủ 40/40 có số, `MDL` chiếm **23/40 (57,5%)**, `SNS` **10/40 (25,0%)**, `LBL` **4/40 (10,0%)** và `PRC` **3/40 (7,5%)**; nhóm chốt **4/30 thao tác** sửa nhãn có bằng chứng LiDAR trực tiếp.

Điều đã học: Không thể kết luận nguyên nhân suy giảm chỉ từ một chỉ số gộp hay một frame lỗi đơn lẻ. Việc kiểm tra đồ thị số điểm LiDAR xuyên suốt các frame trước/sau episode kết hợp đối chiếu v1 giúp tách rõ lỗi mất điểm theo vùng cảm biến (`SNS`), suy giảm thật của mô hình v2 (`MDL`), lỗi nhãn cục bộ (`LBL`) và giới hạn suy luận khi diễn giải mẫu 40 episode ưu tiên theo loại lỗi.