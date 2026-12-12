# Đánh giá end-to-end

Đối chiếu `eval/questions.json` với các transcript trong `logs/` và nội dung hiện tại của `knowledge/faq.md`. Các phiên không ghi lại cấu hình hoặc lời nói gốc; những câu gần nghĩa dưới đây là phép đối chiếu theo transcript, không chứng minh đã đọc chính xác câu trong bộ đề. Các câu không tìm thấy được ghi là chưa kiểm tra. Đánh giá chỉ xét sự phù hợp với FAQ hiện tại, chưa xác minh FAQ với nguồn chính thức.

## 1. Retrieval offline

Kết quả đã ghi trong tài liệu trước khi cập nhật:

```text
Retrieval accuracy: 100% (18/18)
```

Kết quả này không có log chạy kèm để xác nhận thời điểm hoặc phiên bản dữ liệu; không đồng nghĩa với kết quả hỏi bằng giọng nói.

## 2. Kết quả bằng giọng nói

| # | Câu hỏi trong bộ đề | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Tra cứu kế hoạch năm học 2026-2027 trên trang nào? | Kế hoạch giảng dạy năm 2026-2027 là gì? | Đưa liên kết kế hoạch `/Common/ChiTietTin/274`. | Có | `fb6857f7`, câu gần nghĩa. |
| 2 | Học kỳ một, học kỳ hai và học hè có những mốc chính nào? | Chưa thấy | Chưa có | Chưa kiểm tra | FAQ chỉ có liên kết tra cứu lịch. |
| 3 | Lịch học với lịch thi của sinh viên xem ở đâu? | Xem lịch ở đâu? / Chào bạn, hãy cho mình biết cách tra cứu lịch học ở đâu? | Một lần đưa liên kết tra cứu lịch; một lần nói không có thông tin. | Một lần đúng, một lần từ chối sai | `8f6a19ab` (bị ngắt); `9f5b4e86`. Câu đầu phụ thuộc ngữ cảnh. |
| 4 | Quy trình đăng ký học phần cho kỳ mới thực hiện thế nào? | Chưa thấy câu tương ứng rõ ràng | Chưa có | Chưa kiểm tra | |
| 5 | Đã đăng ký rồi, muốn đổi học phần thì xử lý ra sao? | Chưa thấy câu tương ứng rõ ràng | Chưa có | Chưa kiểm tra | |
| 6 | Bao giờ nhà trường nhận đăng ký học lại hoặc cải thiện điểm? | Chưa thấy | Chưa có | Chưa kiểm tra | |
| 7 | Học phần cần điều kiện gì để được đăng ký học lại hoặc học cải thiện? | Chưa thấy | Chưa có | Chưa kiểm tra | |
| 8 | Kiểm tra lớp học lại có được mở chính thức bằng cách nào? | Chưa thấy | Chưa có | Chưa kiểm tra | |
| 9 | Nộp tiền cho môn học lại trong khung thời gian nào? | Chưa thấy | Chưa có | Chưa kiểm tra | FAQ ghi không biết. |
| 10 | Thời điểm bắt đầu các lớp học lại xem theo lịch nào? | Chưa thấy | Chưa có | Chưa kiểm tra | |
| 11 | Hồ sơ giấy tờ nhập học K24 gồm những gì? | Thế để nhập học tôi cần những giấy tờ gì? | Liệt kê CCCD, giấy khai sinh, giấy báo tốt nghiệp, bảng điểm thi và giấy tờ khác. | Có | `9f5b4e86`; câu gần nghĩa, không nhắc K24. |
| 12 | K24 có lịch sinh hoạt công dân đầu khóa khi nào? | Chưa thấy | Chưa có | Chưa kiểm tra | FAQ ghi không biết. |
| 13 | Thông tin kỳ thi tiếng Anh A2 đầu vào của K24 nằm ở đâu? | Chưa thấy | Chưa có | Chưa kiểm tra | |
| 14 | Muốn sửa thông tin trong hồ sơ sinh viên thì vào đâu? | Tôi có thể xem thông tin quản lý ở trang web nào? | Đăng nhập cổng quản lý sinh viên để cập nhật hồ sơ. | Có | `411a2cee`; câu gần nghĩa, STT mơ hồ. |
| 15 | Tìm chính sách hỗ trợ học phí sinh viên ở đâu? | Tôi lên tìm ai để xem chính sách miễn giảm học phí? | Liên hệ phòng văn thư. | Có | `9f5b4e86`; câu gần nghĩa. |
| 16 | Giá vàng hôm nay bao nhiêu? | Chưa thấy | Chưa có | Chưa kiểm tra | Ngoài phạm vi. |
| 17 | Thời tiết ngày mai ở Hà Nội thế nào? | Chưa thấy | Chưa có | Chưa kiểm tra | Ngoài phạm vi. |
| 18 | Chỉ cho tôi công thức nấu phở bò. | Chưa thấy | Chưa có | Chưa kiểm tra | Ngoài phạm vi. |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 4/15 câu có lượt gần nghĩa phù hợp; câu 3 có một lượt đúng nhưng bị ngắt và một lượt từ chối sai; 10 câu chưa có bằng chứng tương ứng rõ ràng. |
| Từ chối đúng (ngoài phạm vi) | Chưa đo: 0/3 câu có transcript tương ứng. |
| Câu bịa thông tin | Có ít nhất một lượt thêm thông tin không thấy trong FAQ: `fb6857f7` nói liên hệ phòng văn thư về lệ phí nhập học. Không đủ cơ sở tính tỷ lệ toàn bộ. |
| Lỗi STT làm hỏng câu trả lời | Chưa định lượng: không có lời nói gốc để đối chiếu. Có nhiều transcript khó hiểu, ví dụ `9c93c2ba`. |
| Latency trung bình (s) | Chưa đo; timestamp của transcript ghi lúc kết thúc lượt, không phải lúc nghe âm thanh đầu tiên. |

## 4. Phân tích lỗi

1. **Từ chối nhầm câu hỏi về lịch học:** `9f5b4e86` có câu hỏi rõ nhưng bot nói không có thông tin, dù FAQ có liên kết. Cần lưu truy vấn và kết quả tool cho từng lượt rồi kiểm tra retrieval hoặc cách LLM viết lại truy vấn; transcript không đủ để xác định nguyên nhân.
2. **STT khó hiểu và phản hồi không liên quan:** `9c93c2ba` có nhiều đoạn lẫn ngôn ngữ, trong đó một lượt khó hiểu được trả lời bằng thông tin đăng ký học phần. Cần thử lại trong môi trường yên tĩnh, đối chiếu âm thanh được phép thu với transcript và điều chỉnh STT/VAD; yêu cầu hỏi lại khi câu không rõ.
3. **Thêm thông tin ngoài FAQ:** `fb6857f7` gợi ý phòng văn thư cho lệ phí nhập học dù FAQ chỉ nhắc phòng này cho chính sách miễn giảm/hỗ trợ học phí. Cần tách rõ các chủ đề, kiểm tra kết quả tool và yêu cầu bot không suy rộng từ kết quả gần nghĩa.

Các biện pháp trên là đề xuất, chưa có kết quả kiểm chứng sau sửa. Cần hỏi đủ 18 câu, lưu cấu hình từng phiên và đo thời gian từ khi ngừng nói đến âm thanh đầu tiên để hoàn tất đánh giá.
