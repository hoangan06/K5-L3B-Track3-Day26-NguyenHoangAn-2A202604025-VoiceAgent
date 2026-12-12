# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

TODO: domain đã chọn, người dùng mục tiêu, phạm vi câu hỏi agent được trả lời.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | TODO | TODO | TODO |
| LLM | TODO | TODO | TODO |
| TTS | TODO | TODO | TODO |
| VAD / turn-taking | TODO | TODO | TODO |
| Knowledge base | TODO (số mục, nguồn) | `KB_TOP_K`, `KB_MIN_SCORE` | TODO |

## 3. Grounding và an toàn

TODO: system prompt bắt buộc điều gì; khi nào gọi tool; xử lý `found=false`; cách tránh
LLM trả lời ngoài tài liệu; thông tin nào không ghi vào log.

## 4. Thí nghiệm tuning

Đo ngày 12/12/2026, WSL2 trên laptop, mạng gia đình, tai nghe có micro. Mỗi cấu hình là một phiên
`voice-agent run` riêng, chỉ đổi **một** biến so với baseline (đặt trên dòng lệnh, `.env` giữ nguyên), hỏi
cùng 5 câu theo cùng nhịp, không ngắt lời bot:

1. "Thẻ bảo hiểm của tôi ghi 80 phần trăm là sao?"
2. "Ông tôi 76 tuổi… *(dừng khoảng 1 giây)* …lãnh trợ cấp hưu trí xã hội thì bảo hiểm trả hết không?" (thử cắt lời)
3. "Tự lên Bạch Mai khám ngoại trú thì bảo hiểm có trả không?"
4. "Giấy chuyển tuyến dùng được mấy ngày?"
5. "Giá vàng hôm nay bao nhiêu?" (ngoài phạm vi, phải từ chối)

Cách đo latency: đọc log Pipecat (DEBUG). Latency một lượt = `VAD_STOP_SECS` + khoảng từ lúc smart-turn
chốt `EndOfTurnState.COMPLETE` đến `Bot started speaking`; chưa gồm thời gian mạng phát audio về trình duyệt.
TTFB từng khâu lấy từ dòng `TTFB` của từng service. "Số lần bị cắt lời" = số lần hệ thống chốt lượt khi người
nói chưa xong (một câu bị tách thành hai lượt trong transcript). "Đúng / tổng" tính ở **lần hỏi đầu tiên** của
mỗi câu. Log: `logs/cp4-*.log` (không commit).

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`, KB BHYT) | 4.48 | 0 | 4/5 | TTFB TB: STT 1.50 s, LLM 0.97 s × 2 lần gọi/lượt, TTS 0.43 s. Câu 2 sai: STT nghe "Hoan trả cấp hưu trí. Sa hoi", LLM hiểu thành người hưởng lương hưu và trả lời 95% thay vì 100%. Câu chào bị ngắt bởi tiếng ồn, STT ảo giác "Olha" |
| 1 | `VAD_STOP_SECS=0.6` | 4.06 | 0 | 4/5 | Câu 2 không bị tách lượt và trả lời đúng 100%. Câu 4: STT nghe sai 3 lần liền ("Dây chuyền tuyển", "Giấy cử in túi"…), lần 4 mới đúng; bot từ chối hoặc hỏi lại chứ không bịa. Latency thấp hơn baseline dù chờ thêm 0.4 s: phần sau endpointing nhanh hơn 0.8 s do dao động của API |
| 2 | `LLM_MAX_TOKENS=150` | 4.82 | 1 | 5/5 | Câu trả lời dài TB 208 ký tự (baseline 226), không câu nào bị cắt cụt: prompt đã ép trả lời ngắn nên chưa chạm trần 150. Câu 2 bị tách làm hai lượt nhưng bot chưa kịp nói nên câu trả lời vẫn đúng |
| 3 | `STT_MODEL=gpt-4o-mini-transcribe` | 3.92 | 2 | 3/5 | STT TTFB giảm còn 1.06 s (−0.44 s), nhanh nhất. Nhưng nghe sai nặng hơn: "mắng chửi các hư trí xã hội" (bot từ chối câu 2), "xoay curein tuyn" (bot từ chối câu 4); cả hai phải hỏi lại. Câu 3 bot thêm "áp dụng từ năm 2025 trở đi", không có trong tài liệu |
| — | `LLM_MODEL=gpt-4.1-nano` (thử trước cấu hình 2) | — | — | 0/1 | OpenAI trả lỗi 404 "model has been deprecated"; Pipecat báo LLM "can no longer do its job", bot im lặng hoàn toàn, người dùng không nhận được thông báo lỗi. Log `logs/cp4-2-nano-loi404.log` |

Đối chiếu với dự đoán ghi trước khi chạy:

- VAD 0.6: dự đoán latency tăng khoảng 0.4 s. Đo được giảm 0.42 s. Với 5 câu, dao động của STT và LLM
  qua API (LLM TTFB từ 0.6 đến 1.9 s mỗi lần gọi) lớn hơn hiệu ứng 0.4 s của VAD, nên số liệu này **không đủ để
  kết luận** về latency của VAD. Về cắt lời, ba phiên chạy VAD 0.2 có tổng 3 lần tách lượt ở câu 2, phiên VAD 0.6
  không có lần nào; mẫu nhỏ nhưng cùng chiều với lý thuyết.
- `max_tokens` 150: dự đoán latency không đổi và có thể cắt cụt câu dài. Latency trong khoảng dao động; dự
  đoán cắt cụt **sai** vì câu trả lời thật chỉ khoảng 60–80 token.
- mini-transcribe: dự đoán STT nhanh hơn 0.1–0.3 s và nghe sai nhiều hơn. Đúng chiều, mức giảm thực tế 0.44 s;
  số câu đúng ở lần đầu giảm từ 4/5 xuống 3/5.

Kết luận cấu hình chốt và trade-off: chọn **cấu hình 1** — `VAD_STOP_SECS=0.6`, giữ `gpt-4o-transcribe`,
`gpt-4.1-mini`, `LLM_MAX_TOKENS=300`. Lý do: (1) lỗi làm sai câu trả lời trong cả bốn phiên đều bắt nguồn từ
STT, nên không đổi STT lấy 0.44 s mà mất độ chính xác với tên riêng và cụm từ hành chính; (2) người dùng mục
tiêu là người lớn tuổi, hay ngập ngừng, nên chấp nhận chờ thêm 0.4 s im lặng để giảm số lần bị chốt lượt sớm;
(3) `max_tokens` không ảnh hưởng latency lẫn chất lượng ở domain này nên giữ mặc định. Trade-off còn lại:
latency đo được khoảng 4 s, xa mục tiêu khoảng 1 s; khoảng 3 s trong đó nằm ở STT không streaming (khoảng 1.5 s) cộng hai
lần gọi LLM tuần tự (chọn tool rồi trả lời, khoảng 1.8 s), không phải ở endpointing. Muốn giảm tiếp cần STT
streaming (Deepgram) hoặc bỏ một lượt gọi LLM, nằm ngoài phạm vi tuning bằng `.env` với một OpenAI key.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | TODO |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | TODO |
| Người dùng ngắt lời | TODO | TODO |
| Provider lỗi 401/429/timeout | TODO | TODO |
| Người dùng im lặng lâu | TODO | TODO |

## 6. Reproducibility

TODO: phiên bản Python, `pipecat-ai`, model, lệnh chạy, phần cứng/mạng khi đo latency.
