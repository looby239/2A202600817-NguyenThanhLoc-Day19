# Phân tích ngắn gọn về chi phí (Token usage & Time) khi xây dựng đồ thị
Họ Tên: Nguyễn Thành Lộc - 2A202600817

**1. Thời gian (Time):**
*   **Flat RAG:** Hoạt động cực kỳ nhanh nhạy. Chỉ tốn khoảng vài giây để nhúng (Embedding) toàn bộ 70 văn bản và lưu vào cơ sở dữ liệu vector.
*   **GraphRAG:** Quá trình xây dựng đồ thị tri thức (Knowledge Graph) tốn rất nhiều thời gian (từ vài phút đến hơn chục phút). Lý do là vì ở bước trích xuất thực thể (Entity Extraction), hệ thống phải gọi LLM duyệt qua từng đoạn (chunk) của 70 văn bản để bóc tách chủ ngữ, vị ngữ và quan hệ.

**2. Chi phí Token (Token usage):**
*   **Flat RAG:** Gần như không tốn token của LLM ở bước khởi tạo Indexing, mà chỉ sử dụng các mô hình Embedding nội bộ (như `all-MiniLM-L6-v2`) hoàn toàn miễn phí hoặc cực rẻ.
*   **GraphRAG:** Xây dựng đồ thị tiêu tốn một lượng token khổng lồ. Quá trình trích xuất 70 văn bản đã tạo ra số lượng prompt lên tới hàng trăm nghìn token (trong log chạy có lúc đã chạm ngưỡng Rate Limit 200.000 tokens/phút của OpenAI).

**3. Kết luận tổng quan:**
GraphRAG rất đắt đỏ về mặt chi phí API (Token usage) và chậm chạp ở khâu xây dựng dữ liệu ban đầu (Build time) so với Flat RAG. Tuy nhiên, sự đánh đổi này mang lại một hệ thống truy xuất cực kỳ chất lượng. GraphRAG giải quyết triệt để lỗi "ảo giác" (hallucination) thường gặp ở Flat RAG khi đối mặt với các câu hỏi phức tạp yêu cầu tổng hợp ngữ cảnh và móc nối thông tin qua lại giữa nhiều thực thể khác nhau.
