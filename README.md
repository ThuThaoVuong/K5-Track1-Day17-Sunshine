# K5-Track1-Day17-TenNhom

Danh sách thành viên: xem [TEAM.md](TEAM.md).

---

## 1. Case đã chọn

**Case 5 — Ghi chú: Gom việc từ ghi chú**

Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để tìm câu có dạng việc cần làm, đoán hạn chót nếu có nhắc ngày giờ, gom thành danh sách xếp theo hạn và đặt nhắc cho từng mục.

---

## 2. Problem Hypothesis Brief (Chặng 1)

> Mọi nội dung ở phần này là **giả thuyết**, chưa phải fact về user.

### 2.1 Solution — gỡ solution khỏi hình thức cụ thể

**Solution directive (nguyên văn):**
"Mỗi tối, AI đọc các ghi chú mới trong ngày để: (1) tìm những câu có dạng việc cần làm, (2) đoán hạn chót nếu ghi chú có nhắc ngày giờ, (3) gom thành danh sách việc cần làm, xếp theo hạn, (4) đặt nhắc việc cho từng mục."

**Phần đang mô tả cách triển khai:** "mỗi tối" (thời điểm), "AI đọc" (công nghệ), "danh sách xếp theo hạn" (giao diện), "đặt nhắc việc" (tính năng).

**Capability trung tính:**
Giúp người dùng không để lọt những việc cần làm mà họ đã ghi vội, rải rác ở nhiều dạng và nhiều chỗ, để họ làm được việc đó đúng lúc.

> Cách triển khai được giao không phải cách duy nhất. Capability này cũng có thể đạt được bằng cách hỏi "nhắc lúc nào?" ngay khi ghi, hoặc bằng một thói quen xem lại cuối ngày (xem Solution Parking Lot).

### 2.2 Change — chuỗi thay đổi được kỳ vọng

Solution → **Việc rải rác được gom về một chỗ, có hạn** → **User thấy hoặc được nhắc đúng lúc, không phải tự nhớ và lục tìm** → **User làm việc đúng hạn** → Outcome: ít việc bị trễ hoặc bị sót, ít thời gian tìm lại

Các thay đổi được kỳ vọng:

1. **Biết:** user biết hôm nay hoặc ngày mai mình còn những việc gì, mà không phải mở lại từng ghi chú.
2. **Làm:** user mở danh sách hoặc phản hồi nhắc việc, rồi làm việc thay vì lục tìm hay chờ người khác hỏi.
3. **Kết quả:** việc được làm đúng hạn; user bớt lo "mình có quên gì không".

**Output và outcome:** danh sách và nhắc việc là *output* do team tạo ra. Việc được làm đúng hạn là *outcome* mà team chỉ ảnh hưởng được. Nếu user bỏ qua thông báo, không tin danh sách, hoặc ghi việc ở chỗ khác (Zalo, email) thì solution không tạo ra outcome.

### 2.3 Actor — các nhóm người liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| --- | --- | --- | --- |
| **Người ghi chú** (đi làm hoặc đi học, nhận việc từ nhiều kênh và ghi vội bằng điện thoại) | Ghi vội việc cần làm khi đang họp, di chuyển hoặc làm việc khác | Mất thời gian lục tìm, quên mất là có việc, làm trễ hạn, lo lắng | Đỡ phải tìm, làm đúng hạn, nhẹ đầu |
| **Người giao hoặc chờ việc** (sếp, đồng nghiệp, khách hàng, người thân) | Giao việc qua lời nói, chat, cuộc họp | Nhận kết quả trễ, phải nhắc lại, mất niềm tin | Gián tiếp: việc được làm đúng hạn, đỡ phải nhắc |
| **Team sản phẩm app ghi chú** | Muốn user dùng app thường xuyên | User bỏ app vì ghi chú thành "bãi rác" khó dùng | Retention, giá trị khác biệt của app |

**Actor nhóm chọn điều tra trước:** Người ghi chú.

**Vì sao:** đây là người vừa trực tiếp gặp pain vừa phải thay đổi hành vi để có outcome. Người giao việc chịu hậu quả nhưng không thấy được quá trình ghi và tìm lại, nên khó cho evidence về barrier. Họ là nhánh nên kiểm tra sau.

### 2.4 Situation & Job

Tình huống bắt đầu: **đang bận việc khác thì nhận được hoặc chợt nghĩ ra một việc phải làm sau**
→ User muốn: **giữ việc đó lại thật nhanh và làm đúng lúc**
→ Hiện tại họ: **gõ vội vài chữ, chụp ảnh, ghi âm hoặc tự nhắn tin cho mình**
→ Điểm bắt đầu vướng: **đến lúc cần làm thì không nhớ đã ghi ở đâu, hoặc quên mất là có việc đó**

**Mô tả Situation & Job:**
Khi đang bận việc khác mà nhận được hoặc nghĩ ra một việc phải làm sau, người ghi chú đang cố giữ việc đó lại để làm đúng lúc, bằng cách ghi vội (gõ chữ, chụp ảnh, ghi âm hoặc tự nhắn tin cho mình) ở chỗ nào tiện nhất lúc đó.

**JTBD Hypothesis:**
Khi tôi đang bận mà chợt có một việc phải làm sau, tôi muốn ghi lại thật nhanh và chắc chắn sẽ nhớ ra nó đúng lúc, để làm xong đúng hạn mà không phải lục tìm hay lo bị quên.

### 2.5 Pain — hai cách giải thích cạnh tranh

**Pain Hypothesis A (barrier ở bước tìm lại):**
Khi đến lúc cần làm một việc đã ghi vội, người ghi chú gặp khó khăn trong việc tìm lại nó, vì ghi chú nằm rải rác ở nhiều nơi và nhiều dạng (ảnh, ghi âm, tin nhắn tự gửi, note), không có cấu trúc và không gắn hạn. Hậu quả là mất thời gian lục tìm, làm trễ hoặc bỏ sót việc.

**Pain Hypothesis B (barrier ở bước được nhắc đúng lúc):**
Sau khi ghi vội một việc, người ghi chú gặp khó khăn trong việc nhớ ra nó đúng lúc, vì họ gần như không bao giờ xem lại ghi chú (ghi chú chỉ là chỗ "đổ" cho yên tâm) và không có gì nhắc họ. Hậu quả là chỉ nhớ ra khi đã muộn, thường là lúc người khác hỏi.

> Nếu A đúng, giá trị nằm ở việc **gom và truy xuất**. Nếu B đúng, giá trị nằm ở **thời điểm nhắc**, và bước gom có thể không cần thiết.

**Giả thuyết chọn điều tra trước:** A.

**Lý do:** tiêu chí tuyển ("đã ghi rồi phải tìm lại") bám trực tiếp vào A, và câu chuyện "lần gần nhất phải tìm lại" dễ kiểm chứng trong 15 phút. B vẫn được kiểm tra song song bằng Big 3 số 3.

### 2.6 Evidence Map

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
| --- | --- | --- |
| **Situation có thật** | Kể được một lần cụ thể trong 7 ngày qua, mở được ghi chú thật cho xem | Chỉ nói chung chung "thỉnh thoảng", không nhớ lần nào |
| **Pain có ý nghĩa** | Phải lục nhiều chỗ, mất vài phút trở lên, có cảm xúc rõ (bực, hoảng) | Tìm bằng search vài giây là ra, "cũng bình thường" |
| **Workaround tồn tại** | Có cách tự chế: tự nhắn Zalo, đặt báo thức, ghim tin, chụp màn hình, xem lại cuối ngày; đã thử app to-do rồi bỏ | Không làm gì, không thấy cần |
| **Consequence tồn tại** | Trễ hạn, mất tiền (trễ hoá đơn, phí phạt), bị sếp hoặc khách nhắc, phải làm lại | Không có hậu quả, việc không quan trọng |
| **Pattern có lặp** | Xảy ra nhiều lần mỗi tháng, kể được lần trước đó | Hiếm khi xảy ra, chỉ nhớ được một lần |

### 2.7 Chốt Problem Hypothesis và park solution

**Problem Hypothesis mang sang Chặng 2:**
Người đi làm hoặc đi học nhận việc từ nhiều kênh và ghi vội bằng điện thoại ở nhiều dạng (chữ, ảnh, ghi âm, tự nhắn tin). Đến lúc cần làm, họ phải lục tìm lại vì những ghi chú này nằm rải rác và không gắn với thời điểm cần hành động. Việc đó làm họ mất thời gian, và đôi khi trễ hoặc sót việc.

**Điều gì phải đúng để giả thuyết đứng vững:**
- Situation lặp lại nhiều lần mỗi tháng.
- Việc tìm lại tốn công đáng kể hoặc gây hậu quả thật.
- Workaround hiện tại chưa đủ: user vẫn phải lục tìm dù đã tự chế cách.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ:**
- User tìm lại rất dễ (search, ghim) → pain A yếu.
- Pain thật là quên không xem lại chứ không phải không tìm ra → chuyển sang B.
- Việc quan trọng nằm ở Zalo hoặc email chứ không ở ghi chú → phạm vi "ghi chú" sai.
- Không có hậu quả đáng kể → chỉ là bất tiện nhỏ.

**Solution Parking Lot:**

| # | Hướng giải quyết có thể có | AI / Không AI |
| --- | --- | --- |
| 1 | Mỗi tối tự gom việc từ ghi chú, đoán hạn và đặt nhắc (directive) | AI |
| 2 | Ngay khi ghi, hỏi "nhắc lúc nào?" với 1 chạm: hôm nay / mai / tuần này | Không AI |
| 3 | Thói quen xem lại 2 phút cuối ngày, có checklist hoặc widget nhắc | Không AI |
| 4 | Chuyển tin nhắn Zalo hoặc email thành việc cần làm | AI |
| 5 | Tìm kiếm được cả chữ trong ảnh và nội dung ghi âm | AI |
| 6 | Một "hộp việc" duy nhất trên màn hình khoá, mọi cách ghi đều đổ về đó | Không AI |

---

## 3. Conversation Guide — phiên bản cuối (Chặng 2, sửa sau Chặng 3)

> **Bản nháp trước phỏng vấn.** Sau Chặng 3, sửa trực tiếp ở đây và ghi lý do vào mục 3.8.

### 3.1 Big 3

| # | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
| --- | --- | --- | --- |
| 1 | Khi có việc cần làm, user thật sự ghi ở đâu, bằng cách nào, và lúc cần thì tìm lại ra sao | Lần gần nhất cụ thể: nơi ghi, dạng ghi, các bước tìm lại, thời gian tìm | Tìm bằng search vài giây là ra; hoặc việc nằm ở Zalo/email chứ không ở ghi chú |
| 2 | **(Câu đáng sợ)** Pain này có đủ lớn không: có hậu quả thật và có workaround tốn công không | Hậu quả cụ thể (trễ, mất tiền, bị nhắc); workaround đã bỏ công; số lần lặp trong tháng | Không có hậu quả, không có workaround → chỉ là bất tiện nhỏ, có thể bỏ case |
| 3 | Pain nằm ở bước **tìm lại** (A) hay bước **được nhắc đúng lúc** (B) | Điều gì khiến họ nhớ ra phải tìm; có lần quên hẳn đến khi người khác hỏi; có thói quen xem lại ghi chú không | Đa số chuyện là quên vì không xem lại → chuyển sang Pain B |

### 3.2 Tiêu chí tuyển người

Chúng tôi cần nói chuyện với người đã **ghi lại một việc cần làm (bằng ghi chú, ảnh chụp, ghi âm hoặc tự nhắn tin cho mình) rồi sau đó phải tìm lại nó** trong vòng **7** ngày gần đây.

**Recruitment check:**
"Trong tuần này, bạn có lần nào ghi vội một việc cần làm rồi sau đó phải mở lại hoặc tìm lại nó không? Lần đó bạn ghi bằng gì?"
→ Không kể được lần nào: báo giảng viên để đổi cặp.

### 3.3 Lời mở đầu

"Chào bạn, mình đang tìm hiểu cách mọi người ghi lại và theo dõi những việc cần làm hằng ngày. Không có câu trả lời đúng hay sai, mình chỉ muốn nghe chuyện thật đã xảy ra với bạn. Buổi nói chuyện khoảng 15 phút. Mình xin phép ghi âm để xem lại cho khỏi sót ý; bản ghi chỉ dùng cho bài học, không chia sẻ công khai. Bạn có đồng ý không?"

*(Chỉ bấm ghi âm sau khi họ đồng ý. Không nhắc tới app, AI hay tính năng.)*

### 3.4 Story opener

"Kể mình nghe về **lần gần nhất** bạn ghi vội một việc cần làm rồi sau đó phải tìm lại nó?"

### 3.5 Big 3 Questions

| # | Điều cần học | Câu hỏi sẽ dùng |
| --- | --- | --- |
| 1 | Ghi ở đâu, tìm lại thế nào | "Lúc đó bạn ghi ở đâu, bằng cách nào? Rồi khi cần, bạn đã tìm lại nó thế nào, từng bước bạn làm gì?" → "Mất bao lâu? Có tìm thấy không?" → "Bạn mở cho mình xem ghi chú đó được không?" |
| 2 | Hậu quả và workaround | "Lần đó việc có bị trễ hay ảnh hưởng tới ai không?" → "Lần gần nhất một việc bạn đã ghi bị trễ hoặc bị sót là khi nào? Chuyện gì xảy ra sau đó?" → "Hiện bạn đang làm gì để khỏi quên việc? Có cách nào bạn đã thử rồi bỏ không?" |
| 3 | Tìm lại hay được nhắc | "Lần đó điều gì khiến bạn nhớ ra là phải tìm lại?" → "Có lần nào bạn quên hẳn là mình đã ghi, đến khi người khác hỏi mới nhớ không? Kể mình nghe lần đó." → "Lần gần nhất bạn mở lại để xem các ghi chú cũ là khi nào?" |

### 3.6 Probe bank (chỉ dùng khi cần đào sâu)

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo hậu quả gì?"
- "Lần gần nhất trước đó là khi nào?"
- "Mất khoảng bao lâu?"
- "Bạn mở cho mình xem được không?"
- "Trong tháng này chuyện đó xảy ra mấy lần?"

### 3.7 Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence (ví dụ trong case này) |
| --- | --- | --- |
| Lời khen ("ý hay đó") | Deflect | "Cảm ơn bạn! Quay lại lần bạn tìm cái ghi chú đó, sau đó bạn làm gì?" |
| Câu chung chung hoặc hứa hẹn ("mình hay quên lắm", "chắc mình sẽ dùng") | Anchor | "Lần gần nhất bạn quên là khi nào? Kể mình nghe lần đó." |
| Ý tưởng hoặc feature request ("giá mà app tự nhắc") | Dig | "Nếu được nhắc thì bạn làm được gì? Hiện tại bạn đang xử lý chuyện đó thế nào?" |

### 3.8 Tự rà soát (Checkpoint 2)

- [x] Không câu nào nhắc tới AI, app gom việc hay nhắc việc tự động.
- [x] Không câu nào hỏi "bạn có muốn / có dùng không" hay "nếu có… thì…".
- [x] Story opener neo vào "lần gần nhất".
- [x] Ba câu hỏi chính nối trực tiếp với Big 3.
- [x] Big 3 số 2 và số 3 có thể làm giả thuyết A yếu đi.
- [ ] Interviewee đã qua recruitment check (kiểm tra khi ghép cặp).
- [ ] Mỗi thành viên biết mình phỏng vấn ai.

---

## 4. Insight Summary (Chặng 4)

### 1. Gom insight

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết của nhóm |
|---|---|---|---|
| Người phỏng vấn mã 2A202603772 | “Mình thường ghi lại để lát làm, nhưng sau đó bị cuốn vào việc khác rồi quên mất.” | Người dùng có xu hướng quên những công việc đã ghi do không thường xuyên xem lại ghi chú. | Ủng hộ giả thuyết B. |

### 2. Đối chiếu với giả thuyết

- **Hành vi nổi bật:** Người dùng ghi nhanh công việc nhưng ít xem lại, đôi khi quên việc đã ghi.
- **Giả thuyết:** B (quên xem lại và cần được nhắc nhở) có dấu hiệu được ủng hộ hơn A (khó tìm lại ghi chú). Tuy nhiên, chưa đủ bằng chứng để kết luận.
- **Điều bất ngờ:** Nhắc nhở quá nhiều có thể khiến người dùng bỏ qua thông báo.
- **Ẩn số còn lại:** Tần suất người dùng quên việc, mức độ ảnh hưởng và số lần nhắc nhở phù hợp.

### 3. Insight Summary

1. Người dùng thường ghi nhanh công việc nhưng dễ quên nếu không chủ động xem lại.  
   **Bằng chứng:** “Mình thường ghi lại để lát làm, nhưng sau đó bị cuốn vào việc khác rồi quên mất.”

   **Giả thuyết của nhóm:** Giả thuyết B có dấu hiệu phù hợp hơn qua phỏng vấn P01.

   **Ẩn số còn lại:** Cần kiểm tra thêm tần suất quên việc và cách nhắc nhở phù hợp.


## 5. Practice Reflection

> Mỗi thành viên tự viết, dựa trên lượt mình làm interviewer.

### Họ tên — Mã học viên

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   …
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu**
   …
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   …

### Vương Thu Thảo — 2A202603966

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?** Vấn đề có thể không nằm ở việc tìm lại ghi chú mà ở việc người dùng quên xem lại những việc đã ghi.

2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu** Câu hỏi về cách người dùng tìm lại ghi chú giúp mình hiểu hành vi thực tế. Tuy nhiên, mình chưa hỏi sâu về một lần gần nhất họ quên việc và hậu quả xảy ra.

3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?** Mình sẽ hỏi cụ thể về lần gần nhất người dùng quên một công việc đã ghi, hậu quả và cách họ xử lý.

---

## 6. AI Support Log

| AI / công cụ | Ai dùng | AI đã giúp gì | Điểm sai hoặc hời hợt | Nhóm đã tự sửa thế nào |
| --- | --- | --- | --- | --- |
| Claude | Cả nhóm | Soạn bản nháp Problem Hypothesis (Chặng 1) và Conversation Guide (Chặng 2) sau khi nhóm đã tự suy luận 15 phút | Bản interview guide đầu tiên AI đưa ra có phần **giới thiệu solution** và câu hỏi giả định tương lai ("sai bao nhiêu lần thì bạn tắt?"), vi phạm nguyên tắc không lộ solution | Bỏ toàn bộ phần giới thiệu ý tưởng; chỉ giữ câu hỏi về hành vi quá khứ |
| Claude | Cả nhóm | Gợi ý actor và pain | Actor ban đầu khá chung ("người đi làm bận rộn") | Thu hẹp thành người nhận việc từ nhiều kênh và ghi vội bằng điện thoại; (bổ sung thêm nếu phỏng vấn cho thấy actor khác) |
