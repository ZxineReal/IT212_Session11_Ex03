1. Giải thích vì sao prompt cũ thất bại

Prompt:

"Tìm lỗi và sửa code giúp tôi."

không cung cấp Business Context (ngữ cảnh nghiệp vụ) nên AI chỉ phân tích theo góc độ cú pháp và tối ưu mã nguồn. Trong trường hợp này:

Điều kiện > 500000 hoàn toàn hợp lệ về mặt cú pháp.
AI không biết yêu cầu nghiệp vụ là đơn hàng từ 500.000 VNĐ trở lên (>=) mới được miễn phí vận chuyển.
Vì không có tiêu chuẩn để đối chiếu, AI thường tập trung vào các vấn đề dễ nhận thấy như:
rút gọn if-else;
đổi sang toán tử ba ngôi;
tối ưu formatting;
đổi tên biến.

Do đó, AI không thể xác định đây là bug nghiệp vụ (Business Logic Bug) mà chỉ xem đây là một đoạn code hợp lệ.

2. Prompt nâng cao
Bạn là Senior Java Developer và Software Reviewer.

Hãy review đoạn code dưới đây dựa trên cả Business Rule và Code Quality.

Business Rule của hệ thống TechShop:

- Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên (>= 500000)
  sẽ được miễn phí vận chuyển (FreeShip).

Yêu cầu:

1. Đối chiếu Business Rule với đoạn code.
2. Kiểm tra xem có lỗi Business Logic hay không.
3. Nếu phát hiện toán tử điều kiện sai (> thay vì >=), hãy giải thích rõ nguyên nhân và ảnh hưởng.
4. Refactor toàn bộ hàm:
   - sửa đúng Business Rule;
   - loại bỏ if-else dư thừa nếu có;
   - sử dụng code ngắn gọn, dễ đọc;
   - giữ nguyên hành vi của chương trình ngoài việc sửa bug.
5. Trả lời theo cấu trúc:
   - Business Rule
   - Lỗi phát hiện
   - Nguyên nhân
   - Ảnh hưởng
   - Code sau khi Refactor

Đoạn code:

public boolean isFreeShip(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
3. Kết quả Refactor của AI
public boolean isFreeShip(Order order) {
    return order.getTotalAmount() >= 500000;
}
Lỗi được phát hiện
Business Rule: Đơn hàng từ 500.000 VNĐ trở lên (>= 500000) được miễn phí vận chuyển.
Code cũ: sử dụng toán tử > nên các đơn hàng có tổng tiền đúng 500.000 VNĐ không được miễn phí vận chuyển.
Ảnh hưởng: Khách hàng đủ điều kiện vẫn bị tính phí ship, dẫn đến sai nghiệp vụ và phát sinh khiếu nại.
Refactor: Thay > bằng >= và loại bỏ hoàn toàn if-else dư thừa bằng cách trả về trực tiếp kết quả biểu thức điều kiện.