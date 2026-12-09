# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Ngày 0 là ngày PO và QA chốt phạm vi, nguồn được dùng và người chịu trách nhiệm. Các ngưỡng là mục tiêu của lộ trình, chưa phải kết quả pilot.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Việc 2: lập bộ đề/trace/hồ sơ; sau đó việc 1: pilot luồng nghe có nguồn với 5 người. | Việc 3: kiểm chứng tự động một phần với nguồn/chủ đề được duyệt. | Việc 4: chỉ khám phá phát tự động có giám sát sau khi Mức 2 ổn định. |
| 2. Giả thuyết | Người muốn cập nhật tin tiếng Việt nhanh có thể chọn đúng bài và nắm dữ kiện khi bản nghe đã duyệt, gắn nguồn. | Phân luồng ngoại lệ giúp giảm duyệt mà vẫn giữ đúng dữ kiện theo nguồn. | Kiểm tra điều kiện đầu vào và hậu kiểm mẫu giúp thêm bản nghe có ích mà vẫn gỡ nhanh được. |
| 3. Chỉ số và ngưỡng | ≥ 16/20 nhiệm vụ nghe có ích vào ngày 90 (5 người × 4 nhiệm vụ); cổng phát hành: ≥ 95% đúng/đủ nguồn, 0 lỗi nghiêm trọng trên ≥ 500 ca. | ≥ 97% đúng/đủ nguồn, duyệt ≤ 10%, chi phí ≤ 1.200đ/bản và biên giá trị đo được ≥ 60%. | ≥ 97% đúng/đủ nguồn, 0 lỗi nghiêm trọng trên ≥ 1.000 ca; duyệt ≤ 5% trên ≥ 200 bản chạy song song. |
| 4. Mức tự động | Bắt đầu Mức 0; chỉ lên Mức 1 sau cổng. | Mức 1 → Mức 2 sau khi qua cổng chất lượng, duyệt và kinh tế. | Chỉ xem xét Mức 3 sau khi Mức 2 ổn định, có trực và diễn tập gỡ đạt. |
| 5. Cổng đánh giá | ≥ 95% đúng/đủ nguồn, 0 lỗi nghiêm trọng trên ≥ 500 ca độc lập theo bài; Trưởng QA và PO ký xác nhận trước khi pilot phát bản. | ≥ 97%, 0 lỗi nghiêm trọng trên ≥ 500 ca khóa mới; duyệt ≤ 10% trên ≥ 200 bản chạy song song; Trưởng QA, PO và người phụ trách nội dung xác nhận. | Theo NV3: ≥ 1.000 ca khóa mới, duyệt ≤ 5% trên ≥ 200 bản chạy song song, diễn tập gỡ đạt; QA và người phụ trách nội dung xác nhận. |
| 6. Điều kiện cần | Khóa bộ 500 ca; trace phiên bản/nguồn; chặn bản thiếu nguồn; nút gỡ và người trực; phân loại rủi ro, kiểm quyền nguồn, thông báo AI. | Mở rộng tập khóa theo nguồn/chủ đề; dashboard, cảnh báo và lùi mức; xác nhận lại quyền nguồn, có người trực ngoại lệ. | Có hậu kiểm, log truy vết, quyền dừng phát và cách gỡ khi nguồn bị rút; chỉ kích hoạt nếu đủ năng lực trực. |
| 7. Căn cứ kinh tế | Theo kịch bản NV3: 735đ mô hình tham chiếu + 165đ hạ tầng giả định; 2.900đ/bản ở Mức 0 và 1.700đ ở Mức 1. Trần biến phí pilot đề xuất 2.100.000đ cho tối đa 500 ca đánh giá + 200 bản pilot. | Kịch bản Mức 2: 1.100đ/bản, biên giá trị 63%; chỉ mở rộng nếu đo thực xác nhận chi phí ≤ 1.200đ và biên ≥ 60%. | So giá trị tăng thêm với chi phí trực/hậu kiểm; chỉ làm nếu biên đo thực còn ≥ 60%. |
| 8. Điều kiện dừng | NẾU < 16/20 nhiệm vụ đạt vào ngày 90 THÌ dừng tuyển mới và lùi về Mức 0. Nếu có ≥ 1 lỗi nghiêm trọng đã phát hoặc chi biến phí chạm 2.100.000đ THÌ dừng phát/tạo bản mới ngay. | Nếu ngày 180 trượt cổng, chi phí > 1.200đ/bản hoặc biên < 60% THÌ giữ Mức 1, giới hạn nguồn và thiết kế lại. | Không kích hoạt nếu diễn tập gỡ trượt, quyền nguồn không rõ hoặc không có người trực; bỏ hướng nếu không thể khắc phục. |

- Ngày giao của tầng Bây giờ: ngày 60 bàn giao bộ bằng chứng, kết quả cổng Mức 1 và bản pilot trong phạm vi đã chốt; nếu chưa đạt cổng thì giữ Mức 0.
- Ngày ra quyết định của tầng Tiếp theo: ngày 90 quyết định có tiếp tục kiểm chứng Mức 2; ngày 180 quyết định chuyển mức hay giữ Mức 1.
