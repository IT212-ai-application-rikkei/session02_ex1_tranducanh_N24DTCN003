## Đáp án: **Phương án C**

**Phương án C:** Sử dụng Web Chat để phác thảo tài liệu API (tận dụng khả năng lập luận ngôn ngữ tốt); sử dụng Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) để phân tích toàn bộ dự án và tự động cập nhật đồng bộ cấu trúc Book trên 4 tệp tin; sử dụng Trợ lý lập trình tiêu chuẩn (Inline completion) để sửa nhanh lỗi cú pháp tại chỗ.

---

### Giải thích phương án C là tối ưu nhất

**1. Phù hợp từng công cụ với từng tác vụ:**

| Tác vụ | Công cụ | Lý do |
|---|---|---|
| Viết tài liệu API Guide | Web Chat (ChatGPT/Claude) | Tận dụng khả năng lập luận ngôn ngữ tự nhiên tốt nhất, dễ dàng phác thảo, chỉnh sửa văn bản Markdown mà không cần truy xuất mã nguồn phức tạp. |
| Tái cấu trúc lớp Book trên 4 tệp | Agentic/Repository-wide Assistant | Có tầm nhìn toàn bộ dự án, hiểu được mối quan hệ phụ thuộc giữa Book.java, BookService.java, BookController.java, BookRepository.java → đảm bảo cập nhật đồng bộ, tránh thiếu sót. |
| Sửa lỗi cú pháp nhanh | Inline Code Assistant (Copilot inline) | Thao tác trực tiếp tại chỗ, không cần rời IDE, sửa lỗi tức thì mà không làm gián đoạn luồng làm việc. |

**2. Hạn chế tối đa Context Switching:**
- Mỗi tác vụ được xử lý bằng công cụ chuyên biệt, không phải chuyển đổi qua lại giữa IDE và trình duyệt nhiều lần.
- Lập trình viên chỉ cần mở Web Chat *một lần* cho tài liệu, dùng Agentic Assistant *ngay trong IDE* cho refactor, và Inline Completion *tại dòng lỗi* cho quick fix → giảm thiểu gián đoạn.

**3. Tận dụng điểm mạnh Context Window của từng loại công cụ:**
- Web Chat có context window rộng, xử lý văn bản dài tốt → phù hợp viết tài liệu.
- Agentic Assistant được thiết kế để quét toàn bộ repository, hiểu cấu trúc đa tệp → phù hợp refactor xuyên file.
- Inline Assistant chỉ cần context cục bộ tại dòng lỗi → nhanh, nhẹ, chính xác.

---

### Nhược điểm của 2 phương án còn lại

#### Phương án A (Web Chat cho cả 3 tác vụ)
- **Context Switching nghiêm trọng:** Phải liên tục sao chép mã từ IDE → trình duyệt → dán kết quả ngược lại IDE, gây gián đoạn luồng tư duy liên tục.
- **Năng suất thấp cho Refactor:** Khi sửa 4 tệp phụ thuộc lẫn nhau, phải copy từng tệp riêng lẻ, dễ bị thiếu đồng bộ, khó theo dõi thay đổi toàn cục.
- **Không tận dụng IDE:** Mất hoàn toàn các tính năng như gợi ý mã nguồn (intellisense), kiểm tra lỗi biên dịch tức thì vốn có trong IDE.
- **Rủi ro sai sót:** Khi dán ngược mã từ Web Chat về IDE, có thể ghi đè nhầm nội dung, mất định dạng, hoặc thiếu import.

#### Phương án B (Inline Code Assistant cho cả 3 tác vụ)
- **Không phù hợp viết tài liệu:** Inline Assistant được tối ưu cho hoàn thành mã nguồn (code completion), không phải soạn thảo văn bản Markdown dài → chất lượng tài liệu kém, dễ thiếu cấu trúc.
- **Ngữ cảnh hẹp cho Refactor:** Inline Completion chỉ nhìn thấy vài dòng xung quanh con trỏ, không thể nắm bắt toàn bộ cấu trúc lớp Book trên 4 tệp cùng lúc → dễ gây lỗi không nhất quán giữa các tệp (ví dụ: sửa Book.java nhưng quên sửa BookRepository.java).
- **Thiếu khả năng phân tích nghiệp vụ:** Không thể đặt câu hỏi, thảo luận hoặc yêu cầu giải thích như Web Chat → hạn chế khi cần thiết kế giải pháp phức tạp.
