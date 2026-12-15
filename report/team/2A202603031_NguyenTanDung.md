# Báo cáo cá nhân · Day 28

- MSSV: 2A202603031
- Họ và tên: Nguyễn Tấn Dũng
- Mã nhóm: N01
- Vai trò: P5 – Điều phối, trưởng nhóm

## Việc đã thực hiện

- T1: Chuẩn bị repository, kiểm tra môi trường thực hành,
  phân công nhiệm vụ cho 5 thành viên và hoàn thiện TEAM.md.
- T2: Kiểm tra kết quả tái lập các chỉ số đánh giá giữa
  mô hình V1 và V2 bằng evalkit.
- T4: Trực tiếp phân tích 8/40 episode, bao gồm 5 lỗi ID,
  2 lỗi Yaw và 1 lỗi Size.
- Đánh giá nguyên nhân gốc dựa trên Point Cloud, IoU BEV,
  độ ổn định của nhãn và diễn biến tracking qua các frame.
- Tiếp nhận phản biện chéo, xem xét các giả thuyết nguyên nhân
  và chốt kết quả phân loại cá nhân.
- Đối chiếu mẫu episode cá nhân với mẫu của nhóm,
  xác nhận hai tệp không có khác biệt.
- Điều phối tiến độ và phối hợp tổng hợp kết quả nhóm.

Kết quả tham chiếu:
- TEAM.md
- ket-qua/metrics_repro.md
- ket-qua/slices.md
- ket-qua/sample40.json
- ket-qua/triage.json (kết quả tổng hợp nhóm)

## Kiểm chứng và điều đã học

Kiểm tra môi trường bằng check_setup.py và chạy bộ kiểm thử
evalkit, kết quả 9/9 kiểm thử đạt.

Kết quả đánh giá tổng hợp trên 5 sequence cho thấy:

| Chỉ số | V1 | V2 |
| --- | ---: | ---: |
| Recall | 83,4% | 79,8% |
| Precision | 96,8% | 95,9% |
| ID Switch | 49 | 94 |
| Fragmentation | 207 | 225 |

Recall giảm 3,6 điểm phần trăm và số lỗi ID Switch tăng 45.
Điều này cho thấy cần phân tích đồng thời khả năng phát hiện
và duy trì định danh của mô hình.

Qua bài thực hành, tôi hiểu rằng hiện tượng lỗi không đồng
nghĩa với nguyên nhân gốc. Một lỗi có thể xuất phát từ nhãn,
mô hình, cảm biến hoặc quy trình xử lý dữ liệu.

Việc phân loại cần dựa trên nhiều nguồn bằng chứng và diễn
biến qua các frame, thay vì chỉ dựa vào một thông số hoặc
sự khác biệt giữa nhãn và dự đoán. Khi chưa đủ bằng chứng,
cần ghi rõ giả thuyết và phương pháp kiểm chứng tiếp theo.
