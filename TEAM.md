# Thông tin nhóm

Bài này **làm cá nhân**, không làm nhóm. Theo hướng dẫn của đề, bài cá nhân không bắt buộc điền file này; phần
dưới chỉ ghi để người chấm đối chiếu.

Tên nhóm: không có (làm cá nhân)
Lớp (L3A / L3B): L3B

## Thành viên

| STT | Họ tên | MSSV | Vai trò | Phần việc chính |
| --- | --- | --- | --- | --- |
| 1 | Nguyễn Hoàng Ân | 2A202604025 | Cá nhân | Toàn bộ CP1–CP5 |

## Phần cá nhân

## NguyenHoangAn-2A202604025

- Phần việc đã làm: chạy baseline (CP1); xây knowledge base quy định BHYT 21 mục và bộ eval 15 câu (CP2–CP3);
  thử 4 cấu hình tuning và chốt `VAD_STOP_SECS=0.6` (CP4); hỏi bằng giọng đủ 15 câu, quay video demo, viết
  tài liệu đánh giá (CP5).
- Commit / file chính: `knowledge/faq.md`, `eval/questions.json`, `ARCHITECTURE.md`, `docs/EVALUATION.md`,
  `report/README.md`.
- Điều học được: trong pipeline cascade này, phần lớn độ trễ nằm ở STT không streaming và hai lần gọi LLM nối
  tiếp, không nằm ở endpointing; lỗi làm sai câu trả lời chủ yếu đến từ STT và cách LLM rút gọn tài liệu, nên
  grounding không chỉ phụ thuộc retrieval mà còn phụ thuộc prompt.
