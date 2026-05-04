🚀 Hướng dẫn Cài đặt & Sử dụng
1. Cài đặt các thư viện cần thiết
Đảm bảo bạn đã cài đặt các thư viện Deep Learning và NLP Tiếng Việt:

Bash
pip install torch transformers datasets pyvi demoji wordcloud deep-translator accelerate gradio sklearn matplotlib seaborn

2. Huấn luyện mô hình (Training)
Mở file notebooks/NLP_VSMEC_Final.ipynb (Khuyến nghị chạy trên Google Colab với GPU).

Notebook sẽ tự động tải dataset tridm/UIT-VSMEC từ HuggingFace Hub, thực hiện EDA để phân tích sự mất cân bằng lớp và huấn luyện với bộ tối ưu AdamW.

Sau khi huấn luyện, các mô hình tốt nhất (checkpoints) sẽ được lưu lại. Vui lòng di chuyển chúng vào thư mục /models/ để tiện tái sử dụng.

3. Chạy Demo với Gradio
Mở file notebooks/VSMEC_Gradio_Demo.ipynb.

Đảm bảo trỏ đúng đường dẫn tới trọng số mô hình đã lưu trong thư mục models/.

Khởi chạy cell cuối cùng, một đường link chia sẻ (Public URL) từ Gradio sẽ được tạo ra cho phép bạn nhập câu tiếng Việt và xem biểu đồ/kết quả dự đoán cảm xúc trực quan.

📊 Đánh giá & Kết quả
Metric sử dụng chính: Macro F1-score (vì dữ liệu bị mất cân bằng mạnh).

Mô hình tận dụng sức mạnh của PhoBERT để trích xuất đặc trưng câu, sau đó truyền qua lớp BiLSTM giúp nắm bắt trình tự logic của bình luận mạng xã hội.

Chiến lược Warmup Linear Schedule và Focal Loss được tích hợp giúp mô hình hội tụ ổn định và cải thiện độ chính xác ở các lớp thiểu số.

Dự án là đồ án / bài tập nghiên cứu cá nhân về xử lý ngôn ngữ tự nhiên ứng dụng cho Tiếng Việt.
"""

with open("README.md", "w", encoding="utf-8") as f:
f.write(content)

print("File README.md created.")
