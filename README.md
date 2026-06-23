# LAB DAY 19: GraphRAG vs Flat RAG với Tech Company Corpus

Dự án này là hệ thống Retrieval-Augmented Generation (RAG) so sánh hiệu năng giữa hai phương pháp:
1. **Flat RAG**: Sử dụng Vector Database (`faiss-cpu`) và embeddings (`sentence-transformers`) để tìm kiếm văn bản liên quan.
2. **GraphRAG**: Xây dựng Knowledge Graph từ văn bản (trích xuất bằng Gemini API, dựng bằng `networkx`), sau đó tìm kiếm và duyệt đồ thị láng giềng 2-hop để làm ngữ cảnh.

## Cấu trúc thư mục

```text
.
├── .env                    # Chứa biến môi trường (OPENAI_API_KEY)
├── .env.example            # File mẫu chứa biến môi trường
├── main.py                 # Entry point của ứng dụng
├── README.md               # File tài liệu hướng dẫn
├── requirements.txt        # Các thư viện cần thiết
├── data/
│   └── dataset/            # Nơi chứa các file .txt corpus (giải nén từ dataset.zip)
├── outputs/                # Thư mục lưu kết quả tự động sinh
│   ├── analysis.md         # Phân tích chi phí thời gian và token
│   ├── evaluation.csv      # Bảng kết quả chạy 20 câu hỏi benchmark (nếu có)
│   ├── evaluation.md       # Bảng đánh giá định dạng Markdown
│   ├── graph.json          # Đồ thị lưu dạng Node-Link JSON
│   ├── knowledge_graph.png # Ảnh vẽ đồ thị (Top 50 nodes)
│   └── triples.json        # Cache triples trích xuất được
├── src/
│   ├── data_loader.py      # Module nạp dữ liệu
│   ├── entity_extractor.py # Module trích xuất thực thể
│   ├── evaluator.py        # Module đánh giá benchmark
│   ├── flat_rag.py         # Module Flat RAG
│   ├── graph_builder.py    # Module xây dựng đồ thị
│   ├── graph_rag.py        # Module Graph RAG
│   └── visualizer.py       # Module vẽ đồ thị
└── venv/                   # Môi trường ảo Python
```

## Hướng dẫn sử dụng

### 1. Tạo virtual environment và cài đặt thư viện

```bash
# Tạo môi trường ảo (ví dụ tên venv)
python -m venv venv

# Kích hoạt môi trường ảo (trên Windows)
venv\Scripts\activate

# Cài đặt các thư viện
pip install -r requirements.txt
```

### 2. Cấu hình biến môi trường

Copy file `.env.example` thành `.env` và điền khóa API OpenAI của bạn:
```bash
copy .env.example .env
```
Mở file `.env` và thay đổi `OPENAI_API_KEY=your_openai_api_key_here`

### 3. Chuẩn bị Dataset

Có hai cách:
- C1: Đặt file `dataset.zip` vào thư mục `data/` (ngang hàng `main.py` hoặc bên trong `data/`). Chương trình sẽ tự giải nén.
- C2: Đặt trực tiếp các file `.txt` vào thư mục `data/dataset/`.

### 4. Chạy chương trình

```bash
python main.py
```
Chương trình sẽ hiển thị Menu cho phép bạn:
1. Build toàn bộ pipeline (Trích xuất -> Dựng Graph -> Vẽ Graph -> Index Vector).
2. Chat thử với Flat RAG.
3. Chat thử với GraphRAG.
4. Chạy bộ 20 câu hỏi Benchmark và xuất `evaluation.csv`.
5. Thoát.

## Deliverables cần nộp
1. Source code thư mục dự án này.
2. `outputs/knowledge_graph.png`: Đồ thị đã vẽ.
3. `outputs/evaluation.csv`: Kết quả đánh giá.
4. **Phân tích ngắn gọn:** cột "note" trong evaluation.csv. Nhìn chung Flat RAG nhanh nhưng thiếu kết nối ngữ cảnh toàn cục, trong khi GraphRAG cho phép rút ra câu trả lời dựa trên các mối liên hệ phức tạp giữa các thực thể nhưng yêu cầu thời gian trích xuất và chi phí API.
