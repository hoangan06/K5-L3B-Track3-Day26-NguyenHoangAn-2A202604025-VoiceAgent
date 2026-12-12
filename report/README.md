# Báo cáo nộp bài

## Người nộp

- Họ tên và MSSV (hoặc tên nhóm): Nguyễn Hoàng Ân — 2A202604025 (làm cá nhân)
- Lớp (L3A / L3B): L3B
- Domain đã chọn: Hỏi đáp quy định bảo hiểm y tế (BHYT) khi đi khám chữa bệnh

## Video demo

Dài 1–2 phút, có đủ: một câu trả lời đúng, một câu ngoài phạm vi bị từ chối, một lần ngắt lời bot.
Đặt quyền *Bất kỳ ai có đường liên kết đều xem được*.

Link video: https://drive.google.com/file/d/1eJ0yEFaHP2S5salXND9iA2knoI54YXMW/view?usp=sharing

Nội dung video (trích từ phiên đánh giá CP5): câu 1 "Khám ở trạm y tế phường thì bảo hiểm trả bao nhiêu?"
được trả lời đúng; câu 2 về bệnh viện Bạch Mai bị ngắt lời bằng câu 3 "Khoan đã, cấp cứu ở bệnh viện gần nhà
không đúng tuyến thì sao?"; câu 4 "Giá nội soi dạ dày ở bệnh viện Chợ Rẫy bao nhiêu?" bị từ chối.

## Khai báo sử dụng AI

| Công cụ | Dùng cho phần nào |
| --- | --- |
| Claude (Anthropic) | Hố trợ soạn `knowledge/faq.md` từ văn bản pháp luật BHYT và hỗ trợ soạn bộ câu `eval/questions.json` (tôi đọc và xác nhận lại); thiết kế thí nghiệm CP4; viết script tính latency từ log; đọc log, transcript để tổng hợp số liệu và viết `ARCHITECTURE.md`, `docs/EVALUATION.md` |

Toàn bộ phiên hỏi bằng giọng nói (CP1, CP4, CP5) do tôi tự thực hiện. Mọi số latency, transcript và kết quả đánh
giá lấy từ log và transcript của các phiên đó, không do AI tạo ra.
