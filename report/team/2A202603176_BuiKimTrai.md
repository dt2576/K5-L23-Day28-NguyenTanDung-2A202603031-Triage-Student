# Báo cáo cá nhân · Day 28

- MSSV: **2A202603176**
- Họ và tên: **Bùi Kim Trại**
- Mã nhóm và vai trò: **N01** · Nhóm 01 · K5-L23 · **P3 — Trưởng sửa nhãn và kiểm soát `fixes.csv`**

## Việc đã thực hiện

- **T1 — Chuẩn bị môi trường và mẫu nhóm:** Kiểm tra gói dữ liệu `student_pack/` bằng [check_setup.py](../../check_setup.py) đạt trạng thái `"Sẵn sàng."`, thống nhất mã nhóm `N01` trong [TEAM.md](../../TEAM.md) và đối chiếu mẫu 40 episode trên `error_triage.html` khớp với [ket-qua/sample40.json](../../ket-qua/sample40.json) (40 episode trích từ tổng 1009 episode của bản v2).
- **T4 — Phân loại nguyên nhân gốc và phản biện chéo:** Trực tiếp phân loại **8/40 episode** (vị trí `25–32` trong mẫu `N01`, gồm `7` episode `miss` và `1` episode `fp`), đối chiếu cả hình BEV, đồ thị số điểm LiDAR, bản đồ nhiệt quanh khoảng đứt và kết quả bản v1 qua `evalkit`. Đã xuất tệp phân loại cá nhân gửi P2 tổng hợp vào `ket-qua/triage.json` và phối hợp phản biện chéo cho phần phân loại của đồng đội.
- **T5 — Sửa nhãn có bằng chứng LiDAR ([ket-qua/fixes.csv](../../ket-qua/fixes.csv)):** Tiếp nhận danh sách các vị trí `LBL` từ P2, kiểm tra trực tiếp trên BEV và mật độ điểm LiDAR theo từng frame (không sửa nhãn cho khớp dự đoán v2). Đã hoàn thiện và xuất [ket-qua/fixes.csv](../../ket-qua/fixes.csv) gồm **4/30 thao tác** hợp lệ (`1 set_size`, `2 set_class`, `1 delete_label`), chuyển căn cứ sửa nhãn sang P4 đưa vào [report/team/group_report.md](group_report.md) và bàn giao P5 gắn tag `fixes-d28`.

## Kiểm chứng và điều đã học

- **Kết quả kiểm chứng tổng hợp:** Đối chiếu chỉ số toàn cục do `evalkit` đo lại với giao thức BEV IoU ≥ `0,3`, khớp tham lam, không xét class trong [ket-qua/metrics_repro.md](../../ket-qua/metrics_repro.md): recall gộp giảm từ **83,38% (5683/6816)** ở v1 xuống **79,78% (5438/6816)** ở v2 (giảm **3,59 điểm phần trăm**), precision giảm **96,83% → 95,86%**, IDSW tăng **49 → 94**, Frag tăng **207 → 225**. Trên bảng đối chiếu cùng hộp nhãn giữa hai phiên bản ở [ket-qua/slices.md](../../ket-qua/slices.md), riêng **Class 5** giảm từ **84,48% (441/522)** xuống **44,25% (231/522)**, chiếm **210/245 (85,71%)** mức suy giảm TP ròng của v2.
- **Cách kiểm:** Chạy `python check_setup.py` và dùng `python -m evalkit --episodes ... --v1` đối chiếu trực tiếp tỷ lệ khớp của v1 trên cùng track/frame với v2 kết hợp trình xem BEV, đồ thị số điểm LiDAR và bản đồ nhiệt của `error_triage.html`. Với [ket-qua/fixes.csv](../../ket-qua/fixes.csv), đã kiểm tra định dạng CSV, giới hạn `4/30` dòng, tính tồn tại của track/frame và tính hợp lệ tuần tự theo quy tắc của `error_triage.html` (cả `4/4` dòng đạt hợp lệ).
- **Điều đã học:**
  1. Một chỉ số `miss` hay `fp` đơn lẻ chưa đủ để kết luận lỗi nhãn hay lỗi mô hình: cùng một `miss` có thể do thiếu điểm cảm biến (`SNS`), lỗi đồng bộ sau khoảng đứt (`PRC`), mô hình v2 tụt chất lượng trên một class dù v1 khớp tốt (`MDL`), hoặc nhãn sai (`LBL`).
  2. Việc sửa nhãn bắt buộc phải dựa trên bằng chứng điểm LiDAR và tính liên tục của track, tuyệt đối không chỉnh nhãn cho khớp dự đoán v2 vì sẽ làm sai lệch thước đo đánh giá độc lập.
  3. Khi tổng hợp `fixes.csv`, thứ tự các thao tác rất quan trọng vì `delete_label`, `merge` hoặc `split` ở dòng trên có thể làm đổi tập frame hoặc sinh track ID mới cho các dòng phía sau.
