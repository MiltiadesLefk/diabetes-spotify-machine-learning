# 🧠 Machine Learning on Datasets

**Author:** Miltiadis Lefkopoulos  

---

## 📊 Overview
This assignment consists of **two parts**:

1. **Supervised Learning** – Predicting diabetes using clinical data 🩺.  
2. **Unsupervised Learning** – Clustering music tracks to build a recommendation system 🎵.  

The assignment was implemented in **Python** using **Google Colab**, with libraries such as `pandas`, `numpy`, `scikit-learn`, and `matplotlib`.

---

## Part I – Supervised Learning: Diabetes Prediction 🩺

### Dataset
- **File:** `datasets\diabetes.csv`  
- **Records:** 768 patients  
- **Features:**
  1. 🤰 Pregnancies  
  2. 🍬 Glucose  
  3. 💓 Blood Pressure  
  4. 🩹 Skin Thickness  
  5. 💉 Insulin  
  6. ⚖️ BMI  
  7. 🧬 Diabetes Pedigree Function  
  8. 🎂 Age  
  9. ✅ Outcome (0 = Negative, 1 = Positive)

### Steps
1. 🗂️ Load the dataset into a **pandas DataFrame**.  
2. 📈 Describe the dataset (`df.describe()`) and create **histograms** for all features. Use **bar plot** for `Outcome`.  
3. 🔍 Visualize the relationship between **Glucose** and diabetes prevalence.  
4. 🔢 Split data into inputs (`X`) and targets (`y`), then into **train (70%) and validation (30%) sets** using `random_state=0`.  
5. 📏 Normalize the data to `[0,1]` using `MinMaxScaler`.  
6. 🤖 Train a **Logistic Regression** classifier and evaluate **accuracy** on the test set.  
7. 🌟 Plot **feature importance** and report the **top 3 features**.  
8. ⚖️ Discuss which type of misclassification is more critical (false positive vs false negative) in diabetes prediction.

---

## Part II – Unsupervised Learning: Music Track Clustering 🎵

### Dataset
- **File:** `datasets\spotify.csv`  
- **Spotify Dataset** – Contains 125 music tracks with 21 numerical features.  
- **Preprocessing:** Removed identifiers and metadata (Track ID, Artists, Album Name, Track Name, Genres).

### Steps
1. 🗂️ Load the dataset into a DataFrame.  
2. 📏 Normalize numerical features to `[0,1]` using `MinMaxScaler`.  
3. 🎯 Apply **K-Means clustering** (`k=9`).  
4. 📊 For each cluster, calculate the **dominant genre percentage** and create a **bar plot**.  
5. 🎵 Select one track and identify its **cluster**.  
6. 🔍 Recommend the **Top-3 most similar tracks** based on **Euclidean distance** within the same cluster.  
7. 📝 Evaluate how well the recommended tracks match the selected track.

---

## 🛠️ Libraries Used
- `pandas`  
- `numpy`  
- `matplotlib` / `seaborn`  
- `scikit-learn`  

---

## 📚 References
- [Scikit-Learn Logistic Regression](https://scikit-learn.org/1.5/modules/generated/sklearn.linear_model.LogisticRegression.html)  
- [Scikit-Learn K-Means](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)  
