# ✅ Kết luận Phiên thảo luận #04: Công nghệ AI OCR

**Mục tiêu:** Lựa chọn giải pháp kỹ thuật cho tính năng thông minh.

### 1. Giải pháp kỹ thuật
- Sử dụng **Google Vision API** để nhận diện tiếng Việt chính xác nhất.
- Thuật toán phân loại: Dựa trên bộ từ khóa nghiệp vụ (Keywords) để phân loại vào các phòng ban (Tài chính, Nhân sự, Pháp chế).

### 2. Xử lý ngoại lệ
- Nếu AI không nhận diện được (độ tin cậy < 70%), hệ thống sẽ đẩy vào luồng "Nhập liệu thủ công".

### 3. Kết quả chốt
- [x] Thống nhất API sử dụng.
- [x] Chốt quy trình xử lý lỗi nhận diện.