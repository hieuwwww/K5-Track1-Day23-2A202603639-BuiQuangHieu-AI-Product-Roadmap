# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Chưa có file CS9 trong repo này. Nguồn nhóm thay thế một phần: `NEXORA_Gate_3_cap_nhat_chi_phi.md`, mục 5; gói 49.000đ/400.000 token, giả định 6.000 token/lần gọi ≈ 735đ/lần. | Dùng 735đ làm tham chiếu chi phí mô hình, không coi là chi phí thực tế/bản; đo số lần gọi, hạ tầng, thời gian duyệt và bản bị loại trước quyết định kinh tế. |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Tài liệu nhóm `NEXORA_Gate_3_cap_nhat_chi_phi.md`, mục 1 và 6 (theo thông tin trong repo thành viên). | Dùng nhu cầu tìm, nghe tin và kiểm tra nguồn để xác định đối tượng, phạm vi pilot; cần lưu bản nguồn trong hồ sơ nhóm để đối chiếu. |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | Nguồn nhóm: `NEXORA_G3_Eval_Microsoft_Edge_2026-12-05.md` nêu 54/54 lượt trả lời dự phòng trên Edge trong bộ so sánh; đây là luồng hỏi đáp bằng bàn phím, không phải đánh giá TinMạch tóm tắt/nghe. | Không suy rộng 54/54 sang chất lượng TinMạch. Việc 2 lập trace riêng cho bài nguồn, bản nháp, phiên bản mô hình, kết quả chấm và lỗi theo từng ca. |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Chưa có bộ đề TinMạch khóa trong repo này. | Việc 2 tạo bộ 500 ca độc lập theo bài, gồm tên riêng, số liệu, ngày và trường hợp thiếu nguồn; khóa tập kiểm tra trước khi chấm. |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa có kế hoạch tuân thủ được dẫn trong repo này. | Việc 2 lập ma trận rủi ro, kiểm quyền dùng nguồn, thông báo AI, quyền gỡ và phạm vi lưu dữ liệu trước pilot; rà soát lại trước khi tăng tự động hóa. |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có bảng theo dõi trong repo này. | Dùng lịch rà soát ở `4-ra-soat.md`; QA tổng hợp dữ liệu phiên ẩn danh theo tuần/mốc, PO quyết định theo các ngưỡng đã nêu. |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số nhiệm vụ nghe tin có ích trên mỗi 100 nhiệm vụ bắt đầu trong tuần. Một nhiệm vụ có ích khi người thử chọn đúng bài, nghe được nội dung đầu tiên trong 60 giây từ lúc mở danh sách thử và trả lời đúng dữ kiện đã định trước trong bài gốc. Báo cáo cả tử số/mẫu số; đây là định nghĩa đo, chưa phải kết quả hiện tại.
- Chỉ số đầu vào 1: Tỷ lệ bản nháp giữ đúng dữ kiện trọng yếu và dẫn đúng bài nguồn trên bộ đề khóa, theo phiên bản phát hành.
- Chỉ số đầu vào 2: Tỷ lệ lần phát có âm thanh đầu tiên trong vòng 10 giây kể từ thao tác Nghe, tổng hợp theo tuần.
- Chỉ số đầu vào 3: Tỷ lệ bản nháp có liên kết nguồn, phiên bản mô hình và trạng thái duyệt được ghi nhận trước khi phát, tổng hợp theo tuần.

> **Giới hạn nguồn:** Tên hai tài liệu NEXORA và số liệu liên quan được lấy từ repo của thành viên nhóm; tài liệu không nằm trong repo này nên chưa được kiểm chứng độc lập tại đây. Các mục tiêu, ngưỡng và kế hoạch ở dưới là đề xuất, không phải kết quả đo.
