# Mô hình LoRA tinh chỉnh – JapaneseChatAI

- **Mô hình nền (Base Model):** `Qwen/Qwen2.5-3B-Instruct`
- **Phương pháp tinh chỉnh:** LoRA (lượng tử hóa 4-bit NF4)
- **Model trên Hugging Face:** [buiminhphuong/JapaneseChatAI](https://huggingface.co/buiminhphuong/JapaneseChatAI/tree/main)
- **Notebook chạy thử trên Kaggle:** [code-chatbot-japaneseai](https://www.kaggle.com/code/bmp10042005p/code-chatbot-japaneseai)

## Cách sử dụng
Adapter LoRA được gắn vào mô hình gốc `Qwen/Qwen2.5-3B-Instruct` thông qua `PeftModel.from_pretrained(...)` trong notebook chatbot. Khi chạy trên Kaggle, cần gắn Model/Dataset tương ứng vào phần **Input** của notebook hoặc tải trực tiếp từ Hugging Face.
