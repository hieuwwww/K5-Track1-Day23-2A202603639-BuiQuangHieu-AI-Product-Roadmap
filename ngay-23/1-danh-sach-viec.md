# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Các mốc và ngưỡng dưới đây là mục tiêu kiểm chứng, không phải kết quả đã đạt. Điểm/Hạng do script tính.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Thử luồng nghe tóm tắt có bài gốc cho người trưởng thành muốn cập nhật tin tiếng Việt | Tìm được bài phù hợp, nghe được và nắm đúng dữ kiện | Ta tin rằng danh sách theo chủ đề cùng bản nghe đã duyệt, dẫn về bài gốc sẽ giúp người thử hoàn tất một nhiệm vụ nghe có ích mà vẫn tự kiểm tra được nguồn. | ≥ 16/20 nhiệm vụ nghe có ích vào ngày 90; 5 người thử, mỗi người 4 nhiệm vụ. Đây là mục tiêu pilot. |
| 2 | Lập hồ sơ phát hành cho QA, PO và người phụ trách nội dung | Phát hiện lỗi và truy được bản nháp về nguồn/phiên bản | Ta tin rằng bộ đề khóa và trace theo từng bản sẽ giúp nhóm chặn bản thiếu nguồn và phân loại lỗi trước khi mở pilot. | ≥ 500 ca độc lập theo bài, đủ nhãn/trace; cả 4 nhóm rủi ro (sai dữ kiện, quyền nguồn, dữ liệu cá nhân, sự cố phát) đều có người xử lý trước ngày 60. |
| 3 | Thử tự động hóa một phần với nguồn đã thẩm định và người phụ trách nội dung | Giảm tải duyệt nhưng không giảm độ chính xác, khả năng truy nguồn | Ta tin rằng giới hạn nguồn/chủ đề và chuyển ca bất định vào hàng chờ sẽ giảm số bản phải duyệt mà vẫn giữ chất lượng. | Đúng và đủ nguồn ≥ 97%, 0 lỗi nghiêm trọng trên ≥ 500 ca khóa mới; tỷ lệ duyệt ≤ 10% trên ≥ 200 bản chạy song song; quyết định ngày 180. |
| 4 | Khám phá phát tự động có giám sát cho người nghe tin thường xuyên | Mở rộng bản tin có nguồn nhưng vẫn gỡ được khi có lỗi | Ta tin rằng kiểm tra điều kiện trước phát cùng lấy mẫu hậu kiểm giúp mở rộng nội dung đủ điều kiện mà người trực vẫn giữ quyền dừng. | Mục tiêu xét tiếp vào ngày 270 nếu được kích hoạt: đúng và đủ nguồn ≥ 97%, 0 lỗi nghiêm trọng trên ≥ 1.000 ca khóa mới và duyệt ≤ 5% trên ≥ 200 bản chạy song song; chỉ kiểm chứng sau Mức 2. |
| 5 | Dùng dịch vụ TTS tiếng Việt có thể thay thế cho người bấm Nghe | Rút ngắn thời gian chờ để bắt đầu nghe | Ta tin rằng dùng TTS có cache ở tầng sản phẩm sẽ giúp người thử nghe được âm thanh đầu nhanh hơn mà không khóa chặt sản phẩm vào một nhà cung cấp. | Ít nhất 18/20 lần phát mẫu có âm thanh đầu trong ≤ 10 giây trước ngày 30, trên cùng thiết bị và điều kiện mạng đã ghi. |
| 6 | Đánh giá đề xuất hỏi đáp mở về tin tức cho người muốn đào sâu chủ đề | Trả lời đúng hoặc nêu rõ giới hạn khi nguồn không đủ | Ta tin rằng hỏi đáp mở chỉ đáng xem xét nếu phân biệt được thông tin có trong bài với điều chưa xác minh. | Chỉ xem lại đề xuất vào ngày 180 nếu đạt ≥ 45/50 câu đúng hoặc từ chối có lý do trên bộ câu hỏi đã khóa; chưa lập kế hoạch xây trước khi có bằng chứng riêng. |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Hệ số sẵn sàng và độ tự tin là đánh giá lập kế hoạch của bài này, không phải kết quả đo.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 5 | 0,8 | 2 | 0,7 | 0,3 | 0,1 | 7,13 | 1 | Tự làm | Đây là phép thử trực tiếp giá trị nghe tin có nguồn. Giới hạn pilot nhỏ giúp kiểm tra luồng trước khi cam kết tự động hóa rộng. |
| 2 | 5 | 5 | 0,8 | 3 | 0,6 | 0,2 | 0,1 | 4,43 | 2 | Tự làm | Là điều kiện an toàn và đo lường để việc 1 có thể diễn ra; ưu tiên dựng bộ đề/trace dù không phải tính năng người dùng nhìn thấy. |
| 3 | 4 | 5 | 0,5 | 4 | 0,6 | 0,2 | 0,2 | 1,58 | 3 | Chờ | Tiềm năng giảm chi phí đáng thử, nhưng chỉ mở sau khi pilot và bộ đánh giá đủ tin cậy; xem quyết định ngày 90/180 theo cổng. |
| 4 | 3 | 4 | 0,5 | 5 | 0,5 | 0,2 | 0,2 | 0,73 | 5 | Chờ | Chi phí tích hợp, giám sát và diễn tập gỡ cao; chỉ kích hoạt khi Mức 2 đã vận hành ổn định và có người trực. Xem lại ở ngày 180. |
| 5 | 4 | 3 | 0,5 | 2 | 0,7 | 0,3 | 0,9 | 1,24 | 4 | Mua | TTS phổ thông có nguy cơ trở thành tính năng nền tảng. Mua/dùng dịch vụ thay thế được, còn kiểm soát cache và luồng nguồn trong sản phẩm. |
| 6 | 3 | 2 | 0,5 | 5 | 0,4 | 0,2 | 0,9 | 0,21 | 6 | Không làm | Bằng chứng nhóm nêu về Edge (54/54 lượt dự phòng trong luồng hỏi bằng bàn phím) không chứng minh nhu cầu hỏi đáp TinMạch; mức bị nuốt cao và việc này làm phân tán pilot nghe có nguồn. |
| 7 | | | | | | | | | | | |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 1 có điểm giá trị cao nhờ bao phủ và tác động trực tiếp lên trải nghiệm cốt lõi; điểm không tự quyết định lịch triển khai. Việc 2 vẫn phải làm trước về mặt vận hành vì nó cung cấp bộ đề và trace để kiểm soát pilot.
- Ghi chú lựa chọn: TTS được chọn `Mua` do rủi ro bị nền tảng thay thế cao; việc hỏi đáp mở bị loại khỏi phạm vi hiện tại dựa trên mức phù hợp thấp với mục tiêu pilot, không kết luận rằng mọi hệ hỏi đáp đều không hữu ích.
