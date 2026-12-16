# Báo cáo gửi đội mô hình — Nhóm 01 (N01)

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Nhóm tái lập khớp hoàn toàn số công bố của đội mô hình: recall gộp giảm 3,59 điểm phần trăm (83,38% → 79,78%, mất 245 TP trên 6816 hộp nhãn) và IDSW tăng gần gấp đôi (49 → 94), trong đó 85,71% TP mất ròng (210/245) tập trung ở Class 5 (-40,23 đpt) và 243/245 TP mất nằm ở lát ≥ 8 điểm LiDAR; trên mẫu 40 episode v2, nguyên nhân mô hình (MDL) chiếm 23/40 (57,5%) còn nhãn (LBL) chỉ 4/40 (10,0%). Kết luận quy toàn bộ suy giảm cho lỗi nhãn là chưa đúng cơ sở; nhóm đề xuất **Rework** mô hình v2 trước khi phát hành, đồng thời áp 4 thao tác sửa nhãn đã xác minh bằng LiDAR và rà soát quy trình quanh khoảng đứt dữ liệu.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,38% (5683/6816), v2 = 79,78% (5438/6816). Chênh lệch = -3,59 điểm phần trăm (-245 TP trên cùng 6816 hộp nhãn; giao thức BEV IoU ≥ 0,3, khớp tham lam, không xét class). Precision v1 = 96,83% (5683/5869) → v2 = 95,86% (5438/5673), IDSW 49 → 94 (+45), Frag 207 → 225 (+18).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | ---: | ---: |
| MDL | 23 | 40 |
| LBL | 4 | 40 |
| SNS | 10 | 40 |
| PRC | 3 | 40 |

**Giới hạn suy luận:** Chưa đủ chứng cứ để quy trực tiếp phần chênh lệch recall (-3,59 đpt) cho từng nguyên nhân gốc (`MDL/LBL/SNS/PRC`) chỉ từ bảng đếm mẫu 40 episode v2, vì mẫu 40 ưu tiên theo loại lỗi (tối đa 24 episode cấu trúc `id/cls/yaw/size`, sau đó ưu tiên `miss/fp` ≥ 3 frame) chứ không phải mẫu ngẫu nhiên toàn bộ hộp nhãn. Đối chiếu trực tiếp cùng 6816 hộp nhãn và frame giữa hai bản cho thấy v2 mất 245 TP và không thêm TP mới nào (0 TP mới), trong đó Class 5 đóng góp 210/245 (85,71%) và lát LiDAR ≥ 8 điểm mất 243/245 TP.

## Căn cứ sửa nhãn

Tổng cộng **4/30 thao tác** trong `ket-qua/fixes.csv`, đều dựa trên bằng chứng điểm LiDAR, không sửa nhãn cho khớp dự đoán v2:
- **Thao tác 1–2 (`set_size` 12,6×3,1×3,1 m và `set_class` = 3 cho 1 track ở `sequence_01`):** Ở f0–4, cụm điểm LiDAR trải dài ~14–15 m, phù hợp xe dài class 3 (f0–5 dài 12,3–13,2 m); riêng f6 cuối track có 0 điểm LiDAR và bị đổi nhầm sang 8,9 m, class 2 nên chuẩn hóa lại kích thước và class thống nhất theo phần có LiDAR.
- **Thao tác 3 (`set_class` = 1 cho 1 track ở `sequence_01`):** Cả 10 frame đều có kích thước dài 3,9–4,8 m, rộng ~1,8 m, cao ~1,45 m (trừ f2 cao 2,22 m), khớp phân bố ô tô con (class 1) thay vì class 2.
- **Thao tác 4 (`delete_label` ở f45–46 cho 1 track ở `sequence_05`):** Hai frame f45–46 có 0 điểm LiDAR trong hộp nên xóa bỏ, giữ lại f44 (70 điểm) và f43 (76 điểm).
- **Lỗi nhãn ghi khuyến nghị ngoài `fixes.csv`:** 1 episode LBL dạng đổi ID/nhãn chồng ở `sequence_01` chưa đủ căn cứ LiDAR để chọn dứt khoát `merge` hay `split` nên giữ nguyên để đội QC xác minh thêm.
- **Phần chất lượng nhãn khôi phục:** Cập nhật khi coach chấm tag `fixes-d28` và trả điểm tổng hợp.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL (suy giảm Class 5, đoán ngắn xe lớn & tăng IDSW) | MDL chiếm 23/40 (57,5%) mẫu (10 id, 5 miss, 5 size, 3 yaw); Class 5 giảm 40,23 đpt (441/522 = 84,48% → 231/522 = 44,25%, 210/245 = 85,71% TP mất ròng); lát LiDAR ≥ 8 điểm mất 243 TP; v2 ước lượng ngắn ~38% chiều dài xe dài (class 3) dù đủ hàng trăm điểm LiDAR; IDSW tăng +45 (49 → 94; liền kề 27 → 51). | Khắc phục detector Class 5, hiệu chỉnh hồi quy chiều dài xe lớn và bộ liên kết ID của tracker v2 trước khi phát hành. | Cao (P0) |
| 2 | SNS (vùng thưa/mất điểm LiDAR) | SNS chiếm 10/40 (25,0%) mẫu (8 miss, 1 id, 1 yaw); lát < 8 điểm LiDAR có recall thấp ở cả hai bản: v1 8,22% (73/888) và v2 8,00% (71/888), chỉ chênh -2 TP. | Tách báo cáo đánh giá theo mật độ LiDAR (≥ 8 vs < 8 điểm) và bổ sung cảm biến phụ/camera ở vùng xa, vùng khuất. | Trung bình (P1) |
| 3 | LBL (lỗi nhãn cục bộ) | LBL chiếm 4/40 (10,0%) mẫu (1 size, 1 cls, 1 id, 1 miss); đã xác minh LiDAR và sửa 4 thao tác trong `ket-qua/fixes.csv`, còn 1 ca đổi ID/nhãn chồng ghi khuyến nghị. | Áp 4 thao tác sửa đã xác minh LiDAR và bổ sung bước QC nhất quán kích thước, class, hướng, ID theo track trước khi dùng làm benchmark. | Trung bình (P1) |
| 4 | PRC (lỗi đồng thời quanh khoảng đứt) | PRC chiếm 3/40 (7,5%) mẫu (1 fp, 1 id, 1 miss); mức giảm gần/xa gap gộp tương đương (-3,69 vs -3,57 đpt), nhưng tại `sequence_03` frame 22 (gần gap) cả v1 và v2 cùng bỏ sót 33/35 hộp trên 33 track. | Rà soát đồng bộ frame/timestamp và cơ chế bù `ego = null` quanh khoảng đứt dữ liệu, đặc biệt `sequence_03` frame 22. | Trung bình (P1) |

## Recall có trọng số theo class

Chọn bộ trọng số dương **(1, 1, 1, 2, 2)** cho class 1, 2, 3, 4, 5 (tăng trọng số ×2 cho class 4–5 nhằm đánh giá độ nhạy của kết luận khi ưu tiên nhóm đối tượng dễ tổn thương/dễ bỏ sót; lưu ý bộ trọng số mang tính khảo sát độ nhạy, chưa xác lập mức độ nguy hiểm vận hành thực tế). Dùng cùng giao thức khớp (BEV IoU ≥ 0,3, tham lam, không xét class) và cùng bộ trọng số cho cả v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | ---: | ---: | ---: |
| v1 | 7231 | 8658 | 83,52% |
| v2 | 6762 | 8658 | 78,10% |

So với recall thường (giảm 3,59 đpt: 83,38% → 79,78%), recall có trọng số giảm mạnh hơn tới **5,42 đpt** (lớn hơn 1,82 đpt), cho thấy recall gộp không trọng số đã che bớt mức suy giảm nghiêm trọng ở Class 5. **IDSW báo riêng theo số lần đổi ID:** v1 = **49**, v2 = **94** (tăng +45 sự kiện; định nghĩa liền kề: 27 → 51).

## Quyết định: Rework (mô hình v2) — điều kiện: khôi phục Recall Class 5 ≥ 80%, giảm IDSW ≤ 49 và áp 4 thao tác sửa nhãn đã xác minh

Chi tiết trong `ket-qua/decision.md`.