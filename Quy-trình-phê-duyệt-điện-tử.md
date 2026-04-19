# ⚡ QUY TRÌNH PHÊ DUYỆT ĐIỆN TỬ (E-APPROVAL)

Trang này đặc tả quy trình luân chuyển hồ sơ và phê duyệt trực tuyến trên hệ thống, giúp thay thế hoàn toàn việc ký duyệt bằng văn bản giấy.

---

## 1. Các cấp độ phê duyệt
Hệ thống hỗ trợ cấu hình linh hoạt tùy theo giá trị và loại hồ sơ:
* **Cấp 1:** Trưởng phòng/Bộ phận trực tiếp duyệt.
* **Cấp 2:** Giám đốc chức năng/Khối duyệt.
* **Cấp 3:** Ban Tổng Giám đốc phê duyệt cuối cùng (Đối với các hồ sơ quan trọng/giá trị lớn).

## 2. Luồng nghiệp vụ chuẩn (Workflow)
Quy trình được thực hiện qua các bước sau:

1.  **Khởi tạo:** Nhân viên tạo phiếu đề xuất, đính kèm tài liệu và chọn luồng duyệt phù hợp.
2.  **Kiểm tra:** Hệ thống tự động kiểm tra tính đầy đủ của hồ sơ (Validation).
3.  **Xử lý:**
    * **Phê duyệt (Approve):** Hồ sơ chuyển lên cấp cao hơn. Nếu là cấp cuối, trạng thái đổi thành "Đã phê duyệt".
    * **Từ chối (Reject):** Người duyệt nhập lý do từ chối. Hồ sơ trả về cho người tạo để chỉnh sửa (trạng thái "Nháp").
    * **Yêu cầu bổ sung (Request Info):** Hồ sơ tạm dừng để người tạo giải trình thêm.
4.  **Hoàn tất:** Hệ thống đóng dấu mộc điện tử và gửi thông báo kết quả cho các bên liên quan.

## 3. Các trạng thái hồ sơ (Status)
Để dễ dàng theo dõi trên Dashboard, hồ sơ được phân loại theo các màu sắc:
* 🔵 **Nháp (Draft):** Đang soạn thảo hoặc bị từ chối chờ sửa lại.
* 🟡 **Chờ duyệt (Pending):** Đang nằm trong danh sách xử lý của lãnh đạo.
* 🟢 **Đã duyệt (Approved):** Quy trình hoàn tất, có giá trị thực hiện.
* 🔴 **Từ chối (Rejected):** Hồ sơ bị hủy hoặc cần chỉnh sửa lớn.

## 4. Tính năng nâng cao
- **Ủy quyền phê duyệt:** Lãnh đạo có thể thiết lập ủy quyền cho người khác duyệt thay trong một khoảng thời gian nhất định khi đi công tác.
- **Phê duyệt đồng thời:** Cho phép nhiều người cùng duyệt một lúc (Parallel Approval) để tăng tốc độ xử lý.
- **Ký số (Digital Signature):** Tích hợp chữ ký số để đảm bảo tính pháp lý của văn bản.

## 5. Quy tắc nghiệp vụ (Business Rules)
- Mọi thao tác phê duyệt/từ chối đều được ghi lại trong **Audit Log** (Ai duyệt, duyệt lúc nào, nội dung gì).
- Hệ thống sẽ gửi cảnh báo (Remind) nếu hồ sơ nằm ở một cấp quá 24 giờ chưa được xử lý.

---
**Tài liệu liên quan:**
- [[Đặc tả yêu cầu hệ thống - SRS]]
- [[Kết luận Phiên thảo luận #02|Ket-luan-Phien-02]]