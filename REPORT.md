# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt`.
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`): 30 ảnh; `car`: 80 box, `truck`: 6 box, `pedestrian`: 11 box.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do**: dùng danh sách do `python3 tools/al.py init --seed 42` tạo. Danh sách hiện tại khớp với kết quả của seed 42, trải mẫu qua các đoạn ghi và tránh chọn ảnh cách nhau dưới 3 giây trong cùng đoạn để tăng độ đa dạng, giảm ảnh gần trùng.
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có): N/A — repo không ghi nhận quy ước bổ sung; áp dụng `docs/GUIDELINE.md`.

## 2. Kết quả từng phase

Các phase dùng cùng bộ test cố định 30 ảnh và weight `yolo26n.pt`. Bảng dưới lấy từ `results/summary.md`.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.590 | 0.755 | 0.763 | 0.759 | 0.850 | 0.200 | 0.720 |
| round0 | 20 | 0.553 | 0.782 | 0.814 | 0.798 | 0.910 | 0.293 | 0.455 |
| round1 | 35 | 0.689 | 0.828 | 0.845 | 0.837 | 0.905 | 0.433 | 0.729 |
| round2 | 50 | 0.617 | 0.804 | 0.845 | 0.824 | 0.919 | 0.283 | 0.650 |

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

## 3. Từng vòng active learning

Vòng 0 có đủ 20 ảnh trong `labels/round0.xml`; vì gán từ đầu, không có thống kê sửa pre-label. Vòng 3 đã có danh sách và pre-label nhưng chưa có nhãn đã import hoặc kết quả train, nên chưa tính là vòng hoàn thành.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 45 / 15 / 3 / 12 / 10 | `d19_060.jpg` (uncertainty 0.9525, 13 box dự đoán): xe trong vùng bóng tối và nhiều xe gần nhau khiến độ tin cậy model không chắc chắn. |
| round2 | 15 / 15 | 43 / 7 / 1 / 4 / 5 | `d19_237.jpg` (uncertainty 0.7983): nhiều xe trong cảnh giao thông có vùng tối/che khuất, làm dự đoán kém chắc chắn. |

## 4. Phân tích

- **So sánh model sau train với baseline COCO**: mAP50 tăng từ 0.590 ở baseline lên 0.617 ở round2 (+0.028), nhưng đạt cao nhất 0.689 ở round1 rồi giảm 0.071 ở round2. So với baseline, round2 cải thiện AP50 `car` từ 0.850 lên 0.919 và `truck` từ 0.200 lên 0.283; `pedestrian` giảm từ 0.720 xuống 0.650.
- **Lớp cải thiện nhiều nhất và kém nhất**: `truck` tăng nhiều nhất so với baseline (+0.084 AP50), nhưng vẫn có AP50 thấp (0.283 ở round2). `pedestrian` là lớp kém nhất ở round2 so với baseline (-0.070); lớp này có ít nhãn test (11 box), và các người đi bộ nhỏ, đứng gần nhau hoặc bị che khuất có thể khó phát hiện ổn định. Kết quả trên một bộ test nhỏ nên không đủ để kết luận nguyên nhân chắc chắn.
- **Lỗi theo ID ảnh**: ở `d19_253.jpg`, round2 bỏ sót người đi bộ có box khoảng `(259,147)-(269,175)`; người này nằm sát các box người khác nên có thể bị lẫn trong nhóm nhỏ, đông. Ở `d19_272.jpg`, model dự đoán `car` cho vùng khoảng `(57,129)-(121,172)` trong khi nhãn thật là `truck` khoảng `(59,130)-(121,182)`; đây là nhầm lớp giữa hai loại xe có hình dáng gần nhau.
- **Ảnh model chọn so với vòng 0**: 15 ảnh model chọn cho round1 không trùng ảnh nào trong 20 ảnh vòng 0. Vòng 0 được lấy mẫu bằng seed 42, trải qua nhiều đoạn ghi; model chọn vòng sau dựa trên độ bất định dự đoán, ưu tiên ảnh có điểm uncertainty cao như `d19_060.jpg` (0.9525).

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test gồm 30 ảnh từ ba đoạn ghi `R04`, `R05`, `R06` (mỗi đoạn 10 ảnh), với phân bố 80 box `car`, 6 `truck`, 11 `pedestrian`. Quy mô nhỏ và mất cân bằng lớp khiến AP50, nhất là của `truck`, nhạy với một vài dự đoán; kết quả không đại diện chắc chắn cho các đoạn ghi hoặc điều kiện khác.
- Tôi dừng ở round2, vòng cuối có nhãn và kết quả train trong repo (50 ảnh train). Danh sách và pre-label round3 đã được tạo nhưng chưa có nhãn import hay kết quả train; lý do cá nhân dừng ở đây chưa được ghi lại (N/A). Nếu có thêm hai giờ, tôi sẽ kiểm tra và duyệt 15 ảnh round3, import nhãn, train/unpack, rồi so sánh metrics trên cùng bộ test cố định và cập nhật báo cáo theo kết quả thực tế.
