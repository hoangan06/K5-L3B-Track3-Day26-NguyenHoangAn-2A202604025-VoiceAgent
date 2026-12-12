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

Transport là SmallWebRTC (P2P, trình duyệt tại `localhost:7860/client`). Silero VAD cùng model Smart Turn v3
của Pipecat quyết định khi nào người dùng nói xong. STT `gpt-4o-transcribe` nhận dạng theo từng đoạn (không
streaming). LLM `gpt-4.1-mini` gọi tool `search_knowledge` để tìm trong `knowledge/faq.md` rồi viết câu trả lời
ngắn; TTS `gpt-realtime-2.1-mini` đọc thành giọng. Mỗi lượt người dùng và bot được ghi vào
`logs/transcript-<session>.jsonl` (có cờ `interrupted`, `greeting`); log terminal có TTFB từng service.

Domain: **hỏi đáp quy định bảo hiểm y tế (BHYT) nhà nước khi đi khám chữa bệnh**, theo quy định hiện hành tháng
12/2026. Người dùng mục tiêu: người bệnh có thẻ BHYT và người nhà, nhiều người lớn tuổi, hỏi trước khi đi khám.
Phạm vi trả lời: mức hưởng theo đối tượng, ngưỡng chi phí thấp, giấy tờ khi đi khám, giá trị thẻ, đổi nơi đăng
ký ban đầu, mức hưởng khi tự đi khám theo cấp cơ sở, cấp cứu, giấy chuyển tuyến, phiếu hẹn khám lại, khám khi
tạm trú nơi khác, quyền lợi 5 năm liên tục, khám theo yêu cầu, chi phí không được trả, thanh toán trực tiếp.
Ngoài phạm vi: giá dịch vụ của từng bệnh viện, mức đóng BHYT, tính tiền cho một ca cụ thể, bảo hiểm thương mại.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | `AGENT_LANGUAGE=vi` | CP4: `gpt-4o-mini-transcribe` nhanh hơn 0.44 s nhưng nghe sai cụm hành chính nhiều hơn (3/5 so với 4/5 câu đúng ở lần đầu); mọi lỗi làm sai câu trả lời đều đến từ STT nên ưu tiên độ chính xác |
| LLM | OpenAI `gpt-4.1-mini` | `LLM_TEMPERATURE=0.3`, `LLM_MAX_TOKENS=300` | Gọi tool ổn định, tiếng Việt tốt; `gpt-4.1-nano` đã bị OpenAI ngừng (lỗi 404). `max_tokens=150` không đổi latency hay chất lượng vì câu trả lời chỉ khoảng 60–80 token, nên giữ 300 |
| TTS | OpenAI `gpt-realtime-2.1-mini` | `TTS_VOICE=marin`, `TTS_SPEED=1.0`, `TTS_INSTRUCTIONS` đọc tiếng Việt giọng ấm | Mặc định của starter; TTFB trung bình 0.4–0.5 s, không phải khâu chậm; số tiền trong KB viết sẵn dạng đọc được ("379 nghìn 500 đồng") |
| VAD / turn-taking | Silero VAD + Smart Turn v3 | `VAD_STOP_SECS=0.6`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | CP4: phiên VAD 0.6 không bị tách lượt ở câu ngập ngừng, ba phiên VAD 0.2 bị 3 lần; người dùng mục tiêu lớn tuổi hay ngập ngừng |
| Knowledge base | 21 mục, tóm tắt từ Luật BHYT hợp nhất 2026, NĐ 188/2025, NĐ 161/2026, CV 2275/BHXH-CSYT, TT 01/2025/TT-BYT, NQ 261/2025/QH15 | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Retrieval offline 93% (14/15). Top 3 cứu được câu STT nghe sai (câu 11 CP5). Ngưỡng 0.3–0.35 làm 2 câu trong phạm vi bị từ chối |

## 3. Grounding và an toàn

System prompt (`src/voice_agent/prompts.py`) bắt buộc: trả lời bằng tiếng Việt, không markdown, tối đa 3 câu
ngắn; với mọi câu hỏi kiến thức phải gọi `search_knowledge` trước và chỉ dùng thông tin tool trả về; chào hỏi,
cảm ơn thì không cần tool; câu mơ hồ thì hỏi lại một câu ngắn. Persona (`AGENT_PERSONA`) thêm: nói dễ hiểu với
người lớn tuổi, đọc số tiền rõ và nhắc rằng mức hưởng thực tế do cơ sở khám xác định theo thẻ. Kiến thức chỉ nằm
trong `knowledge/faq.md`, không đưa vào persona.

Tool `search_knowledge` (`src/voice_agent/tools.py`) trả `found=false` và danh sách rỗng khi không mục nào đạt
`KB_MIN_SCORE`, nên LLM không có dữ liệu để bịa; prompt yêu cầu khi đó nói "Xin lỗi, mình chưa có thông tin này
trong tài liệu" rồi gợi ý chủ đề khác. Kết quả CP5: 3/3 câu ngoài phạm vi bị từ chối, kể cả câu retrieval khớp
nhầm (found=true, điểm 0.33) vì LLM nhận ra nội dung không liên quan.

Giới hạn còn lại (xem `docs/EVALUATION.md` mục 4): LLM có lúc diễn giải sai hoặc rút gọn mất điều kiện (1 câu sai,
1 câu đúng một phần trên 12 câu), và có lượt không gọi tool. Đây là thông tin chung về quy định, không thay cho
xác nhận của cơ sở khám.

Log: transcript chỉ ghi văn bản câu hỏi và câu trả lời, không ghi âm thanh; file `.wav`, `.mp3` và thư mục
`logs/` nằm trong `.gitignore`. Câu hỏi thử nghiệm không chứa số thẻ BHYT, số căn cước hay họ tên người thật;
`EVALUATION.md` chỉ đưa trích đoạn. API key chỉ ở `.env`; `voice-agent check` in key ở dạng che (`sk-p…xxxx`).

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
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có — CP5 câu 4, 14, 15 đều từ chối; CP1 câu giá vàng |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Có — CP1 STT nghe "STT" thành "STP", bot hỏi "STP hay STT?"; CP4 bot xin nói rõ "sấy chuyên tuynh". Chưa đạt hẳn: đôi khi bot từ chối thay vì hỏi lại |
| Người dùng ngắt lời | Bot dừng phát ngay, hủy phần TTS đang sinh và trả lời câu mới | Có — CP5 câu 2→3 (transcript `interrupted: true`, log `Bot stopped speaking` cùng lúc người dùng bắt đầu nói); CP1 có 10 lần ngắt lời |
| Provider lỗi 401/429/timeout | Báo người dùng một câu ngắn "hệ thống đang lỗi, vui lòng thử lại" và ghi log | Có, **chưa đạt** — CP4 với `gpt-4.1-nano` lỗi 404: Pipecat báo LLM "can no longer do its job", bot im lặng hoàn toàn, người dùng không được báo. Cần xử lý sự kiện lỗi của pipeline để phát câu thông báo cố định |
| Người dùng im lặng lâu | Sau N giây hỏi "Bạn còn câu hỏi nào không?", lần hai thì chào và kết thúc | Chưa — starter không có xử lý; bot chờ vô thời hạn. Chưa làm bài nâng cao D |

## 6. Reproducibility

- Python 3.11.18 (venv tạo từ conda env `py311`), `pipecat-ai` 1.18.0, `openai` 3.68.0, `onnxruntime` 1.32.0.
- Model: STT `gpt-4o-transcribe`, LLM `gpt-4.1-mini`, TTS `gpt-realtime-2.1-mini` (giọng `marin`), Silero VAD +
  Smart Turn v3.2 chạy CPU.
- Chạy: `pip install -e ".[dev]"`, `cp .env.example .env` rồi điền key và các giá trị ở mục 2, sau đó
  `voice-agent run 2>&1 | tee logs/<ten>.log`; các cấu hình CP4 đặt biến ngay trên dòng lệnh, ví dụ
  `VAD_STOP_SECS=0.6 voice-agent run`.
- Môi trường đo: laptop Windows chạy WSL2, trình duyệt trên Windows, tai nghe có micro, mạng internet gia
  đình gọi API OpenAI; đo ngày 12/12/2026.
- Latency tính từ log Pipecat bằng một script đọc mốc `EndOfTurnState.COMPLETE` và `Bot started speaking` (cách
  tính ở mục 4). Số liệu phụ thuộc mạng và tải API tại thời điểm đo; lượt đầu mỗi phiên thường chậm nhất.
