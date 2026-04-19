# 🏛️ TÀI LIỆU VISION (TẦM NHÌN DỰ ÁN)

Trang này mô tả tổng quan về hệ thống Quản lý Văn phòng – Hành chính cho Tập đoàn Hòa Phát, xác định các nhu cầu nghiệp vụ và định hướng triển khai.

---

## 1. Mục đích và Phạm vi
* **Mục đích:** Định nghĩa phạm vi hệ thống, thống nhất nhận thức giữa nhóm phát triển và các bên liên quan (Stakeholders).
* **Phạm vi:** Tập trung vào quản lý công văn, hồ sơ nội bộ, lịch họp, quy trình phê duyệt và kho tài liệu số cho quy mô doanh nghiệp lớn, nhiều chi nhánh.

## 2. Phát biểu vấn đề (Problem Statement)
Hiện trạng tại doanh nghiệp cần được giải quyết:
- Công văn xử lý rời rạc qua giấy tờ hoặc email, dễ thất lạc.
- Khó theo dõi tiến độ hồ sơ và truy vết người xử lý.
- Lãnh đạo thiếu báo cáo tổng hợp tức thời để đưa ra quyết định.

## 3. Các Stakeholder chính
| Stakeholder | Vai trò trong hệ thống |
| :--- | :--- |
| **Ban lãnh đạo** | Xem báo cáo dashboard, phê duyệt hồ sơ quan trọng. |
| **Phòng Hành chính** | Quản lý công văn, lịch họp và kho hồ sơ. |
| **Nhân viên** | Tạo phiếu đề xuất, tra cứu thông tin nội bộ. |
| **Nhóm phát triển** | Phân tích, thiết kế và triển khai hệ thống (Nhóm 11). |

## 4. Các đặc trưng chính (Key Features)
Dựa trên cấu trúc tính năng đã thống nhất:
- **STRQ1 - Quản lý công văn:** Tiếp nhận công văn đến/đi và theo dõi trạng thái.
- **STRQ2 - Hồ sơ nội bộ:** Quản lý phiếu đề xuất và đính kèm tài liệu số.
- **STRQ3 - Phê duyệt điện tử:** Thiết lập luồng duyệt đa cấp và ghi nhận lịch sử xử lý.
- **STRQ4 - Quản lý lịch họp:** Đặt phòng họp và nhắc lịch tự động.
- **STRQ7 - Hỗ trợ AI:** OCR tài liệu scan và tự động phân loại hồ sơ.

## 5. Các ràng buộc chính
- **Khả năng mở rộng:** Hỗ trợ tối thiểu 1.000 người dùng đồng thời.
- **Hiệu năng:** Thời gian phản hồi trung bình dưới 3 giây.
- **Bảo mật:** Kết nối bảo mật HTTPS và sao lưu dữ liệu tự động hằng ngày.

---
**Tài liệu tham khảo nội bộ:**
- [1] Quy trình nghiệp vụ Tập đoàn Hòa Phát.
- [2] Managing Software Requirements: A Unified Process (Leffingwell & Widrig).