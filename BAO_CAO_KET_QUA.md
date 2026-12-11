# Báo cáo kết quả – Buổi 8 / Week 7 (UET.AI2010)

**Ngày chạy:** 11/12/2026  
**Môi trường:** Python 3 + numpy, pandas, scikit-learn, matplotlib  

Đã chạy toàn bộ mã nguồn trong thư mục `code/` từ thư mục gốc. Tất cả script chạy thành công, không lỗi.

---

## 1. Linear Regression (`01_linreg.py`)
- Hệ số: `[0.88, -0.27]` (giờ học, số buổi vắng)
- Chặn: `1.6`
- RMSE: `0.71` | R²: `0.897`
- Dự đoán điểm (6 giờ học, vắng 1 buổi): **6.6**

## 2. Gradient Descent (`02_gradient_descent.py`)
- Epoch 0: MSE = 30.053
- Epoch 500: MSE = 0.654
- Epoch 1000–1500: MSE ≈ 0.652
- Kết quả: **w = 0.873**, **b = 0.915**

## 3. Logistic Regression (`03_logistic.py`)
- Accuracy: **0.867**
- Xác suất đậu theo giờ học:
  - 1 giờ → 0.004
  - 2 giờ → 0.023
  - 3 giờ → 0.131
  - 4 giờ → 0.492
  - 6 giờ → **0.976**

## 4. KNN từ đầu (`04_knn_scratch.py`) – Iris
- Accuracy (k=5): **0.978**

## 5. Decision Tree (`05_tree.py`) – Iris
- Accuracy: **0.933**
- Cây quyết định (rút gọn):
```
|--- rong_canh <= 0.70
|   |--- class: 0
|--- rong_canh >  0.70
|   |--- rong_canh <= 1.55
|   |   |--- dai_canh <= 4.95 → class: 1
|   |   |--- dai_canh >  4.95 → class: 2
|   |--- rong_canh >  1.55
|   |   |--- dai_canh <= 4.85 → class: 1
|   |   |--- dai_canh >  4.85 → class: 2
```

## 6. K-Means từ đầu (`06_kmeans_scratch.py`)
- Số vòng lặp: **8**
- Tâm cụm (thu nhập, điểm chi tiêu):
  ```
  [[29.0, 73.5],
   [60.3, 49.0],
   [88.3, 24.9]]
  ```
- Kích thước cụm: **[50, 60, 40]**

## 7. Q-Learning (`07_qlearning.py`)
Chính sách học được (lưới 4×4):
```
v v > v
v v X v
v v v v
> > > G
```

## 8. Perceptron (`08_perceptron.py`)
- **AND**: w=[0.2 0.1], b=-0.2, accuracy=**1.00**
- **OR**:  w=[0.1 0.1], b=0.0,  accuracy=**1.00**
- **XOR**: w=[-0.1 0.0], b=0.1, accuracy=**0.50** (không tách tuyến tính)

## 9. Forward – Backward (`09_forward_backward.py`)
```
h = [0.646 0.668]  p = 0.542  L = 0.21
dL/dW2 = [-0.147 -0.152]
dL/dW1 =
 [[-0.036  0.025]
 [-0.     0.   ]]
```

## 10. MLP từ đầu (`10_mlp_scratch.py`)
Loss giảm dần:
- 0 → 0.2749
- 1000 → 0.0135
- 2000 → 0.0023
- 5000 → **0.0006**
- Dự đoán: **[0.02, 0.98, 0.98, 0.03]**

## 11. So sánh mô hình trên moons (`11_moons.py`)
| Mô hình          | Train  | Test   |
|------------------|--------|--------|
| Logistic         | 0.854  | 0.908  |
| k-NN (k=5)       | 0.929  | **0.950** |
| Cây (depth=4)    | 0.904  | 0.908  |
| MLP (16,16)      | 0.925  | 0.942  |

## 12. MLP trên digits (`12_digits.py`)
- Số mẫu: 1797 | Đặc trưng: 64 | Lớp: 10
- Train acc: **1.0**
- Test acc: **0.976**

## 13. Convolution (Sobel) (`13_conv.py`)
- Ảnh 8×8 → feature map 6×6
```
[[-34 -22 -22  31  56   9]
 [-17 -35 -35  42  52   5]
 [ -5 -42 -42  30  46  14]
 [ -2 -17 -34 -18  26  35]
 [ -8  -5 -11 -41  -7  46]
 [-23 -21  -1 -26  -2  47]]
```

## 14. Regularization (`14_regularization.py`)
| Phương pháp              | Train  | Test   |
|--------------------------|--------|--------|
| Không điều chuẩn         | 0.906  | 0.850  |
| Weight decay (α=1)       | 0.883  | **0.858** |
| Early stopping           | 0.778  | 0.800  |

---

## Tóm tắt
- Tất cả 14 script chạy thành công.
- Các mô hình supervised đạt accuracy/R² tốt trên dữ liệu mẫu.
- Perceptron không học được XOR (đúng lý thuyết).
- Regularization giúp cải thiện generalization một chút trên moons.
- Q-Learning tìm được đường đi đến goal.

## Hướng dẫn đẩy lên GitHub
1. Tạo repository mới trên GitHub (ví dụ: `ai2010-week7` hoặc `buoi-8-ml`).
2. Trong thư mục này chạy:
   ```bash
   git init
   git add .
   git commit -m "Hoàn thành bài tập tuần 7 / buổi 8 - code + data + báo cáo kết quả"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```
3. (Tuỳ chọn) Thêm file `.gitignore` nếu cần (thường không cần vì không có file tạm lớn).

File báo cáo này (`BAO_CAO_KET_QUA.md`) đã sẵn sàng để đưa vào repo.
