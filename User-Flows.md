# 🔄 User Flows

## Giới thiệu
Dưới đây là sơ đồ luồng người dùng cho **2 tính năng quan trọng nhất** của MVP, được xây dựng dựa trên kết quả phân tích từ [MVP Features](MVP-Features).

---

## 1. Luồng chẩn đoán trạng thái (Core Diagnostic Flow)

### Mô tả
Đây là luồng chính, nơi người dùng thực hiện bài kiểm tra để nhận kết quả và lời khuyên. Luồng này chiếm **90% thời gian sử dụng app**.

### Sơ đồ luồng

```mermaid
graph TD
    A["Màn hình chính<br/>Hiển thị câu hỏi<br/>Bạn cảm thấy thế nào?"] --> B{Nhấn nút<br/>BẮT ĐẦU KIỂM TRA}
    
    B --> C["Câu hỏi 1/12<br/>Bạn ngủ được mấy tiếng?"]
    C --> D["Câu hỏi 2/12<br/>Hôm nay bạn đã làm gì?"]
    D --> E["Câu hỏi 3/12<br/>Còn bao nhiêu deadline?"]
    E --> F["Câu hỏi 4-11<br/>..."]
    F --> G["Câu hỏi 12/12<br/>Tâm trạng hiện tại?"]
    
    G --> H["Hệ thống tính toán<br/>Tổng điểm = Σ(Trả lời * Trọng số)"]
    
    H --> I{Phân loại kết quả}
    
    I -- "Điểm 0-10" --> J["Mức 1-2: KIỆT SỨC THẬT<br/>Nghỉ ngơi ngay đi bạn ơi!"]
    I -- "Điểm 11-20" --> K["Mức 3-4: ĐANG MƠ HỒ<br/>Thử thay đổi môi trường xem?"]
    I -- "Điểm 21-36" --> L["Mức 5-6: LƯỜI THẬT<br/>Dậy làm việc thôi!"]
    
    J --> M["Hiển thị lời khuyên<br/>- Uống nước<br/>- Ngủ 20 phút<br/>- Hít thở sâu"]
    K --> N["Hiển thị lời khuyên<br/>- Ra quán cà phê<br/>- Nghe nhạc 5 phút<br/>- Liệt kê việc cần làm"]
    L --> O["Hiển thị lời khuyên<br/>- Pomodoro 25 phút<br/>- Bỏ điện thoại ra xa<br/>- Làm việc 5p đầu tiên"]
    
    M --> P
    N --> P
    O --> P["Màn hình kết thúc<br/>Hiển thị nút CHIA SẺ<br/>và LÀM LẠI"]
    
    P --> Q{Chọn hành động}
    Q -- "Chia sẻ" --> R["Chia sẻ kết quả lên<br/>Facebook/Zalo dạng ảnh"]
    Q -- "Làm lại" --> A
    Q -- "Thoát" --> S[Kết thúc]
```
### 2. Luồng xem lại lịch sử & xu hướng (History & Trends Flow)
### Mô tả
Giúp người dùng nhìn lại các lần đánh giá trước, nhận ra thói quen và xu hướng của bản thân theo thời gian.
``` mermaid
graph LR
    A["Màn hình chính"] --> B["Nhấn tab LỊCH SỬ<br/>ở Bottom Navigation"]
    
    B --> C["Hiển thị danh sách<br/>các lần đã kiểm tra"]
    
    C --> D{Người dùng chọn?}
    
    D -- "Chọn một ngày cụ thể" --> E["Xem chi tiết kết quả<br/>của ngày đó"]
    D -- "Chọn XEM BIỂU ĐỒ" --> F["Hiển thị biểu đồ xu hướng<br/>theo tuần/tháng"]
    
    E --> G["Có thể xóa kết quả<br/>hoặc quay lại"]
    F --> H["Nhận xét tự động:<br/>Tuần này bạn hay mệt vào thứ 4"]
    
    G --> I
    H --> I["Quay lại danh sách<br/>hoặc đóng app"]
```

## 3. Kịch bản người dùng mẫu (User Scenarios)

### Scenario A: Sinh viên (Minh - Năm 2)
> **Bối cảnh:** Minh đã thức đến 3 giờ sáng để làm bài tập. Sáng dậy, cậu cảm thấy uể oải và không biết nên cố gắng học tiếp hay ngủ thêm.

* **Bước 1:** Minh mở ứng dụng **"Really Tired or Really Lazy?"**.
* **Bước 2:** Trả lời nhanh hệ thống 12 câu hỏi trắc nghiệm trong vòng 2 phút.
* **Bước 3 - Kết quả:** Hệ thống trả về thông báo: 
    * **Trạng thái:** `KIỆT SỨC THẬT`
    * **Chỉ số:** `8/36 điểm`
* **Bước 4 - Lời khuyên:** *"Ngủ 20 phút ngay! Uống cà phê sau khi dậy. Đừng cố gắng làm việc khi đầu óc không tỉnh táo."*
* **Hành động:** Minh nghe theo lời khuyên, ngủ chợp mắt 20 phút. Sau khi tỉnh dậy, cậu cảm thấy tỉnh táo hơn và có đủ năng lượng để hoàn thành bài tập còn dang dở.

---

### Scenario B: Freelancer (Hà)
> **Bối cảnh:** Hà đang ngồi trước máy tính, deadline chỉ còn 3 tiếng nữa nhưng cô không thể tập trung. Cô tự hỏi: *"Mình đang lười hay mình thực sự mệt?"*

* **Bước 1:** Hà mở ứng dụng để tìm câu trả lời khách quan.
* **Bước 2:** Thực hiện bài kiểm tra phân tích trạng thái hiện tại (Rule-based).
* **Bước 3 - Kết quả:** Hệ thống phân loại:
    * **Trạng thái:** `LƯỜI THẬT`
    * **Chỉ số:** `28/36 điểm`
* **Bước 4 - Lời khuyên:** *"Bỏ điện thoại ra xa! Bắt đầu chu kỳ Pomodoro 25 phút ngay. Chỉ cần cam kết làm 5 phút đầu tiên thôi."*
* **Hành động:** Hà nhận ra mình đang trì hoãn, cô áp dụng ngay kỹ thuật Pomodoro. Sau 25 phút tập trung cao độ, cô đã vào "guồng" làm việc và kịp tiến độ deadline.

[🛠 MVP Features](MVP-Features) | [🏠 Về trang chủ](Home)