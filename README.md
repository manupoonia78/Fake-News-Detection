<!-- README crafted with an animated SVG kit: pure SVG + CSS, no JavaScript, so it renders on GitHub. -->
<div align="center">

<a href="https://manupoonia78.github.io/#Fake-News-Detection"><img src=".github/assets/banner.svg" width="100%" alt="Fake News Detection: Classifying LIAR statements as true or false with classic NLP."></a>

<br>

  <a href="#-quick-start"><img src=".github/assets/btn-start.svg" height="48" alt="Try a prediction"></a>
  <a href="#-how-it-works"><img src=".github/assets/btn-how.svg" height="48" alt="Pipeline"></a>

<br><br>

<img src="https://img.shields.io/github/languages/top/manupoonia78/Fake-News-Detection?style=flat-square&color=FBBF24&labelColor=0B1118" alt="Top language">
<img src="https://img.shields.io/github/last-commit/manupoonia78/Fake-News-Detection?style=flat-square&color=FBBF24&labelColor=0B1118" alt="Last commit">
<img src="https://img.shields.io/github/stars/manupoonia78/Fake-News-Detection?style=flat-square&color=FBBF24&labelColor=0B1118" alt="Stars">
<img src="https://img.shields.io/github/license/manupoonia78/Fake-News-Detection?style=flat-square&color=FBBF24&labelColor=0B1118" alt="License">

</div>

<h3 align="center">Type a statement. Get a verdict and a truth probability, from classifiers trained on the LIAR benchmark.</h3>

## 🧭 How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0B1118','primaryTextColor':'#F0F6FC','primaryBorderColor':'#FBBF24','secondaryColor':'#111A24','tertiaryColor':'#0B1118','lineColor':'#F87171','textColor':'#8B949E','fontFamily':'ui-monospace,SFMono-Regular,Menlo,monospace','fontSize':'14px','clusterBkg':'#0B111800','clusterBorder':'#FBBF24','edgeLabelBackground':'#0B1118'}}}%%
flowchart LR
  D[("LIAR dataset<br/>12.8k PolitiFact statements")] --> P["DataPrep.py<br/>6 labels → True / False"]
  P --> F["FeatureSelection.py<br/>counts · TF-IDF · n-grams"]
  F --> C["classifier.py<br/>NB · LogReg · SVM · SGD · Random Forest"]
  C --> G["GridSearch +<br/>learning curves"]
  G --> S[("final_model.sav")]
  S --> Q["prediction.py<br/>your statement → verdict + probability"]
```

- **Data:** the LIAR benchmark (Wang, ACL 2017). The six PolitiFact ratings are collapsed to **True / False**, using only the statement text.
- **Features:** bag-of-words counts, TF-IDF and n-grams, with word2vec embeddings explored in `FeatureSelection.py`.
- **Models:** Naive Bayes, Logistic Regression, linear SVM, SGD and Random Forest, compared on F1 with k-fold CV and tuned with grid search. The best pipeline is pickled to `final_model.sav`.

## 🚀 Quick start

```bash
git clone https://github.com/manupoonia78/Fake-News-Detection.git && cd Fake-News-Detection
pip install scikit-learn numpy scipy nltk
python prediction.py
# Please enter the news text you want to verify: ...
```

<details>
<summary><b>📊 The LIAR dataset</b></summary>
<br>

William Yang Wang, *"Liar, Liar Pants on Fire": A New Benchmark Dataset for Fake News Detection*, ACL 2017. Each statement comes with its label (true, mostly-true, half-true, barely-true, false, pants-fire), subject, speaker, job title, state, party, credit history and context. This project uses the statement and a binary label; the other fields are a natural next step.

<p align="center"><img src="images/ProcessFlow.PNG" width="80%" alt="Process flow"></p>

</details>

**License:** [Apache 2.0](LICENSE).

---

<div align="center">

<a href="https://manupoonia78.github.io/"><img src=".github/assets/btn-portfolio.svg" height="48" alt="Interactive portfolio"></a>
<a href="https://github.com/manupoonia78"><img src=".github/assets/btn-more.svg" height="48" alt="More projects"></a>

<sub>Made by <a href="https://github.com/manupoonia78">Manu</a>. Explore every project in the <a href="https://manupoonia78.github.io/">interactive portfolio</a>.</sub>

</div>
