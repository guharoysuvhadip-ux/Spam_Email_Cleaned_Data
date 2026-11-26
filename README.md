# Spam Email Cleaned Data
This Google Colab notebook cleans a spam/ham email dataset, explores it, and trains three models to classify emails as spam or ham. 🛡️
# 🧹1. Data Cleaning
• 📂 Uploads spam_Emails_data.csv through Colab and loads it with pandas.
• 🔎 Inspects it with head(), tail(), shape, info() and describe().
• ❓ Checks missing values and duplicates.
• 💾 Saves the result as spam_Email_cleaned_data.csv.
• ⚠️ df.drop_duplicates() is run but never assigned back to df, so duplicates are not actually removed from the saved file.
# 📚2. Libraries
• 🐼 pandas and numpy for data.
• 📊 matplotlib and seaborn for charts.
• 🤖 scikit-learn for splitting data and modelling.
• 🧰 LinearRegression, r2_score and mean_absolute_error are imported but never used.
# 🔬3. Exploratory Data Analysis
• 📏 The dataset has 193,852 rows with two columns: label (Spam/Ham) and text.
• 🍩 It draws a donut chart and a count plot of the class split, using a muted blue and mauve palette.
• 🐞 An earlier count-plot cell has invalid arguments (blue='colors', order='labels', a missing ax) and would fail. The corrected version is the cell after it.
• 📐 It adds a Length column (characters per email) and plots Plotly histograms of length, overall and by class.
• 🔢 It converts the labels to numbers: Ham = 0, Spam = 1.
# ☁️4. Word Clouds
• 🔴 One word cloud for spam and one for ham.
• 🚫 Uses standard stopwords, up to 1,500 words, and the “twilight” colour map.
• 👀 This shows at a glance which words dominate each class.
# 🎒5. Bag of Words
• 🔤 CountVectorizer turns each email into word counts, giving 500,886 features.
• ✂️ Train/test split is 70/30 (135,696 training rows, 58,156 test rows, random_state=100).
🏋️ 6. Model Training and Results
Model
Accuracy
Precision
Recall
F1
🧠 MLP neural network (100, 50)
0.98
0.96
0.99
0.98
📘 Multinomial Naive Bayes
0.963
0.980
0.941
0.960
📙 Bernoulli Naive Bayes
0.891
0.838
0.952
0.892
• 🏆 The MLP scores best overall but took about 8 minutes, and the log shows its training was interrupted by the user before it fully converged.
• ⚡ Multinomial Naive Bayes trains in about a third of a second, is nearly as accurate, and has the highest precision, so it blocks the fewest legitimate emails.
• 📉 Bernoulli Naive Bayes is the weakest, with the lowest precision.
# 📈7. Evaluation Charts
• 🟦 Three side-by-side confusion matrices (Ham/Spam, actual vs predicted).
• 🟩 A metric-comparison heatmap of accuracy, precision, recall and F1 for all three models.
💡 Things Worth Knowing
• 🧪 CountVectorizer is fitted on all the data before the split, which is slightly optimistic. Splitting first would be safer.
• ⚖️ The split isn’t stratified, though the classes are close to balanced (about 47% spam).
• 🔁 The duplicate removal mistake means any duplicates are still in the data the models see.



Model
Accuracy
Precision
Recall
F1
🧠 MLP neural network (100, 50)
0.98
0.96
0.99
0.98
📘 Multinomial Naive Bayes
0.963
0.980
0.941
0.960
📙 Bernoulli Naive Bayes
0.891
0.838
0.952
0.892
