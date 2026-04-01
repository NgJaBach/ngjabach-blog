# ngjabach.blog — Content & Editorial Repository

Repo này chịu trách nhiệm **lưu trữ** và **soạn nội dung** cho https://ngjabach.blog — một blog cá nhân (có cộng tác với một số tác giả khác) về:

- Cuộc sống PhD / đời sống sinh viên & lab
- Kinh nghiệm làm nghiên cứu AI/ML
- Kiến thức AI/ML (từ nền tảng → chuyên sâu)

Mục tiêu của README này là để dùng như **bảng phân công viết bài**: mỗi bài = 1 dòng trong bảng, có `Author(s)` và `Link`; khi bài đã xuất bản thì đánh dấu **✅** ngay trong cột `Bài viết`.

---

## Cách dùng README như “bảng phân công”

### Quy ước đánh dấu ✅

- Mỗi hàng trong backlog tương ứng với **1 bài blog độc lập** (atomic topic).
- Khi bài đã publish: thêm **✅** ở đầu tiêu đề trong cột `Bài viết` và điền URL ở cột `Link`.
- `Author(s)` có thể là 1 người hoặc nhiều người (ngăn cách bằng dấu phẩy).

**Định nghĩa Done (✅):**
- Nội dung đã được chốt trong repo, và
- Đã xuất bản lên https://ngjabach.blog, và
- Có URL trong cột `Link`

### Quy trình làm bài (gợi ý để giữ tiến độ)

1. Chọn một bài trong backlog (phần “Master Roadmap” bên dưới) và điền `Author(s)`.
2. (Khuyến nghị) Tạo Issue/Task theo tiêu đề bài để thống nhất outline + deadline.
3. Viết bài theo template (xem mục “Template & quy ước bài viết”).
4. Review nội bộ (ít nhất 1 người đọc lại).
5. Sau khi publish: thêm ✅ vào tên bài và dán link bài.

### Khi cần thêm bài mới

- Thêm một dòng mới vào đúng phần trong “Master Roadmap”.
- Giữ tiêu đề đủ cụ thể (đúng tinh thần atomic topics).

---

## Template & quy ước bài viết

- Template chính: `templates/hermes-blog-v2.md`
- Gợi ý sử dụng:
  - Copy template → thay subtitle/abstract/cấu trúc mục.
  - Phần **Authors**: điền đầy đủ các đồng tác giả.
  - Một số metadata (title/date/tags) có thể do website xử lý (template có ghi chú) — ưu tiên làm theo template để tránh lệch format.

---

## Master Roadmap (Backlog)

> Mỗi gạch đầu dòng cấp cuối cùng trong roadmap bên dưới tương ứng **1 bài blog**.
> Bảng nào cũng có 3 cột: `Bài viết` / `Author(s)` / `Link`.

### Phần 1: Toán học nền tảng (Foundation)

#### Đại số tuyến tính (Linear Algebra)

| Bài viết | Author(s) | Link |
|---|---|---|
| Biểu diễn dữ liệu: Vector, Ma trận và Trực giác hình học. |  |  |
| Phép nhân ma trận và ý nghĩa biến đổi không gian. |  |  |
| Trị riêng và Vector riêng (Eigenvalues & Eigenvectors). |  |  |
| Phân tích suy biến (SVD - Singular Value Decomposition) và ứng dụng. |  |  |

#### Giải tích & Tối ưu hóa (Calculus & Optimization Methods)

| Bài viết | Author(s) | Link |
|---|---|---|
| Đạo hàm, Đạo hàm riêng và Gradient trong không gian nhiều chiều. |  |  |
| Thuật toán Gradient Descent: Cơ chế cốt lõi của ML. |  |  |
| Hành trình của Gradient Descent: Từ SGD đến Momentum. |  |  |
| Các thuật toán tối ưu hóa hiện đại: Adam vs RMSprop. |  |  |

#### Xác suất & Thống kê (Probability & Statistics)

| Bài viết | Author(s) | Link |
|---|---|---|
| Biến ngẫu nhiên và các phân phối phổ biến (Normal, Binomial). |  |  |
| Định lý Bayes trong Machine Learning. |  |  |
| Maximum Likelihood Estimation (MLE) vs Maximum A Posteriori (MAP). |  |  |

### Phần 2: Machine Learning Cổ điển (Classic ML)

#### Các khái niệm Cốt lõi

| Bài viết | Author(s) | Link |
|---|---|---|
| Bias - Variance Tradeoff: Căn bệnh Overfitting và Underfitting. |  |  |
| Kỹ thuật Cross-Validation và cách chia tập Train/Val/Test chuẩn xác. |  |  |
| Đánh giá mô hình Phân loại: Accuracy, Precision, Recall và F1-Score. |  |  |
| Đánh giá mô hình Phân loại: Hiểu sâu về ROC và AUC. |  |  |
| Regularization: L1 (Lasso) và L2 (Ridge) phạt mô hình như thế nào? |  |  |

#### Hồi quy & Phân loại cơ bản

| Bài viết | Author(s) | Link |
|---|---|---|
| Linear Regression: Giải nghiệm bằng Toán học vs Gradient Descent. |  |  |
| Logistic Regression: Biến con số thành xác suất. |  |  |
| K-Nearest Neighbors (KNN): Thuật toán “lười biếng”. |  |  |

#### Mô hình dạng cây & Ensemble Learning

| Bài viết | Author(s) | Link |
|---|---|---|
| Decision Tree: Tiêu chuẩn phân chia Gini và Entropy. |  |  |
| Random Forest: Sức mạnh của sự đám đông. |  |  |
| Gradient Boosting: Từ AdaBoost đến XGBoost và LightGBM. |  |  |

#### Support Vector Machine (SVM)

| Bài viết | Author(s) | Link |
|---|---|---|
| SVM cơ bản: Ý tưởng về Margin và Hard Margin. |  |  |
| SVM nâng cao: Soft Margin và phép màu của Kernel Trick. |  |  |

#### Học không có giám sát (Unsupervised Learning)

| Bài viết | Author(s) | Link |
|---|---|---|
| K-Means Clustering: Phân cụm dữ liệu. |  |  |
| PCA (Principal Component Analysis): Kỹ thuật giảm chiều dữ liệu. |  |  |

### Phần 3: Deep Learning Cơ bản (Neural Networks)

#### Nền tảng

| Bài viết | Author(s) | Link |
|---|---|---|
| Perceptron: Mô phỏng tế bào thần kinh sinh học. |  |  |
| Mạng nơ-ron truyền thẳng (Feedforward Neural Network - FNN) & MLP. |  |  |
| Giải phẫu thuật toán Lan truyền ngược (Backpropagation). |  |  |
| Vấn đề Vanishing/Exploding Gradient: Khái niệm và hệ quả. |  |  |
| Batch Normalization và Weight Initialization (He, Xavier). |  |  |

#### Series: Các hàm Activation (Hàm kích hoạt)

| Bài viết | Author(s) | Link |
|---|---|---|
| Tại sao cần phi tuyến? Giới thiệu Sigmoid và Tanh. |  |  |
| ReLU và các biến thể (Leaky ReLU, ELU, GELU). |  |  |

#### Series: Các hàm Loss (Hàm mất mát)

| Bài viết | Author(s) | Link |
|---|---|---|
| Các hàm Loss cho Regression: MSE, MAE, Huber Loss. |  |  |
| Các hàm Loss cho Classification: Cross-Entropy và Focal Loss. |  |  |

### Phần 4: Computer Vision (CV)

| Bài viết | Author(s) | Link |
|---|---|---|
| Biểu diễn ảnh số và các phép biến đổi ảnh cơ bản bằng OpenCV. |  |  |

#### Mạng tích chập (CNN)

| Bài viết | Author(s) | Link |
|---|---|---|
| Phép tính Convolution (Tích chập) và Pooling hoạt động ra sao? |  |  |
| Kiến trúc VGG: Sức mạnh của việc xếp chồng các block. |  |  |
| Kiến trúc ResNet: Khái niệm Residual Connection giải bài toán mạng sâu. |  |  |

#### Object Detection (Phát hiện vật thể)

| Bài viết | Author(s) | Link |
|---|---|---|
| Tổng quan Object Detection: Trường phái 1-stage vs 2-stage. |  |  |
| Họ R-CNN: Từ R-CNN, Fast R-CNN đến Faster R-CNN. |  |  |
| YOLO (You Only Look Once): Triết lý thiết kế (Có thể tách riêng bài cho YOLOv1, v3, v8). |  |  |
| Các hàm Loss trong Detection: IoU, GIoU, DIoU. |  |  |

#### Image Segmentation (Phân vùng ảnh)

| Bài viết | Author(s) | Link |
|---|---|---|
| Semantic Segmentation vs Instance Segmentation. |  |  |
| U-Net: Kiến trúc kinh điển cho phân vùng ảnh. |  |  |

### Phần 5: Natural Language Processing (NLP)

#### Tiền xử lý & Biểu diễn từ

| Bài viết | Author(s) | Link |
|---|---|---|
| Tokenization, Stemming và Lemmatization. |  |  |
| Biểu diễn từ cơ bản: TF-IDF. |  |  |
| Word Embeddings: Cấu trúc Word2Vec (CBOW và Skip-gram). |  |  |

#### Bài toán thực tế (Information Extraction)

| Bài viết | Author(s) | Link |
|---|---|---|
| Named Entity Recognition (NER): Nhận diện thực thể có tên. |  |  |
| Relation Extraction: Khai phá mối quan hệ. |  |  |
| Case study: Trích xuất thực thể và quan hệ từ văn bản lâm sàng (Clinical text). |  |  |

#### Chuỗi thời gian trong Text (RNNs)

| Bài viết | Author(s) | Link |
|---|---|---|
| RNN cơ bản và hạn chế bộ nhớ ngắn hạn. |  |  |
| LSTM (Long Short-Term Memory): Kiến trúc Cổng (Gates). |  |  |
| GRU (Gated Recurrent Unit): Phiên bản tối ưu của LSTM. |  |  |

#### Kỷ nguyên Transformer & LLMs

| Bài viết | Author(s) | Link |
|---|---|---|
| Cơ chế Self-Attention: Chìa khóa của Transformer. |  |  |
| Kiến trúc Transformer: Cắt nghĩa Encoder và Decoder. |  |  |
| BERT: Chuyên gia đọc hiểu ngữ cảnh hai chiều. |  |  |
| Kỹ thuật Prompt Engineering cơ bản và nâng cao để khai thác LLMs. |  |  |

### Phần 6: Graph Neural Networks (GNN)

#### Cơ sở về Đồ thị

| Bài viết | Author(s) | Link |
|---|---|---|
| Giới thiệu Graph: Node, Edge, Adjacency Matrix (Ma trận kề). |  |  |
| Vì sao CNN hay RNN không hoạt động tốt trên dữ liệu Đồ thị? |  |  |

#### Kiến trúc GNN

| Bài viết | Author(s) | Link |
|---|---|---|
| Tổng quan GNN: Message Passing Framework. |  |  |
| GCN (Graph Convolutional Networks): Lan truyền thông tin qua phổ đồ thị. |  |  |
| GAT (Graph Attention Networks): Đưa Attention Mechanism vào đồ thị. |  |  |
| GraphSAGE: Học biểu diễn đồ thị cho quy mô lớn. |  |  |

### Phần 7: Time Series & Âm thanh (Audio)

#### Time Series (Chuỗi thời gian)

| Bài viết | Author(s) | Link |
|---|---|---|
| Các thành phần của chuỗi thời gian: Trend, Seasonality, Noise. |  |  |
| Sử dụng LSTM/GRU cho bài toán dự báo chuỗi. |  |  |
| Các phương pháp thời gian (Temporal Methods) nâng cao: Temporal Convolutional Networks (TCN). |  |  |

#### Âm thanh (Audio Processing)

| Bài viết | Author(s) | Link |
|---|---|---|
| Xử lý tín hiệu số: Sampling rate và Biến đổi Fourier. |  |  |
| Biến âm thanh thành hình ảnh: Spectrogram và Mel-Spectrogram. |  |  |
| Trích xuất đặc trưng MFCC trong nhận dạng giọng nói. |  |  |

### Phần 8: Multimodal Models (Mô hình đa phương thức)

| Bài viết | Author(s) | Link |
|---|---|---|
| Tổng quan Multimodal Learning: Cơ chế kết hợp các loại dữ liệu (Early Fusion vs Late Fusion). |  |  |
| CLIP (Contrastive Language-Image Pre-training): Cách OpenAI nối Text và Image. |  |  |
| Case study kiến trúc chuyên sâu: Xây dựng mô hình đa phương thức trong Y tế (Kết hợp phương pháp Graph cho văn bản/ghi chú y tế và Temporal methods cho dữ liệu chuỗi thời gian). |  |  |

### Phần 9: Kỹ năng Engineering & Môi trường

| Bài viết | Author(s) | Link |
|---|---|---|
| Tư duy Object-Oriented Programming (OOP) trong thiết kế dự án Machine Learning. |  |  |
| Ảnh hưởng của Kiến trúc máy tính (Computer Architecture) và Hệ điều hành (OS) đến hiệu năng training model. |  |  |
| Data Visualization: Data driving decision - Làm chủ Tables, Graphs và Charts trong thuyết trình báo cáo. |  |  |

### Phần 10: Chuyện Sinh viên & Nhật ký cá nhân (Vibe riêng của blog)

#### Học tập tại Bách Khoa

| Bài viết | Author(s) | Link |
|---|---|---|
| Nghệ thuật “đăng ký tín” và những mùa xếp lịch thi kịch tính. |  |  |
| Kinh nghiệm ôn thi các môn đại cương: Vật lý đại cương II, Xác suất thống kê đại học. |  |  |

#### Lab & Nghiên cứu

| Bài viết | Author(s) | Link |
|---|---|---|
| Hành trình nghiên cứu tại Business AI Lab: Cách tìm idea và đặt tên paper. |  |  |

#### Cuộc sống thường ngày

| Bài viết | Author(s) | Link |
|---|---|---|
| Nhật ký chạy bộ: Cách thiết lập kỷ luật để đạt mục tiêu 500km/tháng. |  |  |
| Review trải nghiệm tham gia các giải chạy sinh viên (ví dụ: RUN WITH SEEE ngày 4/4/2026 tới). |  |  |
| Góc xả stress: Cùng hội anh em BDB (Bach, Tubel, AnVu, Namki) sinh tồn trong Diep.io. |  |  |
