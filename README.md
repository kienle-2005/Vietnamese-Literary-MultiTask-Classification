# Vietnamese-Literary-MultiTask-Classification

Multi-Task Classification of Vietnamese Literary Works using PhoBERT for Genre, Literary Period, and Theme Prediction.

## Giới thiệu

Dự án xây dựng mô hình **học đa nhiệm (Multi-Task Learning)** dựa trên **PhoBERT** để dự đoán đồng thời 3 thuộc tính của một tác phẩm văn học Việt Nam:

- **Genre**: thể loại
- **Period**: thời kỳ văn học
- **Theme**: chủ đề

Dự án so sánh mô hình PhoBERT đa nhiệm với các baseline TF-IDF truyền thống.

## Dataset

| Cột | Mô tả |
|---|---|
| `id` | Mã tác phẩm |
| `title` | Tên tác phẩm |
| `author` | Tác giả |
| `year` | Năm sáng tác |
| `description` | Mô tả / tóm tắt |
| `genre` | Thể loại |
| `period` | Thời kỳ văn học |
| `theme` | Chủ đề |
| `source` | Nguồn dữ liệu |

**Nhãn Theme (5 lớp):**
1. Tình yêu nước và dân tộc
2. Chiến tranh và cách mạng
3. Thiên nhiên và quê hương
4. Tình yêu và gia đình
5. Con người và xã hội

## Phương pháp

| Mô hình | Mô tả |
|---|---|
| Baseline 1 | TF-IDF + Logistic Regression |
| Baseline 2 | TF-IDF + SVM |
| Mô hình chính | PhoBERT + Multi-Task Learning |

Demo: giao diện **Streamlit**.

## Cấu trúc dự án

```
Vietnamese-Literary-MultiTask-Classification/
├── data/          # Dữ liệu
├── notebooks/     # Thử nghiệm (EDA, preprocessing, baseline, PhoBERT)
├── src/           # Code chính thức
├── configs/       # Cấu hình
├── results/       # Kết quả thực nghiệm
├── reports/       # Báo cáo
├── demo/          # Ứng dụng Streamlit
├── README.md
└── README_DEV.md  # Hướng dẫn cho thành viên phát triển
```

## Tiến độ

- [ ] Dataset & gắn nhãn
- [ ] EDA
- [ ] Preprocessing
- [ ] Baseline (TF-IDF + LR / SVM)
- [ ] PhoBERT
- [ ] Multi-Task Learning
- [ ] Evaluation
- [ ] Demo (Streamlit)
- [ ] Final Report

## Thành viên

| Vai trò | Phụ trách |
|---|---|
| Dataset & Annotation | Thu thập, gắn nhãn, chia train/val/test |
| EDA & Preprocessing | Thống kê, làm sạch, tiền xử lý |
| Baseline Models | TF-IDF + LR, TF-IDF + SVM |
| PhoBERT + Evaluation + Demo | PhoBERT, Multi-Task, đánh giá, Streamlit |

## Đóng góp

Xem quy định Git, branch, notebook và commit tại [README_DEV.md](README_DEV.md).

## License

Xem [LICENSE](LICENSE).
