# 📊 Final Exam — Matplotlib for Machine Learning

## 🧠 Instructions

- Use: `import matplotlib.pyplot as plt`, `import numpy as np`, `import pandas as pd` if needed
- Answer with:
  - **Code** (mandatory)
  - **Short explanation** (if necessary)
- Focus: clarity, correctness, and reasoning

---

## 🟢 Section A — Easy (Fundamental Understanding)

### 1. Basic Line Plot

Buatlah line plot dari data berikut:

```python
x = [1, 2, 3, 4]
y = [10, 20, 25, 30]
```

Tambahkan:

- Title: `"Simple Line Plot"`
- Label sumbu X dan Y

---

### 2. Multiple Line Plot

Plot 2 garis dalam satu grafik:

```python
x = [1, 2, 3, 4]
y1 = [10, 20, 30, 40]
y2 = [40, 30, 20, 10]
```

Tambahkan legend.

---

### 3. Scatter Plot

Buat scatter plot dari:

```python
x = [5, 7, 8, 7, 2]
y = [99, 86, 87, 88, 100]
```

---

### 4. Bar Chart

Visualisasikan data berikut menggunakan bar chart:

```python
categories = ['A', 'B', 'C']
values = [5, 7, 3]
```

---

### 5. Histogram

Buat histogram dari data:

```python
data = np.random.randn(1000)
```

Gunakan **20 bins**.

---

## 🟡 Section B — Medium (Applied Understanding)

### 6. Custom Styling

Buat line plot dari:

```python
x = np.linspace(0, 10, 100)
y = np.sin(x)
```

Tambahkan:

- Warna **merah**
- Garis **putus-putus**
- Marker **titik**

---

### 7. Subplots

Buat **2 subplot**:

- Plot pertama: `y = x²`
- Plot kedua: `y = √x`

Gunakan:

```python
x = np.linspace(1, 10, 100)
```

---

### 8. DataFrame Plot

Diberikan:

```python
df = pd.DataFrame({
    'A': [1, 2, 3, 4],
    'B': [4, 3, 2, 1]
})
```

Plot kedua kolom dalam satu grafik.

---

### 9. Annotating Data

Tambahkan anotasi pada **titik maksimum** dari:

```python
x = [1, 2, 3, 4]
y = [10, 50, 20, 30]
```

---

### 10. Custom Axis

Plot:

```python
x = np.arange(0, 5, 0.5)
y = x**2
```

Tambahkan:

- Limit sumbu X: **0–5**
- Limit sumbu Y: **0–25**

---

## 🔴 Section C — Hard (Analytical + ML Context)

### 11. Visualizing Model Prediction

Simulasikan:

```python
x = np.linspace(0, 10, 100)
y_true = 2 * x + 1
y_pred = 2 * x + 1 + np.random.randn(100)
```

Tampilkan:

- **Garis** untuk `y_true`
- **Scatter** untuk `y_pred`

---

### 12. Decision Boundary Visualization

Buat visualisasi sederhana **decision boundary**:

- Generate **2D data** (2 kelas)
- Plot menggunakan scatter
- Gunakan **warna berbeda** untuk tiap kelas

---

### 13. Loss Curve

Diberikan:

```python
epochs = range(1, 11)
loss = [0.9, 0.7, 0.5, 0.4, 0.35, 0.3, 0.28, 0.27, 0.26, 0.25]
```

Visualisasikan:

- **Loss vs Epoch**
- Tambahkan **grid**

---

### 14. Confusion Matrix Visualization

Diberikan matrix:

```python
cm = np.array([[50, 10],
               [5, 35]])
```

Tampilkan dalam bentuk **heatmap sederhana** menggunakan Matplotlib (**tanpa seaborn**).

---

### 15. Multi-Class Probability Plot

Simulasikan probabilitas output model:

```python
classes = ['A', 'B', 'C']
probs = [0.2, 0.5, 0.3]
```

Visualisasikan:

- Gunakan **bar chart**
- **Highlight** kelas dengan probabilitas tertinggi

---

## 📌 Evaluation Criteria (Strict)

| Aspect | Weight |
|---|---|
| Code correctness | 40% |
| Visualization logic | 25% |
| Readability | 15% |
| ML relevance | 20% |

---

## 🎯 Objective

Jika kamu mampu menyelesaikan:

- **≥ 80% benar** → siap masuk tahap visualisasi ML lebih lanjut *(seaborn, plotly, model diagnostics)*
- **≥ 90% benar** → sudah masuk level **junior ML engineer** *(visualization skill solid)*
