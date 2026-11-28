# JapaneseChatAI – Trợ lý AI hỗ trợ luyện giao tiếp tiếng Nhật

Hệ thống chatbot hỗ trợ người Việt học và luyện giao tiếp tiếng Nhật, kết hợp tinh chỉnh mô hình ngôn ngữ bằng **LoRA (4-bit NF4)** trên nền `Qwen/Qwen2.5-3B-Instruct` và cơ chế **RAG** tra cứu từ vựng chuyên ngành Công nghệ thông tin.

## 1. Chức năng chính
- Hướng dẫn luyện giao tiếp tiếng Nhật theo từng chủ đề, giải thích dễ hiểu bằng tiếng Việt.
- Cung cấp câu tiếng Nhật, Romaji và nghĩa tiếng Việt; hỗ trợ sửa lỗi ngữ pháp và cách diễn đạt.
- Duy trì ngữ cảnh hội thoại và ghi nhớ thông tin người dùng đã chia sẻ trong phiên chat.
- Tra cứu từ vựng chuyên ngành IT qua RAG (`intfloat/multilingual-e5-small`) khi câu hỏi có cụm từ kích hoạt (`"từ vựng chuyên ngành it"`, `"chuyên ngành công nghệ thông tin"`).
- Giao diện trò chuyện trực tuyến dạng streaming xây dựng bằng Gradio.

## 2. Kiến trúc & Công nghệ sử dụng
- **Mô hình nền (Base Model):** `Qwen/Qwen2.5-3B-Instruct`
- **Fine-tuning & Quantization:** LoRA với lượng tử hóa 4-bit NF4 (`bitsandbytes`, `peft`)
- **Mô hình Embedding (RAG):** `intfloat/multilingual-e5-small` (`sentence-transformers`)
- **Giao diện người dùng:** Gradio
- **Môi trường thực nghiệm:** Kaggle Notebook (GPU)

## 3. Cấu trúc Repository
- `chatbot/code chạy mô hình.ipynb`: Notebook tải model, gắn LoRA adapter, chạy RAG và khởi chạy giao diện Gradio.
- `model/README.md`: Thông tin mô hình LoRA đã tinh chỉnh và đường dẫn tải trên Hugging Face.
- `data/training/`: Dữ liệu hội thoại huấn luyện (`chao_hoi.json`, `cong_so.json`, `di_chuyen.json`, `mon_an.json`, `mua_sam.json`, `nho_va.json`).
- `data/RAG/tu_vung_chuyen_nganh_RAG.txt`: Kho dữ liệu từ vựng chuyên ngành IT phục vụ RAG.
- `data/evaluation/evaluation_data.json`: Bộ dữ liệu dùng để đánh giá mô hình.

## 4. Mô hình & Cách chạy trên Kaggle
- **LoRA Adapter trên Hugging Face:** [buiminhphuong/JapaneseChatAI](https://huggingface.co/buiminhphuong/JapaneseChatAI/tree/main)
- **Notebook chạy thử trên Kaggle:** [code-chatbot-japaneseai](https://www.kaggle.com/code/bmp10042005p/code-chatbot-japaneseai)

### Các bước chạy lại trên Kaggle
1. Mở notebook trên Kaggle và cài đặt thư viện cần thiết (`%pip install -U "bitsandbytes>=0.46.1"` cùng các thư viện `torch`, `transformers`, `peft`, `sentence-transformers`, `gradio`, `numpy`).
2. Gắn (**Add Input**) mô hình LoRA adapter và file dữ liệu từ vựng `tu_vung_chuyen_nganh_RAG.txt` vào notebook, sau đó kiểm tra lại đường dẫn `ADAPTER_PATH` và `VOCAB_FILE` trong code.
3. Chạy lần lượt các cell để nạp mô hình, khởi tạo embedding cho RAG và mở giao diện Gradio.
