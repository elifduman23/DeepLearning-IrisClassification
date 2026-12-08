Az önce iç içe kod bloğu olduğu için kopyalama bozulmuştu; aşağıdaki bloğun sağ üstündeki **Kopyala** butonuna basıp doğrudan GitHub'daki `README.md` dosyana yapıştırabilirsin:

```markdown
# 🌸 DeepLearning-IrisClassification

[![Open in Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://www.kaggle.com/code/elifduman/iris-project?scriptVersionId=379758002)

[🇹🇷 Türkçe](#-türkçe) | [🇬🇧 English](#-english)

---

## 🇹🇷 Türkçe

### 📌 Proje Hakkında
Bu proje, klasik **Iris Çiçeği Veri Seti** üzerinde **Yapay Sinir Ağları (ANN)** kullanarak çok sınıflı sınıflandırma (multi-class classification) gerçekleştirmek amacıyla geliştirilmiştir. Model, çiçeğin çanak (sepal) ve taç (petal) yaprak ölçülerine bakarak hangi Iris türüne ait olduğunu tahmin eder.

### 📊 Veri Seti
* **Örnek Sayısı:** 150
* **Özellikler (4 Girdi):** `SepalLengthCm`, `SepalWidthCm`, `PetalLengthCm`, `PetalWidthCm`
* **Hedef Sınıflar (3 Çıktı):** `Iris-setosa`, `Iris-versicolor`, `Iris-virginica`

### ⚙️ Veri Ön İşleme Adımları
1. Model için gereksiz olan `Id` sütunu veri setinden çıkarıldı.
2. Kategorik hedef değişken (`Species`), `LabelEncoder` ile sayısal etiketlere (`0, 1, 2`) dönüştürüldü.
3. Veri seti `%80 Eğitim` ve `%20 Test` olacak şekilde bölündü (`train_test_split`, `random_state=60`).
4. Özellikler `StandardScaler` ile ölçeklendirildi (`fit_transform` yalnızca eğitim setine uygulandı).

### 🧠 Model Mimarisi (Keras / TensorFlow)
Toplam **515 eğitilebilir parametreye** sahip `Sequential` model:
* **Giriş / 1. Gizli Katman:** 16 nöron, `ReLU` (`input_dim=4`)
* **2. Gizli Katman:** 16 nöron, `ReLU`
* **3. Gizli Katman:** 8 nöron, `ReLU`
* **Çıkış Katmanı:** 3 nöron, `Softmax` (`kernel_initializer='uniform'`)
* **Optimizasyon:** `Adam`
* **Kayıp Fonksiyonu (Loss):** `sparse_categorical_crossentropy`
* **Eğitim Parametreleri:** `epochs=80`, `batch_size=8`, `validation_split=0.2`

### 📈 Model Sonuçları

| Metrik | Accuracy (Doğruluk) | Loss (Kayıp) |
| :--- | :---: | :---: |
| **Eğitim (Training)** | `%98.96` | `0.0251` |
| **Doğrulama (Validation)** | `%100.00` | `0.0700` |
| **Test** | `%93.33` | `0.3177` |

#### Confusion Matrix (30 Test Örneği — 28 Doğru, 2 Yanlış)

| Gerçek \ Tahmin | Iris-setosa | Iris-versicolor | Iris-virginica |
| :--- | :---: | :---: | :---: |
| **Iris-setosa** | 13 | 0 | 0 |
| **Iris-versicolor** | 0 | 9 | 1 |
| **Iris-virginica** | 0 | 1 | 6 |

### 🛠️ Kullanılan Teknolojiler
* Python
* TensorFlow & Keras
* Scikit-learn
* NumPy & Pandas
* Matplotlib & Seaborn

---

## 🇬🇧 English

### 📌 About the Project
This project implements a multi-class classification model using an **Artificial Neural Network (ANN)** on the classic **Iris Flower Dataset**. Based on sepal and petal measurements, the model predicts the species of the iris flower.

### 📊 Dataset
* **Samples:** 150
* **Features (4 Inputs):** `SepalLengthCm`, `SepalWidthCm`, `PetalLengthCm`, `PetalWidthCm`
* **Target Classes (3 Outputs):** `Iris-setosa`, `Iris-versicolor`, `Iris-virginica`

### ⚙️ Data Preprocessing
1. Dropped the irrelevant `Id` column.
2. Encoded the categorical target column (`Species`) into numerical labels (`0, 1, 2`) using `LabelEncoder`.
3. Split the dataset into `80% Training` and `20% Testing` (`train_test_split`, `random_state=60`).
4. Scaled features using `StandardScaler` (fitted only on the training set to prevent data leakage).

### 🧠 Model Architecture (Keras / TensorFlow)
`Sequential` model with **515 trainable parameters**:
* **Input / Hidden Layer 1:** 16 units, `ReLU` (`input_dim=4`)
* **Hidden Layer 2:** 16 units, `ReLU`
* **Hidden Layer 3:** 8 units, `ReLU`
* **Output Layer:** 3 units, `Softmax` (`kernel_initializer='uniform'`)
* **Optimizer:** `Adam`
* **Loss Function:** `sparse_categorical_crossentropy`
* **Training Parameters:** `epochs=80`, `batch_size=8`, `validation_split=0.2`

### 📈 Results

| Metric | Accuracy | Loss |
| :--- | :---: | :---: |
| **Training** | `98.96%` | `0.0251` |
| **Validation** | `100.00%` | `0.0700` |
| **Test** | `93.33%` | `0.3177` |

#### Confusion Matrix (30 Test Samples — 28 Correct, 2 Misclassified)

| Actual \ Predicted | Iris-setosa | Iris-versicolor | Iris-virginica |
| :--- | :---: | :---: | :---: |
| **Iris-setosa** | 13 | 0 | 0 |
| **Iris-versicolor** | 0 | 9 | 1 |
| **Iris-virginica** | 0 | 1 | 6 |

### 🛠️ Tech Stack
* Python
* TensorFlow & Keras
* Scikit-learn
* NumPy & Pandas
* Matplotlib & Seaborn

```
