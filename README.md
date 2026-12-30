# 小森 誠（博士）

**フリーランス医療データサイエンティスト**

医療・生命科学・公衆衛生データを対象として、Pythonによる統計解析、ベイズモデリング、複雑標本解析、予測モデル構築、可視化、日本語・英語の技術レポート作成に取り組んでいます。再現可能で第三者が確認しやすい解析成果物の作成を重視しています。

## 🌐 [ポートフォリオサイトを見る →](https://makoto-space.github.io/)

## 情報発信・SNS

- [Zenn](https://zenn.dev/medstatspartner) — 統計解析・Pythonの技術記事
- [note](https://note.com/medstats_partner) — 医療データ解析の実践事例と考察
- [LinkedIn](https://www.linkedin.com/in/makoto-komori/) — 専門的な活動・情報発信

## 1. 名前・肩書

**小森 誠（博士）**  
フリーランス医療データサイエンティスト

## 2. 経歴・専門背景

外資系ヘルスケア企業の研究開発部門で20年以上にわたり、がんや感染症、ホルモンなどを測定する体外診断用医薬品（臨床検査薬）の研究開発に従事してきました。研究開発では、測定法の性能評価、データ解析および結果の解釈にExcel、統計ソフト、Pythonを用いた統計解析手法を活用してきました。また大学病院と共同で行う臨床性能試験では、試験計画の立案や性能評価データの解析に適切な統計手法を選んで進めてきました。

## 3. 専門分野・提供できる業務

これまでの研究開発経験を基盤として、Pythonによる医療・生命科学データの前処理、統計解析、可視化、予測モデリングおよび解析レポートの作成を行っています。結果はExcel・PDF・図表など、ご利用しやすい形式で納品可能です。主に対応可能な解析手法は以下のとおりです。

### 医療・研究データ解析

- 探索的データ解析と記述統計
- 有意差検定（T検定、F検定、カイ二乗検定、マン・ホイットニーのU検定、コルモゴロフ・スミルノフ検定等）
- 統計的推定（信頼区間の推定、比率の推定）
- 正規性検定、外れ値検定
- 回帰分析、相関分析
- 共変量調整
- ブートストラップ法
- サンプルサイズ設計
- 欠損データ処理とMICE型多重代入
- 医学的・統計的な結果解釈
- CLSI準拠の基準範囲の決定

### 統計モデリング

- 線形回帰・ロジスティック回帰
- 分位点回帰
- 事前感度分析、事後予測チェックを含むMCMCベイズ統計ワークフロー
- 階層ベイズモデリング
- 複雑標本デザインを考慮した解析
- Elastic Netなどの正則化回帰による変数選択
- 調査加重Gaussian GLM
- 線形混合モデル

### 機械学習・多変量解析

- 分類・回帰モデルと交差検証
- Random Forest、XGBoost、LightGBM
- 主成分分析とクラスタリング
- PyCaretによるAutoML・モデル比較
- Optunaによるハイパーパラメータ最適化
- ROC、Precision-Recall、Calibration、Decision Curve Analysis
- SHAPによるモデル解釈

### 再現可能なPython成果物

- 再利用可能な関数とPythonパッケージ
- Jupyter Notebookと実行スクリプト
- pytestによる単体テスト
- Black・Flake8によるコード品質管理
- GitHub Actionsによる継続的インテグレーション
- 日本語・英語の技術レポート

## 4. 医療統計の自主解析プロジェクト

以下の４つの解析は、公開されているデータを用いて、自主的に解析したものです。

### [透析移行リスクのベイズ解析](https://github.com/Makoto-space/bayesian-dialysis-risk)

慢性腎疾患患者の透析移行リスクを推定したベイズロジスティック回帰プロジェクトです。

**手法:** 事前感度分析 · MCMC · 層化交差検証 · ROC-AUC · Calibration · 事後予測チェック

**関連記事**

- [Zenn：MCMCベイズロジスティック回帰モデルの構築](https://zenn.dev/medstatspartner/articles/bayesian-logistic-regression-model-building)
- [Zenn：MCMCベイズロジスティック回帰モデルを用いた性能評価](https://zenn.dev/medstatspartner/articles/bayesian-performance-evaluation)
- [note：慢性腎疾患患者の透析移行リスクはどこまで予測できるのか？](https://note.com/medstats_partner/n/nc796904a8360)
- [LinkedIn：慢性腎疾患患者の透析移行リスクは予測できるのか？](https://www.linkedin.com/feed/update/urn:li:activity:7543873533760819200/)

### [甲状腺がん再発リスクのベイズ解析](https://github.com/Makoto-space/bayesian-thyroid-cancer-recurrence-risk)

甲状腺がん患者の再発リスクを推定した階層ベイズロジスティック回帰プロジェクトです。

**手法:** PyMC · 階層モデリング · MCMC診断 · LOO比較 · Decision Curve Analysis

### [肝疾患リスクモデリング](https://github.com/Makoto-space/liver-disease-risk)

血液検査データを用いて肝疾患予測モデルを構築し、潜在的な生化学パターンを探索した機械学習・多変量解析プロジェクトです。

**手法:** PyCaret · Extra Trees · Optuna · PCA · K-Meansクラスタリング · SHAP

**関連記事**

- [Zenn：PyCaret・Optuna・SHAPによるモデル選択・最適化・解釈](https://zenn.dev/medstatspartner/articles/liver-disease-prediction)
- [Zenn：主成分分析とクラスタリングによる患者層別化](https://zenn.dev/medstatspartner/articles/disease-state-classification)
- [note：血液検査データから肝疾患はどこまで予測できるのか？](https://note.com/medstats_partner/n/nfad5361243fc)
- [note：血液検査データから患者群の特徴を探る](https://note.com/medstats_partner/n/n8a75e8214db7)
- [LinkedIn：医療データの予測モデル開発](https://www.linkedin.com/feed/update/urn:li:activity:7541743638968434688/)
- [LinkedIn：血液検査データから患者の病態の特徴を探索する](https://www.linkedin.com/feed/update/urn:li:activity:7539205674501726208/)

### [NHANES肝線維化解析](https://github.com/Makoto-space/statistical-analysis-using-CDC-blood-biochemical-markers)

NHANES公開データを用いて、複雑標本デザインと欠損データを考慮しながら、肝線維化スコアに関連する因子を解析したプロジェクトです。

**手法:** MICE型多重代入 · Elastic Net · 調査加重Gaussian GLM · Rubinのルール · 分位点回帰

## 5. 博士号・E資格・代表論文・語学

### 博士号

- 生物工学博士
- 生物工学、体外診断薬の研究開発および臨床検査分野の研究経験

### JDLA Deep Learning for ENGINEER

- **E資格（2025年第1回）合格**
- 日本ディープラーニング協会

### 代表論文

**“Measurement of microRNA with isothermal DNA amplification on fully automated immunoassay analyzers”**  
*Analytical and Bioanalytical Chemistry* (2019), **411**, 3789–3800  
[https://doi.org/10.1007/s00216-019-01878-z](https://doi.org/10.1007/s00216-019-01878-z)

**「新規化学発光免疫測定装置を用いた胃がんリスク層別化検査と健常者血清ペプシノゲン値に関する検討」**  
『医学と薬学』(2020), 77巻4号, 573–586


### 語学

- TOEIC Listening & Reading Test 910点


## 6. 過去の医療AI Webアプリ

### [皮膚疾患候補提示Webアプリ](https://makoto-space.github.io/skin-disease-diagnosis-webapp/)

皮膚画像と問診情報を組み合わせて、皮膚疾患候補を提示する教育・研究目的のディープラーニング試作アプリです。

**使用技術:** DenseNet201 · AutoEncoder · BERT · Streamlit · FastAPI · Docker · Google Cloud Run

[ソースコードを見る](https://github.com/Makoto-space/skin-disease-diagnosis-webapp)

> **利用上の注意:** 本プロジェクトは教育・研究目的の試作です。実際の診断、治療方針の決定、受診判断、医療機器としての使用を目的としていません。

---

<details>
<summary><strong>英語版</strong></summary>

# Makoto Komori, Ph.D.
**Freelance Medical Data Scientist**

I work with medical, life-science, and public-health data, using Python for statistical analysis, Bayesian modeling, complex survey analysis, predictive modeling, visualization, and technical reporting in Japanese and English. I place particular emphasis on producing reproducible analytical deliverables that a third party can readily verify.

## 🌐 [View My Portfolio Website →](https://makoto-space.github.io/)

## Technical Articles and Professional Profiles

- [Zenn](https://zenn.dev/medstatspartner) — Technical articles on statistics and Python
- [note](https://note.com/medstats_partner) — Applied medical data analysis and research insights
- [LinkedIn](https://www.linkedin.com/in/makoto-komori/) — Professional activities and networking

## 1. Name and Professional Title

**Makoto Komori, Ph.D.**  
Freelance Medical Data Scientist

## 2. Career and Professional Background

For more than 20 years, I worked in the research and development division of a multinational healthcare company, developing in vitro diagnostic products (clinical laboratory reagents) that measure cancer markers, infectious-disease markers, hormones, and related analytes. In R&D, I used statistical methods in Excel, statistical software, and Python to evaluate assay performance, analyze data, and interpret results. In clinical performance studies conducted jointly with university hospitals, I also designed study plans and selected appropriate statistical methods for analyzing performance-evaluation data.

## 3. Areas of Expertise and Services

Building on this R&D experience, I provide preprocessing, statistical analysis, visualization, predictive modeling, and analytical reporting for medical and life-science data in Python. Results can be delivered in convenient formats such as Excel, PDF, and figures. The main analytical methods I can support are listed below.

### Medical and Research Data Analysis

- Exploratory data analysis and descriptive statistics
- Significance testing (t-test, F-test, chi-square test, Mann–Whitney U test, Kolmogorov–Smirnov test, and others)
- Statistical estimation (confidence intervals and estimation of proportions)
- Normality testing and outlier testing
- Regression analysis and correlation analysis
- Covariate adjustment
- Bootstrap methods
- Sample size design
- Missing-data handling and MICE-style multiple imputation
- Medical and statistical interpretation of results
- CLSI-compliant determination of reference intervals

### Statistical Modeling

- Linear and logistic regression
- Quantile regression
- Bayesian statistical workflows using MCMC, including prior sensitivity analysis and posterior predictive checks
- Hierarchical Bayesian modeling
- Analysis accounting for complex survey designs
- Variable selection with regularized regression, including Elastic Net
- Survey-weighted Gaussian GLM
- Linear mixed models

### Machine Learning and Multivariate Analysis

- Classification and regression models with cross-validation
- Random Forest, XGBoost, and LightGBM
- Principal component analysis and clustering
- AutoML and model comparison with PyCaret
- Hyperparameter optimization with Optuna
- ROC, precision-recall, calibration, and decision curve analysis
- Model interpretation using SHAP

### Reproducible Python Deliverables

- Reusable functions and Python packages
- Jupyter notebooks and executable scripts
- Unit testing with pytest
- Code-quality checks with Black and Flake8
- Continuous integration with GitHub Actions
- Technical reports in Japanese and English

## 4. Independent Medical Statistics Projects

The following four analyses were conducted independently using publicly available data.

### [Bayesian Dialysis Risk Analysis](https://github.com/Makoto-space/bayesian-dialysis-risk)

A Bayesian logistic regression project estimating the risk of transition to dialysis in patients with chronic kidney disease.

**Methods:** prior sensitivity analysis · MCMC · stratified cross-validation · ROC-AUC · calibration · posterior predictive checks

### [Bayesian Thyroid Cancer Recurrence Analysis](https://github.com/Makoto-space/bayesian-thyroid-cancer-recurrence-risk)

A hierarchical Bayesian logistic regression project estimating recurrence risk in patients with thyroid cancer.

**Methods:** PyMC · hierarchical modeling · MCMC diagnostics · LOO comparison · decision curve analysis

### [Liver Disease Risk Modeling](https://github.com/Makoto-space/liver-disease-risk)

A machine-learning and multivariate-analysis project that used blood-test data to build a liver-disease prediction model and explore latent biochemical patterns.

**Methods:** PyCaret · Extra Trees · Optuna · PCA · K-Means clustering · SHAP

### [NHANES Liver Fibrosis Analysis](https://github.com/Makoto-space/statistical-analysis-using-CDC-blood-biochemical-markers)

A project analyzing factors associated with liver fibrosis scores in public NHANES data, while accounting for complex survey design and missing data.

**Methods:** MICE-style multiple imputation · Elastic Net · survey-weighted Gaussian GLM · Rubin’s rules · quantile regression

## 5. Doctoral Degree, E Qualification, Selected Publications, and Language Skills

### Doctoral Degree

- Ph.D. in Biotechnology
- Research experience in biotechnology, in vitro diagnostic R&D, and clinical laboratory science

### JDLA Deep Learning for ENGINEER

- **E Qualification, 2025 #1 — Passed**
- Japan Deep Learning Association

### Selected Publications

**“Measurement of microRNA with isothermal DNA amplification on fully automated immunoassay analyzers”**  
*Analytical and Bioanalytical Chemistry* (2019), **411**, 3789–3800  
[https://doi.org/10.1007/s00216-019-01878-z](https://doi.org/10.1007/s00216-019-01878-z)

**“A Study of Gastric Cancer Risk Stratification Testing Using a Novel Chemiluminescence Immunoassay Analyzer and Serum Pepsinogen Levels in Healthy Subjects”** (in Japanese)  
*Igaku to Yakugaku* (2020), Vol. 77, No. 4, pp. 573–586

### Language Skills 

- TOEIC Listening & Reading Test: 910

## 6. Past Medical AI Web Application

### [Skin Disease Candidate Suggestion Web App](https://makoto-space.github.io/skin-disease-diagnosis-webapp/)

An educational and research deep-learning prototype that combines skin images and questionnaire information to suggest candidate skin diseases.

**Technical stack:** DenseNet201 · AutoEncoder · BERT · Streamlit · FastAPI · Docker · Google Cloud Run

[View Source Code](https://github.com/Makoto-space/skin-disease-diagnosis-webapp)

> **Responsible-use notice:** This project is an educational and research prototype. It is not intended for actual diagnosis, treatment decisions, decisions about seeking medical care, or use as a medical device.



</details>
