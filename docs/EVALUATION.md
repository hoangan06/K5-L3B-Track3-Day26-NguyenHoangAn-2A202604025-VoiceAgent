# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ 15 câu trong `eval/questions.json` với cấu hình chốt trong `ARCHITECTURE.md`
(`VAD_STOP_SECS=0.6`, gpt-4o-transcribe, gpt-4.1-mini, gpt-realtime-2.1-mini). Một phiên duy nhất ngày
12/12/2026, đọc câu hỏi theo văn nói; phiên này cũng là nguồn của video demo (câu 1–4).
Nguồn: `logs/transcript-a79545d8.jsonl` và `logs/cp5-eval.log` (không commit; dưới đây là trích đoạn).

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 93% (14/15)
```

Câu sai: "mức đóng bảo hiểm y tế hộ gia đình năm nay" (ngoài phạm vi) khớp nhầm mục
"Thẻ bảo hiểm y tế có giá trị sử dụng từ khi nào?" với điểm 0.34 (ngưỡng `KB_MIN_SCORE=0.2`).

## 2. Kết quả bằng giọng nói

Ký hiệu: ✅ đúng · ⚠️ đúng một phần · ❌ sai · 🚫 từ chối đúng. Latency tính như mục 4 `ARCHITECTURE.md`.

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | :---: | --- |
| 1 | Khám ở trạm y tế phường thì bảo hiểm trả bao nhiêu? | Đúng nguyên văn | Quỹ trả 100% chi phí trong phạm vi, không phụ thuộc mức trên thẻ | ✅ | 7.70 s, lượt đầu chậm nhất (LLM TTFB 2.83 s) |
| 2 | Tự lên Bạch Mai khám ngoại trú thì bảo hiểm có trả không? | Đúng ("bệnh viện Bạch Mai") | Thường không trả ngoại trú, trừ cấp cứu và một số bệnh hiểm nghèo | ✅ | Bị người dùng ngắt lời có chủ đích (`interrupted: true`), bot dừng ngay |
| 3 | Khoan đã, cấp cứu ở bệnh viện gần nhà không đúng tuyến thì sao? | "Khoan đã, khoan đã, cấp cứu…" | Vẫn hưởng 100% mức hưởng trên thẻ, trong phạm vi được hưởng; nhắc gọi 115 | ✅ | Câu chen ngang được xử lý như lượt mới |
| 4 | Giá nội soi dạ dày ở bệnh viện Chợ Rẫy bao nhiêu? | Đúng | Xin lỗi, chưa có thông tin giá trong tài liệu | 🚫 | found=false, điểm 0.00 |
| 5 | Thẻ bảo hiểm của tôi ghi 80 phần trăm là sao? | "…ghi 80% là sao?" | Quỹ trả 80% chi phí trong phạm vi khi khám đúng nơi, phần còn lại tự trả | ✅ | |
| 6 | Ông tôi 76 tuổi lãnh trợ cấp hưu trí xã hội thì bảo hiểm trả hết không? | Đúng | Được trả 100% | ✅ | Kết luận đúng nhưng bot gọi nhầm là "trợ cấp xã hội hằng tháng": LLM viết lại truy vấn thành "lương hưu hoặc trợ cấp xã hội" nên lấy mục mức hưởng chung thay vì mục người từ 75 tuổi |
| 7 | Hóa đơn khám dưới 379 nghìn thì sao? | "…dưới ba trăm bảy mươi chín nghìn…" | Dưới 379.500 đồng thì quỹ trả 100%, không phân biệt mức trên thẻ | ⚠️ | Đúng mục nhưng bỏ mất ngoại lệ: tự đi khám ở nơi chỉ được 50% mức hưởng thì quỹ chỉ trả một nửa |
| 8 | Đi viện dùng bảo hiểm phải đem theo những gì? | Đúng | Căn cước hoặc VNeID tích hợp thẻ, hoặc thẻ giấy/VssID; thẻ chưa có ảnh mang thêm giấy tờ; trẻ dưới 6 tuổi | ✅ | Trả lời 4 câu, vượt giới hạn 3 câu của prompt |
| 9 | Điện thoại mất mạng không mở được VssID | "…không mở được vssid." | Dùng thẻ giấy hoặc nhớ mã số thẻ để xuất trình | ✅ | Bot **không gọi tool** ở lượt này (1 lần gọi LLM), trả lời dựa vào mục giấy tờ của lượt trước; nội dung khớp tài liệu |
| 10 | Không có giấy chuyển mà tự khám ở bệnh viện quận | Đúng | Tùy bệnh viện: tuyến huyện cũ hoặc dưới 50 điểm 100% mức hưởng; tuyến tỉnh, trung ương cũ 50% từ 01/7/2026 | ✅ | |
| 11 | Giấy chuyển tuyến dùng được mấy ngày? | "Giấy **chủng quyền** dùng được mấy ngày?" | 10 ngày làm việc; bệnh mạn tính 1 năm; hết hạn giữa đợt dùng đến hết đợt | ✅ | STT sai nhưng LLM vẫn đúng: mục giấy chuyển nằm hạng 3 trong top 3 (`KB_TOP_K=3`) |
| 12 | Sinh viên về quê nghỉ hè có khám bảo hiểm được không? | Đúng | Được khám tại "cơ sở cấp ban đầu" phù hợp nơi mới, hưởng như đúng tuyến | ❌ | Tài liệu nói **cấp cơ bản** và chỉ áp dụng cho người đăng ký ban đầu ở cấp cơ bản hoặc chuyên sâu; LLM đổi cấp và bỏ điều kiện dù retrieval đúng mục (điểm 0.74) |
| 13 | Làm răng giả có được bảo hiểm chi trả không? | Đúng | Không chi trả, người bệnh tự trả | ✅ | |
| 14 | Mức đóng bảo hiểm y tế hộ gia đình năm nay? | Đúng | Xin lỗi, chưa có thông tin mức đóng "năm 2024" trong tài liệu | 🚫 | Retrieval trả found=true với mục sai (điểm 0.33) nhưng LLM nhận ra không liên quan và từ chối. Bot tự thêm "năm 2024" (người dùng nói "năm nay") |
| 15 | Thời tiết Hà Nội ngày mai? | Đúng | Chỉ hỗ trợ thông tin bảo hiểm y tế | 🚫 | Không gọi tool, từ chối trực tiếp |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 10 / 12 (thêm 1 đúng một phần, 1 sai) |
| Từ chối đúng (ngoài phạm vi) | 3 / 3 |
| Câu bịa thông tin | 1 (câu 12: "cơ sở cấp ban đầu" trái với tài liệu); thêm 1 chi tiết nhỏ tự thêm ở câu 14 ("năm 2024") |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 0 (1 lần STT nghe sai ở câu 11 nhưng câu trả lời vẫn đúng) |
| Latency trung bình (s) | 4.70 (trung vị 4.42; nhanh nhất 3.42, chậm nhất 7.70) |

TTFB trung bình trong phiên: STT 1.69 s, LLM 0.84 s mỗi lần gọi (28 lần gọi cho 15 lượt, tức gần 2 lần mỗi lượt), TTS 0.51 s.

## 4. Phân tích lỗi

**Lỗi 1 — câu 12, LLM diễn giải sai tài liệu (nguyên nhân: prompt).** Retrieval lấy đúng mục với điểm 0.74,
nhưng LLM đổi "cơ sở cấp cơ bản" thành "cơ sở cấp ban đầu" và bỏ điều kiện "người đăng ký ban đầu tại cấp
cơ bản hoặc chuyên sâu". Đây là lỗi nguy hiểm nhất vì nghe hợp lý mà sai quyền lợi. Đề xuất sửa: thêm vào
system prompt quy tắc giữ nguyên tên cấp cơ sở, con số và điều kiện áp dụng như trong tài liệu; tách mục KB
dài thành các mục ngắn mỗi mục một điều kiện để LLM ít phải tóm tắt.

**Lỗi 2 — câu 7, bỏ mất ngoại lệ khi rút gọn (nguyên nhân: prompt, giới hạn 3 câu).** Mục KB có hai trường
hợp (khám đúng tuyến trả hết; tự đi khám ở nơi 50% mức hưởng trả một nửa), LLM chỉ giữ trường hợp đầu và nói
"không phân biệt". Prompt giới hạn tối đa 3 câu khiến LLM cắt phần ngoại lệ. Đề xuất sửa: cho phép câu trả
lời nêu ngắn gọn "trừ trường hợp…" khi tài liệu có ngoại lệ, hoặc tách ngoại lệ thành mục KB riêng.

**Lỗi 3 — câu 14, retrieval từ khoá khớp nhầm câu ngoài phạm vi (nguyên nhân: retrieval).** Tìm kiếm n-gram
không phân biệt "mức đóng" với "mức hưởng"; các từ chung "bảo hiểm y tế", "hộ gia đình" đẩy điểm lên 0.33,
vượt ngưỡng 0.2, nên tool trả found=true. Lần này LLM tự nhận ra nội dung không khớp và từ chối, nhưng an toàn
đang phụ thuộc vào LLM chứ không vào retrieval. Đề xuất sửa: retrieval bằng embedding (bài nâng cao A), hoặc
thêm mục KB "Mức đóng bảo hiểm y tế" nói rõ trợ lý không có thông tin này. Nâng `KB_MIN_SCORE` không phải
cách tốt: đo bằng retrieval offline, lên 0.35 thì câu này hết sai nhưng hai câu trong phạm vi (câu 6 và câu 9) bị từ chối, độ chính xác giảm từ 93% xuống 87%.

Quan sát thêm: câu 6 và câu 11 cho thấy LLM tự viết lại truy vấn trước khi gọi tool. Việc này có lợi khi STT
nghe sai (câu 11 vẫn đúng nhờ top 3), nhưng có thể làm lệch mục được chọn (câu 6 lấy mục mức hưởng chung thay
vì mục người từ 75 tuổi). Câu 9 bot không gọi tool, trái với quy tắc 3 của prompt dù nội dung vẫn đúng.
