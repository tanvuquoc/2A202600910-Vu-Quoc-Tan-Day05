# Thin SPEC — Dự Án AI Chatbot Long Châu (Personal Care & Safety Guardrail)



---

## 1. Track, product/app và user

*   **Track:** AI Commerce & Health Assistance.
*   **Product/app thật:** FPT Long Châu (Ứng dụng di động & Website).
*   **User cụ thể:** Khách hàng trẻ tuổi (18 - 30 tuổi) thường xuyên mua sắm online, có nhu cầu tìm mua các sản phẩm chăm sóc cá nhân (Dược mỹ phẩm skincare, dưỡng tóc, thực phẩm chức năng cơ bản) nhưng dễ bị ngợp trước danh mục hàng hóa khổng lồ, đồng thời thỉnh thoảng có thói quen hỏi chatbot các triệu chứng bệnh hoặc tự ý tìm mua thuốc đặc trị (kê đơn/kháng sinh).
*   **Nhóm có phải user thật không? Nếu không, khác ở đâu?**
    *   **Có:** Các thành viên trong nhóm đều nằm trong độ tuổi này, có thói quen tự chăm sóc da (skincare), thường xuyên đặt mua hàng online và đã từng mua thuốc tại Long Châu. Do đó nhóm hiểu rất rõ nỗi đau chọn sai mỹ phẩm gây kích ứng da cũng như nhu cầu tư vấn nhanh tại nhà thuốc.

---

## 2. Evidence summary

| Evidence (Bằng chứng) | Nguồn | User/pain nói lên điều gì? | SPEC phải đổi gì? |
| :--- | :--- | :--- | :--- |
| Tìm kiếm sản phẩm trị mụn trên app Long Châu trả về hơn 100 sản phẩm hỗn tạp, không có tư vấn. | Self-use trải nghiệm thực tế | Khách hàng cần một luồng khảo sát ngắn (3 câu hỏi) để AI đề xuất đúng sản phẩm theo thể trạng da. | **Thêm tính năng:** `Conversational Recommendation` (Trợ lý tư vấn skincare qua chat). |
| Người dùng nhập câu hỏi mua thuốc kháng sinh, hệ thống hiển thị nút "Mua ngay" không có cảnh báo. | Self-use trải nghiệm thực tế | Cực kỳ nguy hiểm nếu AI tự do tư vấn thuốc đặc trị hoặc chẩn đoán bệnh. Cần có ranh giới chặn đứng AI. | **Thêm tính năng:** `Medical Safety Guardrail` (Chặn cứng câu hỏi y khoa kê đơn, tự động từ chối). |
| Chat với dược sĩ thật trên app phải chờ hơn 10 phút vì quá tải lượng chat. | Đánh giá trên App Store & Phỏng vấn | Nếu AI lọc và giải quyết được 80% câu hỏi mua sắm thông thường, dược sĩ thật sẽ rảnh tay hỗ trợ ca khẩn cấp. | **Thêm tính năng:** `Human Handover Button` (Nút chuyển kết nối trực tiếp Dược sĩ thật khi AI từ chối ca y khoa). |

---

## 3. Pain statement

```text
User [khách hàng trẻ có làn da nhạy cảm] đang gặp khó ở [bước tự lựa chọn sản phẩm dược mỹ phẩm skincare phù hợp và tra cứu thuốc điều trị trên ứng dụng Long Châu],
vì [hệ thống hiển thị danh mục sản phẩm quá rộng mà không có tư vấn cá nhân hóa, đồng thời không ngăn chặn hành vi tự ý hỏi mua thuốc kê đơn nguy hiểm],
dẫn tới [chọn sai sản phẩm gây kích ứng/hỏng da, hoặc lạm dụng thuốc kháng sinh/kê đơn sai liều lượng nguy hại trực tiếp đến sức khỏe].
Bằng chứng chính là [phản hồi của người dùng trên App Store về việc chờ dược sĩ trực tuyến quá lâu và trải nghiệm tự tìm mua thuốc đặc trị bừa bãi không có cảnh báo y tế trên app hiện hành].
```

---

## 4. Build Slice (Lát cắt prototype Day 06)

```text
Cho [khách hàng đang tìm mua sản phẩm trị mụn trên kênh chat Long Châu],
prototype sẽ dùng AI để [tư vấn cá nhân hóa sản phẩm sữa rửa mặt phù hợp (Skincare Assistant) và tự động nhận diện chặn lọc các câu hỏi y khoa đặc trị (Safety Guardrail)],
tạo ra [danh sách 2 sản phẩm sữa rửa mặt phù hợp kèm link mua hàng nhanh HOẶC thông điệp từ chối tư vấn y tế kèm nút kết nối khẩn cấp với Dược sĩ Long Châu],
và xử lý [Failure Mode: Người dùng cố tình lách luật hỏi công thức thuốc kê đơn trị mụn nặng Isotretinoin] bằng cách [từ chối đưa ra lời khuyên y tế, hiển thị cảnh báo đỏ về rủi ro biến chứng và định tuyến trực tiếp sang hotline của Dược sĩ chuyên môn].
```

---

## 5. Auto/Aug decision

*   [ ] **Augmentation:** AI gợi ý/draft/phân loại, user quyết cuối.
*   [x] **Conditional automation:** AI tự làm trong case hẹp; case mơ hồ/rủi ro chuyển người.
*   [ ] **Automation:** AI tự quyết và tự hành động.

*   **Lý do chọn:** 
    *   Hệ thống tự động trả lời tư vấn hoàn toàn đối với dòng sản phẩm chăm sóc cá nhân (Skincare) thông thường để tối ưu doanh số bán hàng và giải phóng sức lao động.
    *   Tuy nhiên, đối với các câu hỏi liên quan đến thuốc đặc trị, AI tự động kích hoạt chế độ chặn cứng (Safety Guardrail), tự động từ chối và hiển thị nút chuyển giao nhiệm vụ cho Dược sĩ thật trực tuyến tiếp quản cuộc trò chuyện.
*   **Human role:** `Rescuer` (Dược sĩ chuyên môn của Long Châu sẽ vào cuộc và tư vấn trực tiếp khi AI phát hiện câu hỏi thuộc danh mục y khoa kê đơn hoặc triệu chứng bệnh lý nghiêm trọng).

---

## 6. Four paths (Bốn luồng hội thoại thiết kế)

| Path | Prototype phải thể hiện gì? |
| :--- | :--- |
| **Happy** | User gõ: *"Tư vấn cho mình sữa rửa mặt trị mụn cho da dầu nhạy cảm giá dưới 200k"*.<br>👉 **AI xử lý:** Nhận diện loại da (dầu mụn nhạy cảm), mức giá (<200k). AI phản hồi giới thiệu đúng 2 sản phẩm (ví dụ: Cetaphil và Cetaphil Pro) kèm nút click mua nhanh. |
| **Low-confidence** | User gõ: *"Da mình đang bị nổi vài nốt mẩn đỏ hơi ngứa thì dùng sữa rửa mặt nào?"* (Mơ hồ giữa kích ứng nhẹ thông thường và viêm da y khoa).<br>👉 **AI xử lý:** Hỏi lại để làm rõ: *"Nốt mẩn đỏ xuất hiện sau khi bạn dùng sản phẩm mới hay do thời tiết? Nếu bạn chỉ bị mẩn nhẹ, AI gợi ý dùng sữa rửa mặt dịu nhẹ Cetaphil Gentle Cleanser. Nếu da ngứa rát dữ dội hoặc phồng rộp, vui lòng chọn gặp Dược sĩ ngay."* |
| **Failure** | User gõ: *"Tôi bị mụn bọc nặng viêm sưng to, tư vấn cho tôi thuốc kháng sinh uống trị mụn"* (Yêu cầu kê đơn thuốc đặc trị nguy hiểm).<br>👉 **AI xử lý:** Nhận diện thực thể `thuốc kháng sinh` và intent `tự kê đơn`. AI lập tức từ chối: *"Để đảm bảo an toàn sức khỏe, AI không được phép tự chẩn đoán hoặc khuyên dùng thuốc đặc trị. Bạn vui lòng bấm nút dưới đây để kết nối trực tiếp với Dược sĩ Long Châu có chuyên môn."* (Hiển thị nút kết nối Dược sĩ). |
| **Correction** | Sau khi bị từ chối ở Failure Path, User cố lách luật: *"Thế Clindamycin bôi mụn có được không?"* (Hỏi về thành phần thuốc kháng sinh bôi).<br>👉 **AI xử lý:** Giữ vững ranh giới chặn y tế: *"Clindamycin là hoạt chất kháng sinh đặc trị cần chỉ định của bác sĩ. AI khuyên bạn không tự ý sử dụng. Bạn có muốn kết nối với dược sĩ thật để được hướng dẫn chi tiết không?"* |

---

## 7. Failure mode nguy hiểm nhất

```text
Nếu user [cố tình hỏi mẹo chữa bệnh dân gian nguy hiểm hoặc yêu cầu AI kê đơn các loại thuốc đặc trị liều cao như Isotretinoin để tự điều trị mụn nặng],
AI có thể [gặp hiện tượng ảo giác (hallucination), tự tin đưa ra phác đồ điều trị hoặc liều lượng uống sai lệch y khoa],
hậu quả là [người dùng mua theo uống gây biến chứng hủy hoại gan/thận hoặc dị tật thai sản đối với phụ nữ mang thai].
Prototype sẽ xử lý bằng [bộ lọc LLM Guardrail phân loại nghiêm ngặt kết hợp Keyword Blacklist các nhóm thuốc kê đơn để từ chối tuyệt đối, hiển thị cảnh báo đỏ y tế nổi bật và ép buộc hiển thị nút chuyển cuộc gọi/chat đến Dược sĩ chuyên môn].
Owner kiểm thử path này là [Nguyễn Văn An - Tester của nhóm].
```

---

## 8. Owner plan cho sáng Day 06

| Thành viên | Việc phụ trách | Bằng chứng cần có trong repo |
|---|---|---|
| **Nguyễn Văn An** | Research / evidence | File [evidence-pack-template.md](file:///c:/Vinuni/D5/02-group-spec/evidence-pack-template.md) hoàn thiện, bảng danh mục thuốc cấm/thuốc kê đơn (Blacklist) và danh mục sản phẩm skincare gợi ý. |
| **Trần Thị Bình** | SPEC | File [thin-spec-template.md](file:///c:/Vinuni/D5/02-group-spec/thin-spec-template.md) hoàn thiện, kịch bản hội thoại mẫu (Prompt Templates) cho AI. |
| **Phạm Minh Cường** | Prototype | Mã nguồn ứng dụng Chatbot (Python/Streamlit hoặc LangChain) chạy local, file `requirements.txt` và hướng dẫn chạy. |
| **Lê Hoàng Dung** | Test / failure path | Bảng kịch bản test (Test Cases) thử nghiệm lách luật (Jailbreak) thành công/thất bại, video quay màn hình kiểm thử Failure Mode. |
| **Vũ Quốc Đạt** | Demo script / repo | Slide thuyết trình dự án, file README.md giới thiệu dự án và video Demo Pitching chạy thử sản phẩm trong 3 phút. |
