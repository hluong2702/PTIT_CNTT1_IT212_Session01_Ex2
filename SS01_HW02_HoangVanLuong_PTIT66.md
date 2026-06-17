### Nội dung Prompt sau khi tối ưu

> Hãy giải thích ngắn gọn logic nghiệp vụ của hàm Java dưới đây. Mô tả rõ điều kiện rẽ nhánh `if`, giá trị đầu vào nào sẽ nhận kết quả `"VIP"` hoặc `"Standard"`, và cho ví dụ minh họa với một vài giá trị `points`.

---

### Đoạn phản hồi nhận được từ AI sau khi chạy thử Prompt

Hàm `checkLevel(int points)` dùng để xác định hạng thành viên dựa trên số điểm tích lũy của khách hàng.

- Nếu `points >= 1000` thì hàm trả về `"VIP"`.
- Nếu `points < 1000` thì hàm trả về `"Standard"`.

Ví dụ:

- `checkLevel(1500)` → `"VIP"`
- `checkLevel(1000)` → `"VIP"`
- `checkLevel(999)` → `"Standard"`

Như vậy, ngưỡng phân loại thành viên là **1000 điểm**. Khách hàng có từ 1000 điểm trở lên được xếp hạng **VIP**, còn dưới 1000 điểm là **Standard**.
