# BÀI 4: PHÂN TÍCH & LỰA CHỌN (KỸ THUẬT PROMPT LẶP VÀ TỐI ƯU - ITERATIVE PROMPTING)
## Họ và tên: Vũ Đình Kiên
## Môn học: AI Application | Lesson 4

---

### 1. ĐÁP ÁN LỰA CHỌN
**Phương án C:** Giữ nguyên phiên chat cũ, phản hồi trực tiếp cho AI bằng cách chỉ rõ điểm chưa tối ưu (vòng lặp chạy đến n-1 quá chậm đối với số lớn) và đưa ra chỉ dẫn bổ sung (yêu cầu sửa vòng lặp chỉ chạy đến căn bậc hai của n để giảm độ phức tạp thuật toán từ $O(n)$ xuống $O(\sqrt{n})$).

---

### 2. PHÂN TÍCH CHI TIẾT TÍNH TỐI ƯU CỦA PHƯƠNG ÁN C

Phương án C thể hiện chính xác quy trình **Iterative Prompting (Prompt lặp và tối ưu)** — một trong những kỹ thuật cốt lõi giúp lập trình viên làm việc hiệu quả với AI thông qua 3 bước: **Đánh giá -> Nhận diện lỗi -> Tinh chỉnh**.

* **Giữ nguyên phiên chat cũ để tận dụng Context Window:** Khi tiếp tục hội thoại trong cùng một phiên, AI sẽ giữ lại toàn bộ ngữ cảnh của cuộc hội thoại trước đó (mã nguồn cũ, ngôn ngữ, mục tiêu bài toán). Người dùng không cần mất thời gian cung cấp lại thông tin nền tảng.
* **Nhận diện lỗi và phản hồi trực tiếp:** Thay vì đưa ra yêu cầu mơ hồ, phương án C chỉ rõ lỗ hổng hiệu năng của thuật toán hiện tại (vòng lặp chạy đến $n-1$ bị chậm khi xử lý số lớn). Điều này giúp AI xác định chính xác "vùng cần sửa".
* **Đưa ra chỉ dẫn tinh chỉnh có tính kỹ thuật:** Bằng cách yêu cầu đổi sang duyệt đến căn bậc hai của $n$ ($\text{Math.sqrt}(n)$) để giảm độ phức tạp thuật toán từ $O(n)$ xuống $O(\sqrt{n})$, lập trình viên đã đóng vai trò là "Verifier" dẫn dắt AI đi đến kết quả tối ưu nhất một cách nhanh chóng và chính xác.

---

### 3. PHÂN TÍCH NHƯỢC ĐIỂM CỦA HAI PHƯƠNG ÁN CÒN LẠI

* **Phương án A (Tư duy từ bỏ - Thiếu năng lực cộng tác với AI):** * *Hệ quả:* Phương án này làm mất đi hoàn toàn lợi thế về tốc độ sinh mã nguồn của AI. Bản chất LLM hoạt động dựa trên xác suất; phản hồi đầu tiên chưa chắc là giải pháp tối ưu nhất. Nếu lập trình viên bỏ cuộc ngay từ lần thử đầu tiên, họ sẽ không thể phát triển kỹ năng của một *Augmented Developer* và tự tăng khối lượng công việc thủ công của bản thân lên một cách lãng phí.
* **Phương án B (Tư duy thử vận may - Xóa bỏ ngữ cảnh):**
  * *Hệ quả:* Việc mở một phiên chat mới hoàn toàn sẽ **xóa sạch cửa sổ ngữ cảnh (Context Window)** cũ. AI sẽ không biết nó đã làm sai ở đâu để né tránh. Hơn nữa, việc giữ nguyên prompt cũ và chỉ viết hoa một vài từ không hề cung cấp thêm bất kỳ dữ liệu, ràng buộc hay giải pháp kỹ thuật mới nào cho AI. Mô hình sẽ tiếp tục tính toán dựa trên xác suất cũ và có xu hướng lặp lại chính đoạn code chạy chậm ban đầu, gây lãng phí thời gian.
