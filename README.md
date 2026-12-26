# KannadaEmoNet
Emotion Recognition in Kannada Text Using a Hybrid CNN-XLM-RoBERTa Model
<div align="center">

# 🧠 KannadaEmoNet

### Emotion Recognition in Kannada Text Using a Hybrid CNN-XLM-RoBERTa Model

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/HuggingFace-Transformers-FFD21E?logo=huggingface&logoColor=black)
![Flask](https://img.shields.io/badge/Flask-Web%20App-000000?logo=flask&logoColor=white)
![Accuracy](https://img.shields.io/badge/Accuracy-94.29%25-brightgreen)
![Macro F1](https://img.shields.io/badge/Macro%20F1-91.83%25-blue)

**Type a Kannada sentence ✍️ and find out how it feels 😊😠😢😨😲😐**

</div>

---

## 🌟 What is this project?

KannadaEmoNet reads a **Kannada sentence** and predicts one of **six emotions**:

| 😊 Joy | 😠 Anger | 😢 Sadness | 😨 Fear | 😲 Surprise | 😐 Neutral |
|:---:|:---:|:---:|:---:|:---:|:---:|

It also shows a **confidence score** and the **top predictions** in a simple web page.

## ⚙️ How it works

```
Kannada sentence ➜ Tokenizer ➜ XLM-RoBERTa ➜ CNN layer ➜ Classifier ➜ Emotion 🎯
```

1. 🔤 The sentence is cleaned and split into small word pieces (tokens).
2. 🤖 **XLM-RoBERTa**, which already knows Kannada, understands each word in its context.
3. 🔍 A **CNN layer** (filters of width 2, 3 and 4) picks out the strongest emotion phrases.
4. 🎯 A final layer gives the probability of each emotion.

## 🏆 Results

Tested on **701 sentences** that were never used for training.

| 📊 Measure | Value |
|---|---|
| ✅ Accuracy | **94.29%** |
| ⭐ Macro F1-score | **91.83%** |

| Emotion | F1-score |
|---|---|
| 😊 Joy | 96.70% |
| 😠 Anger | 85.71% |
| 😢 Sadness | 83.48% |
| 😨 Fear | 97.84% |
| 😲 Surprise | 88.20% |
| 😐 Neutral | 99.03% |

<div align="center">

![Confusion matrix](results/xlmr/confusion_matrix.png)

</div>

## 📚 Dataset

**4,903 unique Kannada sentences**, one text file per emotion.

| Emotion | Sentences |
|---|---|
| 😊 Joy | 928 |
| 😠 Anger | 562 |
| 😢 Sadness | 401 |
| 😨 Fear | 972 |
| 😲 Surprise | 583 |
| 😐 Neutral | 1,457 |

- 🧹 The text is cleaned: Unicode, hidden characters, duplicates and sentences with two labels are removed.
- ✂️ Split: **3,501 training / 701 validation / 701 test** sentences.
- 🔒 Sentences that start with the same four words stay in the same split, so the test set is truly unseen.

## 🏋️ Training settings

- 🧊 XLM-RoBERTa base, bottom 9 of 12 layers frozen
- 💧 Dropout 0.5, label smoothing 0.2, class-weighted loss
- 🚀 AdamW, learning rate 1e-5 (XLM-RoBERTa) and 5e-5 (new layers), weight decay 0.05
- 📦 Batch size 16, maximum 64 tokens, 3 epochs, seed 42
- 💾 The model with the lowest validation loss is saved

## 📁 Project structure

```
KannadaEmoNet/
├── config.py          ⚙️ settings
├── data/              📚 raw text files and train/val/test CSV files
├── src/               🧠 preprocess.py, model.py, train.py, predict.py
├── app/               🌐 Flask web app (app.py, templates/index.html)
├── results/xlmr/      📊 report, confusion matrix, training curves
└── requirements.txt   📦 libraries
```

## ▶️ How to run

```bash
pip install -r requirements.txt
py -m src.train --backbone xlmr     # 🏋️ train the model (3 epochs)
py -m src.predict xlmr              # 🧪 quick test on sample sentences
py -m app.app                       # 🌐 start the web app
```

Then open 👉 **http://127.0.0.1:5000** and type a Kannada sentence.

> 📥 The trained model file is large, so it is not stored here. Download it from **[add your Google Drive link]** and place it in `saved_model/xlmr/`.

## 💡 Web app notes

- ⚠️ A low-confidence note appears when the top probability is below 60%.
- 🛟 If the text has no Kannada letters, or the model is not sure, the app shows neutral as a safe default.

## 🚧 Limitations

- The dataset is small, and the test sentences come from the same collection as the training sentences.
- Only sentence-level Kannada text and six emotions are supported. Sarcasm, mixed emotions and code-mixed text are not handled.

## 🔮 Future work

- 📈 A bigger and more varied dataset
- 🌍 Code-mixed Kannada-English text
- 🔎 Showing which words caused the emotion
- 📱 A mobile or voice version

## 👥 Team

🏫 Yenepoya Institute of Technology, Moodbidri, Department of Data Science
👨‍🏫 **Guide:** Dr. Manish Prajapati
👩‍💻 **Team:** Shalom Raj, Sukesha A, Sumukha M S, Tulasidas Arun Desai

<div align="center">

⭐ If you like this project, give it a star! ⭐

</div>
