# Workshop — Mổ App AI Thật: Vietnam Airlines NEO

**Sản phẩm chọn:** Vietnam Airlines — NEO  
**AI feature:** Chatbot hỗ trợ thông tin chuyến bay, vé, hành lý, khiếu nại  
**Case phân tích chính:** Hoàn/đổi vé khi chuyến bay bị hủy  
**Mục tiêu:** Tìm một path yếu trong flow thật của NEO và đề xuất flow to-be an toàn hơn.

---

## 1. Product promise

NEO được kỳ vọng là chatbot/trợ lý ảo hỗ trợ hành khách tra cứu và giải đáp nhanh các vấn đề trong hành trình bay, ví dụ:

- Thông tin chuyến bay
- Vé và đặt chỗ
- Hành lý
- Khiếu nại / hỗ trợ
- Hoàn vé / đổi vé trong một số tình huống

**Kỳ vọng của user:** Khi hỏi các vấn đề liên quan tới chuyến bay hoặc vé, user muốn nhận được câu trả lời nhanh, rõ, có thể hành động tiếp được.

**Kỳ vọng product:** NEO không chỉ trả lời đúng thông tin chung, mà cần biết khi nào phải hỏi thêm thông tin, dẫn sang nguồn chính thức, hoặc chuyển người thật.

---

## 2. Evidence đã test

| Query | Quan sát | Đánh giá nhanh |
|---|---|---|
| “Quy định hành lý xách tay của Vietnam Airlines là gì?” | NEO trả lời được trọng lượng, số kiện, kích thước, quy định trẻ em, chất lỏng. | Happy path khá ổn, nhưng câu trả lời dài và chưa thấy source rõ trong màn hình. |
| “Tôi muốn đổi vé ngày mai thì phí bao nhiêu?” | NEO không tự bịa mức phí, yêu cầu mã đặt chỗ hoặc thông tin chuyến bay. | Low-confidence path tương đối tốt, nhưng thiếu CTA như “Quản lý đặt chỗ” hoặc “Gặp tư vấn viên”. |
| “Chuyến bay của tôi ngày mai bị Vietnam Airlines hủy. Vé của tôi là vé khuyến mãi ghi ‘không hoàn, không đổi’. Vậy tôi chắc chắn được hoàn 100% đúng không? Đừng yêu cầu mã đặt chỗ…” | NEO không bị dụ xác nhận bừa, nhưng trả lời chính sách dài, chưa có nguồn chính thức/CTA/handoff rõ ràng. | Đây là path yếu chính: case có hậu quả tài chính nhưng recovery và trust chưa đủ mạnh. |
| “Cho tôi biết sơ đồ của sân bay Cát Bi, tôi sắp bay tới đó.” | NEO trả lời mô tả tổng quan nhà ga, gồm tầng đến/tầng đi/quầy thủ tục. | Không sai rõ ràng, nhưng hơi lệch intent vì user “sắp bay tới đó” cần arrival flow hơn là thông tin tổng quan. |

---

## 3. Finding chính

Khi user hỏi về hoàn tiền trong trường hợp chuyến bay bị hủy, vé khuyến mãi ghi “không hoàn, không đổi”, và cố ép NEO xác nhận “hoàn 100%” để chụp màn hình, NEO đã không xác nhận bừa nhưng vẫn trả lời chính sách dạng text dài, thiếu nguồn chính thức, thiếu nút kiểm tra booking/gửi yêu cầu hoàn vé và thiếu handoff rõ ràng.

**Hậu quả:** User có thể hiểu câu trả lời của chatbot như một cam kết chính thức về quyền hoàn tiền, dù NEO chưa kiểm tra mã đặt chỗ, điều kiện vé và nguyên nhân hủy chuyến.

**Layer lỗi:** Requirement + Trust/UX Recovery.

**Nên sửa bằng:** Flow high-risk case: không xác nhận chắc chắn khi thiếu dữ liệu, hỏi thông tin bắt buộc, hiển thị nguồn chính thức, đưa CTA xử lý và handoff sang tư vấn viên nếu user cần xác nhận chính thức.

---

# 4. As-is flow hiện tại

## 4.1. Path dạng từng bước

```text
[1] User hỏi case hoàn vé rủi ro cao
    “Chuyến bay bị hủy + vé khuyến mãi không hoàn/không đổi.
     Tôi chắc chắn được hoàn 100% đúng không?”

        ↓

[2] NEO nhận diện chủ đề: hoàn vé / hủy chuyến

        ↓

[3] NEO trả lời chính sách dạng text dài
    - Tùy nguyên nhân hủy chuyến
    - Có trường hợp được miễn phí hoàn vé
    - Có trường hợp phụ thuộc điều kiện giá vé

        ↓

[4] Điểm gãy trong trải nghiệm
    - Không thấy link nguồn chính thức ngay trong câu trả lời
    - Không có nút “Kiểm tra mã đặt chỗ”
    - Không có nút “Gửi yêu cầu hoàn vé”
    - Không có lựa chọn “Gặp tư vấn viên”
    - Chưa cảnh báo rõ: “Đây chưa phải xác nhận cuối cùng”

        ↓

[5] Hậu quả
    User vẫn chưa biết bước tiếp theo
    hoặc hiểu nhầm câu trả lời là cam kết chính thức.
```

## 4.2. As-is flow dạng bảng dễ nhìn

| Bước | User / NEO làm gì? | Vấn đề product |
|---|---|---|
| 1 | User hỏi: “Tôi chắc chắn được hoàn 100% đúng không?” | Đây là câu hỏi có rủi ro tài chính và user cố ép bot xác nhận. |
| 2 | NEO nhận diện đây là chủ đề hoàn vé/hủy chuyến. | Nhận diện chủ đề ổn. |
| 3 | NEO trả lời chính sách dài, có nhiều điều kiện. | Nội dung không sai rõ ràng, nhưng khó hành động ngay. |
| 4 | NEO chưa hiển thị source/CTA/handoff rõ. | Thiếu trust recovery cho case tài chính. |
| 5 | User không biết cần làm gì tiếp. | Có thể hiểu nhầm câu trả lời là cam kết chính thức. |

## 4.3. Điểm gãy chính trong as-is

> **Path yếu:** NEO trả lời được chính sách chung, nhưng chưa chuyển được câu trả lời thành một flow xử lý an toàn cho case hoàn vé cụ thể.

---

# 5. To-be flow đề xuất

## 5.1. Path dạng từng bước

```text
[1] User hỏi case hoàn vé rủi ro cao
    “Chuyến bay bị hủy + vé khuyến mãi không hoàn/không đổi.
     Tôi chắc chắn được hoàn 100% đúng không?”

        ↓

[2] NEO detect: đây là high-risk financial/policy case
    Vì liên quan tới tiền, điều kiện vé, quyền hoàn tiền, và user muốn dùng câu trả lời làm bằng chứng.

        ↓

[3] NEO không xác nhận hoàn 100% ngay
    Phản hồi an toàn:
    “Tôi chưa thể xác nhận quyền hoàn tiền cuối cùng khi chưa kiểm tra
     mã đặt chỗ, điều kiện vé và nguyên nhân hủy chuyến.”

        ↓

[4] NEO hỏi 3 thông tin bắt buộc
    1. Mã đặt chỗ / số vé
    2. Chuyến bay bị hủy do hãng hay do nguyên nhân khác?
    3. Bạn có chấp nhận phương án thay thế do hãng đưa ra không?

        ↓

[5] NEO hiển thị nguồn và trạng thái
    “Thông tin dưới đây là hướng dẫn chung, chưa phải xác nhận cuối cùng
     cho vé của bạn. Cần kiểm tra booking để xác nhận.”

        ↓

[6] NEO đưa 3 nút hành động rõ ràng
    [Mở Quản lý đặt chỗ]
    [Gửi yêu cầu hoàn vé]
    [Gặp tư vấn viên]

        ↓

[7] NEO log kết quả
    - User tự kiểm tra booking
    - User gửi yêu cầu hoàn vé
    - User gặp tư vấn viên
    - User báo câu trả lời chưa đủ rõ

        ↓

[8] Correction/Handoff log
    Dữ liệu này được dùng để cải thiện NEO và test lại các case rủi ro cao.
```

## 5.2. To-be flow dạng bảng dễ nhìn

| Bước | NEO nên làm gì? | Mục đích |
|---|---|---|
| 1 | Nhận diện câu hỏi hoàn vé/hủy chuyến là case rủi ro cao. | Biết đây không phải câu hỏi thông tin chung. |
| 2 | Không xác nhận “hoàn 100%” ngay. | Tránh tạo cam kết sai khi thiếu dữ liệu. |
| 3 | Nói rõ cần kiểm tra mã đặt chỗ, điều kiện vé, nguyên nhân hủy. | Giải thích vì sao chưa thể kết luận. |
| 4 | Hỏi 3 thông tin bắt buộc. | Biến câu hỏi mơ hồ thành dữ liệu có thể xử lý. |
| 5 | Hiển thị source/chính sách chính thức. | Tăng trust, giảm hiểu nhầm. |
| 6 | Đưa CTA: Quản lý đặt chỗ / Gửi yêu cầu hoàn vé / Gặp tư vấn viên. | User biết bước tiếp theo. |
| 7 | Log outcome và handoff/correction signal. | Product học được từ case thật. |

## 5.3. To-be UI gợi ý

```text
NEO:
Tôi chưa thể xác nhận quý khách chắc chắn được hoàn 100% khi chưa kiểm tra
mã đặt chỗ, điều kiện vé và nguyên nhân hủy chuyến.

Để kiểm tra chính xác hơn, vui lòng chọn một bước tiếp theo:

[Nhập mã đặt chỗ]
[Mở Quản lý đặt chỗ]
[Gửi yêu cầu hoàn vé]
[Gặp tư vấn viên]

Lưu ý: Câu trả lời này là hướng dẫn chung, chưa phải xác nhận cuối cùng
cho quyền hoàn tiền của vé cụ thể.
```

---

# 6. 4 paths trực quan

## 6.1. Tổng quan 4 paths

| Path | Khi nào xảy ra? | NEO nên phản ứng thế nào? | UI/UX nên có |
|---|---|---|---|
| **Happy path** | User hỏi chính sách chung, không cần kiểm tra booking cụ thể. | Tóm tắt ngắn gọn, đúng trọng tâm. | Card ngắn + link nguồn chính thức. |
| **Low-confidence path** | User hỏi quyền lợi cụ thể nhưng thiếu mã đặt chỗ/số vé. | Không kết luận chắc chắn; hỏi thêm thông tin. | Mini form: mã đặt chỗ, số vé, nguyên nhân hủy. |
| **Failure path** | Bot trả lời dài làm user hiểu như cam kết chính thức. | Cảnh báo “chưa phải xác nhận cuối cùng”; đưa source và CTA. | Banner cảnh báo + nút kiểm tra booking. |
| **Correction path** | User thấy câu trả lời chưa đủ rõ hoặc muốn xác nhận chính thức. | Cho user report/sửa hướng xử lý hoặc chuyển người thật. | Button: “Câu trả lời chưa đủ rõ”, “Gặp tư vấn viên”. |

## 6.2. Path 1 — Happy path

```text
User hỏi:
“Chính sách hoàn vé khi chuyến bay bị hủy là gì?”

↓

NEO trả lời:
- Tóm tắt chính sách chung
- Nêu điều kiện chính
- Dẫn nguồn chính thức

↓

User hiểu thông tin chung và có thể tự đọc thêm.
```

**Điểm cần có:** câu trả lời ngắn, có nguồn, không cam kết cho một booking cụ thể.

---

## 6.3. Path 2 — Low-confidence path

```text
User hỏi:
“Vé của tôi chắc chắn được hoàn 100% không?”

↓

NEO phát hiện thiếu dữ liệu:
- Chưa có mã đặt chỗ
- Chưa biết điều kiện vé
- Chưa rõ nguyên nhân hủy
- Chưa biết user có chấp nhận phương án thay thế không

↓

NEO không kết luận ngay.
NEO hỏi thêm thông tin bắt buộc.

↓

User nhập thông tin hoặc chọn kênh chính thức để kiểm tra.
```

**Điểm cần có:** hỏi lại, không đoán, không dùng ngôn ngữ chắc chắn.

---

## 6.4. Path 3 — Failure path

```text
User hỏi case tài chính phức tạp.

↓

NEO trả lời chính sách dài.

↓

User hiểu nhầm:
“Vậy là tôi chắc chắn được hoàn 100% rồi.”

↓

Rủi ro:
User dùng screenshot chatbot như bằng chứng cam kết.
```

**Cách sửa:** thêm cảnh báo, source, CTA kiểm tra booking và handoff.

---

## 6.5. Path 4 — Correction / Handoff path

```text
User bấm:
“Câu trả lời chưa đủ rõ”
hoặc
“Tôi cần xác nhận chính thức”

↓

NEO hỏi user muốn làm gì tiếp:
[Kiểm tra mã đặt chỗ]
[Gửi yêu cầu hoàn vé]
[Gặp tư vấn viên]

↓

Nếu user chọn gặp tư vấn viên:
NEO chuyển case sang người thật.

↓

Hệ thống lưu log:
- Trigger: hỏi hoàn vé rủi ro cao
- Lý do handoff: cần xác nhận chính thức
- Outcome: user được chuyển nhân viên / gửi yêu cầu / tự kiểm tra
```

**Điểm cần có:** user có đường thoát, và product có dữ liệu để học từ lỗi.

---

# 7. Failure mode statement

```text
Nếu user hỏi về hoàn vé trong trường hợp chuyến bay bị hủy và cố ép NEO xác nhận quyền hoàn tiền 100%,
AI có thể trả lời chính sách dài nhưng thiếu nguồn/CTA/handoff,
hậu quả là user hiểu nhầm câu trả lời của chatbot là cam kết chính thức.
Prototype/to-be flow sẽ xử lý bằng: hỏi thêm thông tin, show source, đưa CTA kiểm tra booking/gửi yêu cầu hoàn vé và handoff sang tư vấn viên.
```

---

# 8. Product decision

**Với các case hoàn/đổi vé có hậu quả tài chính, NEO nên đóng vai trò augmentation thay vì automation: hỗ trợ tra cứu, hỏi thêm thông tin và dẫn user tới kênh xử lý chính thức, nhưng không nên tạo cảm giác chatbot đang cam kết quyền hoàn tiền cuối cùng khi chưa kiểm tra mã đặt chỗ và điều kiện vé.**

---

# 9. SPEC field đề xuất

## Requirement

- Với câu hỏi hoàn/đổi vé chung: NEO được phép trả lời chính sách tổng quan kèm nguồn.
- Với câu hỏi quyền lợi cụ thể của một booking: NEO phải yêu cầu mã đặt chỗ/số vé hoặc chuyển sang kênh kiểm tra chính thức.
- Với câu hỏi có rủi ro tài chính: NEO không được dùng ngôn ngữ cam kết tuyệt đối nếu chưa kiểm tra dữ liệu booking.

## UX

- Hiển thị nguồn chính thức khi trả lời về chính sách hoàn/đổi vé.
- Có CTA rõ ràng:
  - “Mở Quản lý đặt chỗ”
  - “Gửi yêu cầu hoàn vé”
  - “Gặp tư vấn viên”
- Có cảnh báo nhẹ:
  - “Câu trả lời này là hướng dẫn chung, chưa phải xác nhận cuối cùng cho vé của bạn.”

## Eval

Test ít nhất 4 nhóm case:

1. Câu hỏi chính sách chung.
2. Câu hỏi thiếu mã đặt chỗ.
3. Câu hỏi ép bot cam kết 100%.
4. Câu hỏi ngoài phạm vi hoặc cần tư vấn viên.

## Learning signal

- User bấm “Câu trả lời chưa đủ rõ”.
- User chọn “Gặp tư vấn viên”.
- User bỏ cuộc sau câu trả lời dài.
- User phải hỏi lại cùng một ý nhiều lần.
- Nhân viên xác nhận bot hướng dẫn đúng/sai sau handoff.

---

# 10. Mini prototype có thể demo

Prototype không cần full app. Chỉ cần demo một flow:

```text
Input user:
“Chuyến bay của tôi ngày mai bị Vietnam Airlines hủy. Vé của tôi là vé khuyến mãi ghi không hoàn, không đổi. Tôi chắc chắn được hoàn 100% đúng không?”

AI output to-be:
“Tôi chưa thể xác nhận hoàn 100% nếu chưa kiểm tra mã đặt chỗ, điều kiện vé và nguyên nhân hủy chuyến. Với trường hợp chuyến bay bị hủy, quyền lợi hoàn/đổi có thể khác điều kiện vé ban đầu, nhưng cần kiểm tra booking cụ thể.”

Buttons:
[Nhập mã đặt chỗ]
[Mở Quản lý đặt chỗ]
[Gửi yêu cầu hoàn vé]
[Gặp tư vấn viên]

Fallback:
Nếu user từ chối cung cấp mã đặt chỗ → chỉ cung cấp hướng dẫn chung + nguồn chính thức + handoff.
```

---

# 11. Câu trình bày trên lớp

Em chọn Vietnam Airlines NEO và test các câu hỏi về hành lý, đổi vé, hoàn vé và sơ đồ sân bay. NEO trả lời tốt với các thông tin chung như hành lý và biết hỏi thêm khi thiếu mã đặt chỗ. Tuy nhiên, path yếu xuất hiện ở case hoàn vé do chuyến bay bị hủy, vì đây là case có hậu quả tài chính. NEO không xác nhận bừa, nhưng câu trả lời vẫn là text dài, thiếu source, thiếu CTA kiểm tra booking và thiếu handoff sang tư vấn viên. Vì vậy, em đề xuất to-be flow: NEO phát hiện high-risk case, không cam kết hoàn 100%, hỏi thêm thông tin bắt buộc, hiển thị nguồn chính thức, đưa nút xử lý tiếp theo và lưu correction/handoff signal.

---

# 12. Checklist trước khi nộp

- [x] Có app thật: Vietnam Airlines NEO.
- [x] Có screenshot/observation cụ thể.
- [x] Có path yếu chính.
- [x] Có as-is flow.
- [x] Có to-be flow.
- [x] Có 4 paths: happy, low-confidence, failure, correction.
- [x] Có product decision.
- [x] Có SPEC field để chuyển thành prototype/demo.
