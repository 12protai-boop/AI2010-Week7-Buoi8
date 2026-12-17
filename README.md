# UET.AI2010 – Buổi 8 / Week 7: Mã nguồn và dữ liệu

Chạy từ thư mục gốc:

```bash
python code/01_linreg.py
# ... tương tự các file khác
```

**Yêu cầu:** Python 3, numpy, pandas, scikit-learn, matplotlib

`gen_data.py` sinh lại `data/diem_thi.csv`, `data/khach_hang.csv`, `data/iris.csv` (seed cố định).

## Cấu trúc

```
.
├── code/                 # 14 script minh họa các thuật toán ML
│   ├── 01_linreg.py
│   ├── 02_gradient_descent.py
│   ├── ...
│   └── 14_regularization.py
├── data/
│   ├── diem_thi.csv
│   ├── iris.csv
│   └── khach_hang.csv
├── gen_data.py
├── BAO_CAO_KET_QUA.md    # Báo cáo kết quả chạy toàn bộ
├── Buoi8_Chay_Lai_Ket_Qua.ipynb  # Notebook mã + output
└── README.md
```

## Kết quả chạy

Xem chi tiết trong file **[BAO_CAO_KET_QUA.md](BAO_CAO_KET_QUA.md)**.

Tóm tắt nhanh:
- Linear Regression R² ≈ 0.90
- KNN (Iris) accuracy 0.978
- Decision Tree accuracy 0.933
- MLP digits test accuracy 0.976
- Perceptron: AND/OR = 1.0, XOR = 0.5
- Tất cả script chạy không lỗi.

## Notebook kết quả

Mở `Buoi8_Chay_Lai_Ket_Qua.ipynb` để xem toàn bộ mã nguồn và output đã chạy.
