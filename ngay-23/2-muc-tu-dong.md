# 3 · Các mức tự động và cổng đánh giá

> Phạm vi: tạo bản tóm tắt/nghe tin có dẫn nguồn. Các ngưỡng là mục tiêu đề xuất; chỉ lên mức khi có người xác nhận và đủ cỡ mẫu.

## A · Bốn mức tự động của sản phẩm

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Tạo bản nháp từ một bài được phép dùng, gợi ý liên kết nguồn; chưa phát tự động. | Biên tập viên đối chiếu toàn bộ bản với bài gốc, sửa và quyết định có phát hay không. | Không cần: điểm xuất phát. | Dữ liệu: nguồn có quyền dùng. Hạ tầng: giữ bản nháp trong khu vực nội bộ. Tuân thủ: đánh dấu nội dung AI. Con người: có biên tập viên chịu trách nhiệm. | 100% | Biên tập viên |
| Mức 1 · Hỗ trợ có duyệt | Tạo bản nghe và gắn cờ thiếu nguồn/không chắc; chỉ gửi bản đủ điều kiện vào hàng duyệt, pilot vẫn cần duyệt trước khi người nghe thử nhận được. | Duyệt mọi ca có cờ và mẫu ngẫu nhiên; chặn bản thiếu nguồn, quản lý danh sách nguồn. | ≥ 95% đúng dữ kiện trọng yếu và dẫn đúng nguồn, 0 lỗi nghiêm trọng trên ≥ 500 ca độc lập theo bài; Trưởng QA và PO xác nhận. Mục tiêu xấp xỉ cận lỗi 0,6% theo quy tắc ba. | Dữ liệu: bộ đề khóa, tách khỏi tập tinh chỉnh. Hạ tầng: trace từng bản, chặn thiếu nguồn, hàng duyệt. Tuân thủ: kiểm quyền nguồn/thông báo AI. Con người: người trực gỡ bản. | 40% | Biên tập viên trực ca |
| Mức 2 · Tự động một phần | Phát trong nhóm chủ đề và nguồn đã duyệt; ngoại lệ, thiếu căn cứ và mức tin cậy thấp chuyển người. | Xử lý ngoại lệ, kiểm tra mẫu theo nguồn, có quyền tắt nguồn và lùi mức. | ≥ 97% đúng và đủ nguồn, 0 lỗi nghiêm trọng trên ≥ 500 ca khóa mới; duyệt ≤ 10% trên ≥ 200 bản chạy song song; Trưởng QA, PO và người phụ trách nội dung xác nhận. | Dữ liệu: tập đánh giá mới theo nguồn/chủ đề. Hạ tầng: dashboard theo phiên bản, cảnh báo, nút lùi mức. Tuân thủ: rà soát phân loại rủi ro và quyền nguồn. Con người: có ca trực xử lý ngoại lệ. | 10% | Biên tập viên trực ca |
| Mức 3 · Tự động có giám sát | Lên lịch phát bản đủ điều kiện trong phạm vi cho phép; chặn ngoại lệ chờ người quyết định. | Theo dõi dashboard, hậu kiểm mẫu, xử lý ngoại lệ và gỡ nội dung nếu cần. | ≥ 97% đúng và đủ nguồn, 0 lỗi nghiêm trọng trên ≥ 1.000 ca khóa mới; duyệt ≤ 5% trên ≥ 200 bản chạy song song; Trưởng QA và người phụ trách nội dung xác nhận, sau diễn tập gỡ đạt. | Dữ liệu: có ca nguồn lỗi/bị rút. Hạ tầng: cảnh báo, truy vết và diễn tập gỡ. Tuân thủ: xác nhận quyền nguồn mới. Con người: phân công trực và quyền dừng phát. | 5% | Người phụ trách nội dung và người trực ngoại lệ |

> Lỗi nghiêm trọng gồm sai chủ thể, số, đơn vị, ngày hoặc gán nguồn làm đổi nghĩa; bản thiếu căn cứ bị phát; hoặc không chặn được ca bắt buộc phải chuyển người. Tỷ lệ duyệt tính trên số bản gửi quy trình, một bản chỉ đếm một lần; tỷ lệ 40%/10%/5% là giả định vận hành, không giới hạn quyền duyệt. Chấm đúng với ca thiếu nguồn khi hệ thống chặn phát và ghi lý do. Chạy song song không đồng nghĩa được phát ra ngoài.

## B · Số đầu vào để tính chi phí mỗi việc

Đơn vị là một bản tóm tắt gửi vào quy trình. Mọi giá trị dưới đây là **kịch bản lập kế hoạch**, chưa được đo trên vận hành TinMạch.

- Chi phí mô hình mỗi việc: 735 đồng (tham chiếu một lần gọi)
- Chi phí hạ tầng, công cụ khác mỗi việc: 165 đồng (ước lượng gộp TTS, lưu trữ và phục vụ audio)
- Số phút mỗi lần duyệt: 2 phút (ước lượng lập kế hoạch)
- Chi phí một giờ của người duyệt: 60.000 đồng/giờ (giả định lập kế hoạch)
- Doanh thu hoặc giá trị mỗi việc: 3.000
- Nguồn các số trên: 735đ/lần gọi theo kịch bản ở tài liệu nhóm `NEXORA_Gate_3_cap_nhat_chi_phi.md`, mục 5 (49.000đ/400.000 token × 6.000 token); tài liệu không có trong repo này nên chưa kiểm chứng độc lập. 165đ hạ tầng, 2 phút duyệt, 60.000đ/giờ và giá trị 3.000đ/bản có ích đều là giả định lập kế hoạch; giá trị ước theo 3 phút lao động thủ công được thay thế × 60.000đ/giờ, chưa trừ bản bị loại. QA cần đo số lần gọi, thời gian duyệt, tỷ lệ bản có ích và chi phí thực.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để script điền: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ giá trị mỗi việc.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 2.900 | 3% |
| Mức 1 | 40% | 1.700 | 43% |
| Mức 2 | 10% | 1.100 | 63% |
| Mức 3 | 5% | 1.000 | 67% |

- Kết luận từ bảng C: Theo giả định hiện tại, Mức 0–1 dùng cho chuẩn bị và pilot giới hạn; Mức 2 mới là mục tiêu có biên ≥ 60%. Đây là biên giá trị theo mô hình một bản có ích/bản vào, chưa tính bản bị loại hay chi phí cố định. Chỉ mở rộng khi đo thực xác nhận chi phí ≤ 1.200đ/bản và biên ≥ 60%; nếu không thì giữ Mức 1 hoặc đổi cách làm.
