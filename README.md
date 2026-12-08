# PHÂN LOẠI TIN GIẢ (FAKE NEWS DETECTION)

## 1. Giới thiệu đề tài

Đề tài nghiên cứu và thực nghiệm các mô hình học máy trong bài toán phân loại tin tức thành hai nhóm: Tin giả (Fake News) và Tin thật (True News).

## 2. Dữ liệu thực nghiệm

Bộ dữ liệu gồm hai tập:
- Fake.csv: Dữ liệu tin giả.
- True.csv: Dữ liệu tin thật.

**Link tải dữ liệu:**  
[Google Drive – Dữ liệu Fake News](https://drive.google.com/file/d/1o_lix3yCDQ3vfpa4qeWDWcFeQ1O7spRK/view?usp=drive_link)

## 3. Các mô hình sử dụng

- Logistic Regression
- Decision Tree
- Random Forest

## 4. Kết quả thực nghiệm

| Mô hình | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.9859 | 0.9838 | 0.9871 | 0.9855 |
| Decision Tree | 0.9963 | 0.9955 | 0.9968 | 0.9962 |
| Random Forest | 0.9895 | 0.9906 | 0.9877 | 0.9892 |

Mô hình Decision Tree đạt kết quả tốt nhất với F1-score là 0.9962.

## 5. Code thực nghiệm

File mã nguồn: [Fake_News_Detection_Experiment (1).ipynb](https://github.com/khanhlynguyenvh-dotcom/Phan-loai-tin-gia/blob/main/Fake_News_Detection_Experiment%20%281%29.ipynb)

Notebook được xây dựng bằng Python và có thể chạy trên Google Colab.
## 6. Công cụ sử dụng

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
  ### 6. Kết quả thực nghiệm

Các file kết quả thực nghiệm bao gồm bảng so sánh hiệu suất của ba mô hình và kết quả dự đoán trên tập dữ liệu kiểm tra.

[**Tải xuống kết quả thực nghiệm (ZIP)**](https://drive.google.com/file/d/1avT_tpaPWKgOUO85esfGZO9H2Bx0j_lu/view?usp=sharing)
