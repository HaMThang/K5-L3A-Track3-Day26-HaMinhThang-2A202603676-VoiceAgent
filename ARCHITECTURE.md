# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` kiểm tra các chỗ chưa hoàn thành.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

Domain: tra cứu thông tin đào tạo và thủ tục sinh viên UTEHY, hướng tới sinh viên và tân sinh viên. Agent trả lời các chủ đề có trong `knowledge/faq.md`, như lịch học, đăng ký học phần, nhập học và hỗ trợ học phí. Transcript được ghi tại `logs/transcript-<session>.jsonl`.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | Ngôn ngữ cấu hình; transcript theo lượt | Chuyển lời nói thành văn bản cho tra cứu. |
| LLM | OpenAI `gpt-4.1-mini` | temperature 0.3; tối đa 300 token | Hỗ trợ gọi tool và tạo câu trả lời ngắn. |
| TTS | OpenAI `gpt-realtime-2.1-mini` | Giọng `marin`, tốc độ 1.0 | Đọc câu trả lời thành tiếng. |
| VAD / turn-taking | Silero VAD, Pipecat | stop 0.6 s; confidence 0.7; cho phép ngắt lời | Mốc 0.6 được người dùng đánh giá cân bằng trong thử nghiệm định tính. |
| Knowledge base | 15 mục trong `knowledge/faq.md` | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Tra cứu nội dung cục bộ; các mục liên kết đến cổng đào tạo và thông tin do nhóm biên soạn. |

Đây là cấu hình `.env` hiện tại; các transcript không lưu cấu hình nên không xác nhận được cấu hình của từng phiên cũ.

## 3. Grounding và an toàn

System prompt yêu cầu trả lời bằng ngôn ngữ cấu hình, tối đa ba câu ngắn, gọi `search_knowledge` trước mọi câu hỏi kiến thức và chỉ dùng kết quả tool. Khi `found=false`, agent xin lỗi vì không có thông tin và gợi ý chủ đề khác; lời chào và tạm biệt không cần tool. Câu mơ hồ cần được hỏi lại. Đây là ràng buộc bằng prompt, không bảo đảm tuyệt đối: transcript cho thấy vẫn có câu trả lời thêm thông tin ngoài FAQ. Transcript ghi nội dung hội thoại, thời gian, vai trò và trạng thái ngắt; không ghi âm thanh hay API key. Log tool còn ghi câu truy vấn, vì vậy nội dung người dùng vẫn có thể xuất hiện trong log.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | `VAD_STOP_SECS=0.2` (baseline) | Chưa đo | Chưa đếm | Chưa thống kê | Phản hồi nhanh nhưng người dùng ghi nhận nhiều câu bị nghe sai. |
| 1 | `VAD_STOP_SECS=0.6` | Chưa đo | Chưa đếm | Chưa thống kê | Người dùng đánh giá cân bằng và phù hợp nhất trong ba mốc đã thử. |
| 2 | `VAD_STOP_SECS=1.0` | Chưa đo | Chưa đếm | Chưa thống kê | Người dùng đánh giá thời gian chờ quá lâu. |

Kết luận tạm thời: chọn `VAD_STOP_SECS=0.6`. Theo quan sát định tính của người dùng, mốc này cân bằng hơn giữa phản hồi nhanh và việc nhận đúng câu nói; 0.2 nhanh nhưng nghe sai nhiều, còn 1.0 chờ lâu. Chưa có số đo latency trung bình, số lần bị cắt lời hoặc số câu đúng trên tổng số câu, nên cần ghi bổ sung các số liệu này sau khi hỏi cùng ít nhất 5 câu cho mỗi cấu hình.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có ví dụ từ chối câu số cơ sở (`9f5b4e86`); chưa thử ba câu ngoài phạm vi trong bộ eval. |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Có hỏi lại trong `9c93c2ba`, nhưng cũng có lúc trả lời khi transcript khó hiểu. |
| Người dùng ngắt lời | Dừng phát để nghe lượt mới khi cho phép ngắt lời | Có lượt `interrupted=true`, ví dụ `fb6857f7`; transcript không chứng minh độ trễ dừng âm thanh. |
| Provider lỗi 401/429/timeout | Báo lỗi phù hợp và cho phép thử lại | Chưa có bằng chứng kiểm tra trong transcript; chưa xác nhận xử lý riêng trong pipeline. |
| Người dùng im lặng lâu | Chờ hoặc nhắc ngắn tùy chính sách | Chưa có bằng chứng kiểm tra; chưa thấy chính sách timeout riêng trong pipeline. |

## 6. Reproducibility

Môi trường hiện tại: Python 3.12.10, `pipecat-ai` 1.18.0; model và tham số tại mục 2. Chạy `voice-agent run`, mở `http://localhost:7860/client`; đánh giá retrieval bằng `voice-agent eval`. Transcript không lưu cấu hình phiên, thông số phần cứng/mạng hay thời điểm âm thanh đầu tiên, nên chưa tái lập được phép đo latency cho các phiên đã ghi.
