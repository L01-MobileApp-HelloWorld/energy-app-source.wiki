# 🔄 User Flows

Dưới đây là sơ đồ luồng người dùng cho hai tính năng quan trọng nhất của MVP.

### 1. Luồng Chẩn đoán trạng thái (Core Flow)
Đây là luồng chính nơi người dùng thực hiện bài kiểm tra để nhận kết quả.

```mermaid
graph TD
    A[Bắt đầu App] --> B{Nhấn nút Chẩn đoán}
    B --> C[Trả lời bộ câu hỏi 10-12 câu]
    C --> D[Hệ thống tính toán trọng số]
    D --> E{Phân loại 6 mức độ}
    E --> F1[Mức 1-2: Kiệt sức thật - Lời khuyên nghỉ ngơi]
    E --> F2[Mức 3-4: Đang mơ hồ - Lời khuyên thay đổi môi trường]
    E --> F3[Mức 5-6: Lười thật - Lời khuyên làm việc ngay]
    F1 & F2 & F3 --> G[Kết thúc & Chia sẻ kết quả]