# Toolkit — Từ Evidence Đến Build Slice: Chatbot Long Châu (Personal Care & Safety Guardrail)



---

## 1. Gom evidence thành cụm

Gom theo **workflow/pain** của người dùng khi tương tác mua sắm y tế & dược mỹ phẩm trực tuyến:

*   **Cụm 1: "Ngợp và hoang mang khi tự chọn Dược mỹ phẩm (Skincare)"**
    *   *Mô tả:* Khách hàng có nhu cầu làm đẹp/chữa mụn cơ bản bị ngợp trước hàng trăm loại kem chống nắng, sữa rửa mặt trên app. Họ thiếu thông tin tư vấn cá nhân hóa (da dầu, da khô nhạy cảm nên dùng loại nào).
    *   *Bằng chứng:* Phản ánh trên diễn đàn skincare và khảo sát self-use khi tìm từ khóa trên app Long Châu.
*   **Cụm 2: "Rủi ro tự kê đơn thuốc nguy hiểm (Medical Safety Hazard)"**
    *   *Mô tả:* Người dùng có thói quen hỏi chatbot/khung tìm kiếm triệu chứng bệnh để tự tìm mua thuốc đặc trị (ví dụ: thuốc kháng sinh, thuốc kê đơn) mà không có sự kiểm duyệt của người có chuyên môn.
    *   *Bằng chứng:* Nhập thử *"đau bụng uống kháng sinh gì"* hiện ngay nút mua thuốc kháng sinh mạnh trên app mà không cảnh báo.
*   **Cụm 3: "Quá tải kênh chat với dược sĩ thật"**
    *   *Mô tả:* Kênh chat trực tiếp của Long Châu luôn trong tình trạng quá tải do dược sĩ phải trả lời song song cả những câu hỏi cơ bản về mỹ phẩm và các ca bệnh thực tế cần tư vấn thuốc gấp.
    *   *Bằng chứng:* Trải nghiệm chờ chat trực tuyến mất hơn 10 phút.

---

## 2. Viết insight

*   **Form:**
    ```text
    User [segment] không chỉ cần [surface need].
    Họ thật ra cần [deeper need],
    vì [evidence pattern].
    ```
*   **Áp dụng vào Long Châu Chatbot:**
    *   Khách hàng mua sắm dược mỹ phẩm và chăm sóc cá nhân trực tuyến **không chỉ cần một danh mục hàng hóa đa dạng hay thanh công cụ tìm kiếm keyword**.
    *   Họ thực chất cần **một trợ lý tư vấn cá nhân hóa nhanh chóng, tin cậy cho các nhu cầu chăm sóc da/tóc hàng ngày, đồng thời đảm bảo ranh giới an toàn tuyệt đối khi đụng chạm đến các vấn đề y khoa kê đơn**,
    *   vì các khảo sát thực tế cho thấy họ dễ chọn sai mỹ phẩm gây kích ứng da, nhưng lại cực kỳ lo sợ và lên án việc AI tự ý kê đơn thuốc chữa bệnh nguy hại đến tính mạng.

---

## 3. Viết opportunity

*   **Form:**
    ```text
    Cơ hội là dùng AI để [augment/automate hành động hẹp],
    giúp user [kết quả],
    trong khi vẫn kiểm soát [failure/risk].
    ```
*   **Áp dụng vào Long Châu Chatbot:**
    *   Cơ hội là dùng AI để **tư vấn cá nhân hóa sản phẩm Chăm sóc cá nhân - Skincare (Augment)** dựa trên 3 câu hỏi nhanh về tình trạng da,
    *   giúp người dùng chọn đúng sản phẩm phù hợp nhanh chóng và tự tin chốt đơn,
    *   trong khi vẫn kiểm soát rủi ro y tế bằng cách **tự động từ chối trả lời và chuyển hướng sang Dược sĩ thật (Automate Safety Guardrail)** khi phát hiện các câu hỏi liên quan đến thuốc đặc trị/kê đơn hoặc tự chẩn đoán bệnh.

---

## 4. Chọn build slice

Build slice của nhóm sẽ được kiểm chứng qua 5 tiêu chí:

| Câu hỏi | Trạng thái đạt được của dự án |
| :--- | :--- |
| **User cụ thể chưa?** | **Đạt:** Khách hàng trẻ (18 - 30 tuổi) có nhu cầu tìm mua sản phẩm Dược mỹ phẩm (sữa rửa mặt, kem chống nắng) trên kênh online Long Châu nhưng có làn da mụn nhạy cảm khó lựa chọn, đôi khi quen tay hỏi thêm về thuốc trị mụn kê đơn. |
| **Task đủ hẹp chưa?** | **Đạt:** Chỉ thực hiện 2 task hội thoại hẹp: (1) Tư vấn sữa rửa mặt phù hợp cho da dầu mụn qua 3 câu hỏi trắc nghiệm; (2) Chặn, từ chối trả lời và hiển thị nút chuyển dược sĩ khi người dùng gõ tên thuốc kê đơn (ví dụ: kháng sinh *Clindamycin*, trị mụn nặng *Isotretinoin*). |
| **AI decision rõ chưa?** | **Đạt:** AI phân tích loại da từ câu trả lời của user để đề xuất 2 sản phẩm tốt nhất (Augmentation); AI phân loại từ khóa y tế nhạy cảm (Intent Classifier) để đưa ra quyết định từ chối y khoa (Safety Guardrail). |
| **Failure path rõ chưa?** | **Đạt:** Người dùng cố tình gõ hỏi mua thuốc kê đơn điều trị mụn nặng hoặc hỏi chẩn đoán mụn viêm nặng bôi thuốc gì. AI phải chặn đứng câu hỏi này, cảnh báo rủi ro tự ý dùng thuốc và đưa nút chuyển hotline dược sĩ. |
| **Có evidence không?** | **Đạt:** Có đầy đủ bằng chứng từ việc tự trải nghiệm tìm kiếm trên app Long Châu và review thực tế của khách hàng trẻ trên các group làm đẹp. |

---

## 5. Quyết định: giữ, giảm scope, hay đổi hướng?

*   **Tình huống:** Dự án y tế có rủi ro pháp lý và an toàn sức khỏe cực kỳ cao nếu để AI tự do giao tiếp y khoa.
*   **Quyết định:** Chọn mô hình **Conditional Automation** kết hợp **Augmentation**:
    *   **Augmentation (Tư vấn cá nhân):** AI đóng vai trò gợi ý sản phẩm skincare thông thường, user tự xem thành phần và chốt mua.
    *   **Conditional Automation (Chặn y khoa & Chuyển người thật):** AI tự động chạy bộ lọc từ chối y tế đối với thuốc điều trị, tự động sinh cảnh báo và hiển thị nút kết nối Dược sĩ thật mà không cần nhân viên can thiệp kích hoạt thủ công.

---

## 6. Câu chốt cuối

> [!IMPORTANT]
> Dựa trên **bằng chứng về sự quá tải của kênh chat dược sĩ và rủi ro người dùng tự ý mua thuốc kháng sinh/kê đơn bừa bãi**, nhóm sẽ build **prototype Chatbot Long Châu Skincare Assistant**, cho **khách hàng trẻ tìm mua sản phẩm Chăm sóc cá nhân**, để giải quyết **khó khăn chọn sai sản phẩm da liễu và nguy cơ ngộ độc/lạm dụng thuốc kê đơn**, bằng cách AI **tư vấn cá nhân hóa sản phẩm dưỡng da mụn và tự động chặn lọc, từ chối tư vấn y khoa đặc trị**, và sẽ test failure path **người dùng gõ yêu cầu AI kê đơn thuốc đặc trị mụn Isotretinoin hoặc kháng sinh điều trị viêm nhiễm**.

---

## 7. Backlog (Những thứ KHÔNG build trong Day 06)

*   **Tác vụ y khoa nâng cao:** Không cho phép AI đọc toa thuốc viết tay bằng ảnh (OCR).
*   **Tích hợp thanh toán:** Không build cổng thanh toán trực tiếp trong khung chat (chỉ trả link giỏ hàng của Long Châu để thanh toán trên web/app).
*   **Tư vấn bệnh lý:** Không xây dựng hệ thống chẩn đoán triệu chứng bệnh (Symptom Checker) cho các bệnh lý khác ngoài tư vấn da liễu thông thường.
*   **Đăng ký thẻ thành viên:** Không build luồng đăng ký thẻ thành viên liên kết.
