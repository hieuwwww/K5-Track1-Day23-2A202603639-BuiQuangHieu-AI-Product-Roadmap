# 4 · Lịch rà soát và khám nghiệm trước

## A · Lịch rà soát

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Có ≥ 250 ca gắn nhãn đủ trường; ≥ 18/20 lần phát mẫu có âm thanh đầu trong ≤ 10 giây. | Nếu thiếu ca thì thu hẹp phạm vi/chủ đề; nếu trượt độ trễ thì thử cấu hình hoặc TTS thay thế, chưa mở pilot. | PO và Trưởng QA |
| Ngày 60 | ≥ 500 ca độc lập có nhãn/trace; ≥ 95% đúng và đủ nguồn; 0 lỗi nghiêm trọng; bốn nhóm rủi ro đều có người xử lý. | Bàn giao kết quả. Nếu chưa đạt, giữ Mức 0 và báo lùi pilot Mức 1. | PO và Trưởng QA |
| Ngày 90 | ≥ 16/20 nhiệm vụ nghe có ích; 0 lỗi nghiêm trọng đã phát; biến phí pilot < 2.100.000đ. | Đạt thì cho phép giai đoạn kiểm chứng Mức 2, chưa tự động chuyển mức; dưới 16/20 thì dừng tuyển và lùi Mức 0; thiếu mẫu thì không mở rộng. | PO |
| Có mô hình mới hoặc mô hình hiện tại bị báo ngừng | Bộ đề khóa theo mức hiện tại đạt đúng ngưỡng NV3, 0 lỗi nghiêm trọng; chi phí/bản ≤ 110% phương án hiện tại. | Chạy song song trước khi chuyển; nếu mô hình cũ sắp dừng mà bản thay thế trượt cổng, lùi mức hoặc tạm dừng phát. | Trưởng QA và PO |
| Giá mô hình thay đổi | Giá mô hình tăng ≥ 10% hoặc tổng chi phí Mức 2 vượt 1.200đ/bản. | Tính lại biên; thử cache/giới hạn phạm vi; không mở rộng cho đến khi đạt kinh tế. | PO và Trưởng kỹ thuật |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Trong 20 nhiệm vụ cùng nguồn, đối thủ đạt nhiều hơn ≥ 4 nhiệm vụ nghe có ích và dẫn đúng bài. | Cân nhắc mua phần phổ thông; giữ kiểm soát nguồn, duyệt và gỡ ở TinMạch. | PO |
| Quy định mới hoặc hạn tuân thủ | Có ≥ 1 yêu cầu bắt buộc chưa có bằng chứng đáp ứng hoặc quyền dùng một nguồn không còn rõ. | Chặn nguồn/bước bị ảnh hưởng; chỉ mở lại khi có bằng chứng và người phụ trách xác nhận. | Người phụ trách tuân thủ và PO |

## B · Khám nghiệm trước

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Bản tóm tắt nghe tự nhiên nhưng làm sai tên, số hoặc ngày khiến người nghe nhớ sai tin. | Điều kiện dừng | `3-lo-trinh-ba-tang.md`, Bây giờ dòng 8: dừng phát khi có ≥ 1 lỗi nghiêm trọng đã phát; kiểm 0 lỗi trên bộ đề trước cổng. |
| 2 | Khi có khiếu nại, nhóm không lần ngược được bản phát về đúng bài nguồn và phiên bản mô hình. | Việc tầng Bây giờ | Bây giờ dòng 1 và 6: dựng bộ đề/trace, lưu nguồn và phiên bản trước khi mở pilot. |
| 3 | Số lần gọi, thời gian duyệt và bản bị loại khiến chi phí thực cao hơn kịch bản ước tính. | Rủi ro theo dõi | Tiếp theo dòng 7–8 và rà soát ngày 180: đo chi phí/biên thực; giữ Mức 1 nếu chi phí > 1.200đ hoặc biên < 60%. |
