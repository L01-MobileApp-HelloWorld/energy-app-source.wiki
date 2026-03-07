# MVP Features & Prioritization

## 1. Danh sách tính năng (Feature List)

| ID | Tính năng | Mô tả ngắn |
|:---|:---|:---|
| F01 | Bộ câu hỏi chẩn đoán | 10-12 câu hỏi về năng lượng, giấc ngủ, deadline, tâm lý |
| F02 | Thuật toán phân loại | Chia thành 6 mức từ "kiệt sức thật" đến "tập trung cao độ" |
| F03 | Màn hình kết quả | Hiển thị trạng thái, điểm số, lời khuyên |
| F04 | Lịch sử tra cứu | Xem lại các lần đánh giá trước |
| F05 | Thống kê đơn giản | Biểu đồ xu hướng trong tuần |
| F06 | Push notification | Nhắc nhở đánh giá hàng ngày |
| F07 | Chia sẻ kết quả | Chia sẻ lên mạng xã hội dạng ảnh |
| F08 | Cá tính hóa UI | Ngôn ngữ hài hước, gần gũi |
| F09 | Dark mode | Chế độ tối cho ban đêm |
| F10 | Đa ngôn ngữ | Tiếng Việt và tiếng Anh |

## 2. Impact-Effort Matrix

### Đánh giá từng tính năng:

| Tính năng | Impact (1-5) | Effort (1-5) | Điểm ưu tiên | Ghi chú |
|:---|:---:|:---:|:---:|:---|
| **F01 - Bộ câu hỏi** | 5 | 2 | **10.0** | Linh hồn của app |
| **F02 - Thuật toán** | 5 | 2 | **10.0** | Logic cốt lõi |
| **F03 - Màn hình kết quả** | 5 | 1 | **5.0** | Hiển thị đơn giản |
| **F08 - Cá tính hóa** | 4 | 1 | **4.0** | Viết lại copy là xong |
| **F04 - Lịch sử** | 3 | 3 | **1.0** | Cần database |
| **F05 - Thống kê** | 3 | 4 | **0.75** | Phức tạp |
| **F09 - Dark mode** | 2 | 3 | **0.67** | Không ảnh hưởng core |
| **F07 - Chia sẻ** | 2 | 2 | **1.0** | Tính năng phụ |
| **F06 - Notification** | 3 | 4 | **0.75** | Cần server |
| **F10 - Đa ngôn ngữ** | 2 | 4 | **0.5** | Tốn thời gian |

*Công thức ưu tiên = Impact² / Effort (Ưu tiên cao hơn cho Impact lớn)*

```mermaid
quadrantChart
    title "Impact-Effort Matrix: Energy App Features"
    x-axis "Low Effort" --> "High Effort"
    y-axis "Low Impact" --> "High Impact"
    quadrant-1 "Big Bets (Cần đầu tư)"
    quadrant-2 "Quick Wins (Làm ngay)"
    quadrant-3 "Fill-ins (Làm khi rảnh)"
    quadrant-4 "Thankless Tasks (Cân nhắc bỏ)"
    
    %% Quick Wins: Tác động cao, Công sức thấp (Góc trên bên trái)
    "F01: Bộ câu hỏi": [0.25, 0.90]
    "F02: Thuật toán": [0.25, 0.85]
    "F03: Kết quả": [0.15, 0.80]
    "F08: Cá tính hóa": [0.20, 0.70]
    
    %% Big Bets: Tác động cao, Công sức cao (Góc trên bên phải)
    "F04: Lịch sử": [0.60, 0.65]
    "F05: Thống kê": [0.75, 0.60]
    "F06: Notification": [0.80, 0.55]
    
    %% Fill-ins: Tác động thấp, Công sức thấp (Góc dưới bên trái)
    "F07: Chia sẻ": [0.35, 0.35]
    
    %% Thankless Tasks: Tác động thấp, Công sức cao (Góc dưới bên phải)
    "F09: Dark mode": [0.65, 0.30]
    "F10: Đa ngôn ngữ": [0.85, 0.20]
```

## 3. Tính năng MVP (First Release)

### Quick Wins (Làm ngay - Impact cao, Effort thấp)

| Tính năng | Lý do chọn |
|:---|:---|
| **F01 - Bộ câu hỏi 10-12 câu** | Là cốt lõi để thu thập dữ liệu người dùng. Có thể xây dựng bằng Google Form mẫu rồi chuyển thành code sau. |
| **F02 - Thuật toán phân loại 6 mức** | Dùng logic trọng số đơn giản (score-based), không cần AI. Đảm bảo tính khả thi. |
| **F03 - Màn hình kết quả + Lời khuyên** | Hiển thị kết quả ngay lập tức, tạo giá trị cho người dùng. Lời khuyên được viết sẵn (hard-coded). |
| **F08 - Cá tính hóa (Tone of voice)** | Tạo điểm khác biệt với đối thủ. Chỉ cần đầu tư copywriting, không tốn công code. |

### Cân nhắc sau MVP (Maybes)

| Tính năng | Lý do chưa làm |
|:---|:---|
| **F04 - Lịch sử tra cứu** | Cần thiết kế database, có thể làm sau khi core hoàn thiện |
| **F07 - Chia sẻ kết quả** | Tính năng viral nhưng không ảnh hưởng trải nghiệm chính |

### Loại bỏ giai đoạn đầu (Hard Slog)

| Tính năng | Lý do loại bỏ |
|:---|:---|
| **F06 - Push notification** | Cần server riêng, phức tạp, chưa cần thiết ở MVP |
| **F10 - Đa ngôn ngữ** | Tốn thời gian translate, tập trung vào thị trường Việt Nam trước |
| **F09 - Dark mode** | Tính năng phụ, không ảnh hưởng đến giá trị cốt lõi |

## Lý do chọn 4 tính năng cho MVP

### Tại sao chọn Bộ câu hỏi (F01) và Thuật toán (F02)?
Đây là **CỐT LÕI** của ứng dụng. Nếu không có 2 tính năng này, app không khác gì một tờ giấy trắng. Người dùng tải app xuống để được CHẨN ĐOÁN, vì vậy phải có ngay từ đầu.

### Tại sao chọn Màn hình kết quả (F03)?
Không có màn hình kết quả, người dùng trả lời xong không biết để làm gì. Đây là nơi tạo ra GIÁ TRỊ thực sự cho người dùng.

### Tại sao chọn Cá tính hóa (F08)?
Đây là ĐIỂM KHÁC BIỆT duy nhất với đối thủ. Nếu bỏ qua, app chỉ là một "bài test tâm lý" bình thường. Gen Z thích sự hài hước, gần gũi.

### Tại sao KHÔNG chọn Push notification (F06)?
- Cần đầu tư server riêng
- Phức tạp về mặt kỹ thuật
- Người dùng có thể bị làm phiền nếu chưa có nhu cầu
→ Sẽ làm ở giai đoạn sau khi đã có người dùng thực tế

## 4. Kế hoạch phát triển MVP

### Tuần 1-2: Nghiên cứu & Thiết kế
- [ ] Xây dựng bộ câu hỏi (tham khảo ý kiến chuyên gia)
- [ ] Viết nội dung lời khuyên cho 6 mức
- [ ] Thiết kế wireframe trên Figma

### Tuần 3-6: Phát triển
- [ ] Xây dựng màn hình Quiz
- [ ] Xây dựng logic tính điểm (trọng số)
- [ ] Xây dựng màn hình Kết quả
- [ ] Kết nối các màn hình

### Tuần 7-8: Kiểm thử
- [ ] Test với 5-10 người dùng thật
- [ ] Sửa lỗi và tối ưu trải nghiệm

### Tuần 9-10: Hoàn thiện
- [ ] Chuẩn bị báo cáo
- [ ] Quay video demo

---

[📊 Business Canvas](Business-Canvas) | [🔄 User Flows](User-Flows)
