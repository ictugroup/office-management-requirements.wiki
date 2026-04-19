# 📘 HƯỚNG DẪN KỸ THUẬT: MODULE AI OCR & PHÂN LOẠI TỰ ĐỘNG

Tài liệu này mô tả chi tiết giải pháp kỹ thuật để thực hiện việc bóc tách dữ liệu từ công văn và tự động phân loại hồ sơ cho Tập đoàn Hòa Phát.

---

## 1. Kiến trúc luồng xử lý (Pipeline)
Hệ thống xử lý hình ảnh qua 4 giai đoạn chính:
1. **Tiền xử lý (Pre-processing):** Khử nhiễu, làm thẳng ảnh scan, tăng độ tương phản để AI dễ đọc hơn.
2. **Nhận dạng ký tự (OCR Engine):** Sử dụng **Google Vision API** (hoặc Tesseract OCR) để chuyển hình ảnh thành văn bản số.
3. **Trích xuất thông tin (Data Extraction):** Dùng biểu thức chính quy (Regex) hoặc mô hình NLP để lấy ra: Số hiệu, Ngày ban hành, Cơ quan ban hành.
4. **Phân loại (Classification):** Dựa trên bộ từ khóa (Keywords) để đưa vào đúng phòng ban.

## 2. Giải pháp công nghệ đề xuất
| Thành phần | Công nghệ lựa chọn | Lý do |
| :--- | :--- | :--- |
| **OCR Engine** | Google Vision API | Hỗ trợ tiếng Việt tốt nhất, nhận diện được chữ viết tay và dấu mộc. |
| **NLP Library** | Spacy / Pyvi | Thư viện xử lý ngôn ngữ tự nhiên chuyên dụng cho tiếng Việt. |
| **Storage** | Cloud Storage | Lưu trữ tệp tin hình ảnh và kết quả JSON sau khi bóc tách. |
