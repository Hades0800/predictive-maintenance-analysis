# 預測性維護：機器學習專案
# Predictive Maintenance: Machine Learning Project

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)](https://scikit-learn.org/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF.svg)](https://www.kaggle.com/)

---

## 專案目標 | Project Goals

使用機器學習預測工業機器故障，實現**預防性維護**，減少非計畫性停機時間和維護成本。

Using machine learning to predict industrial equipment failures, enabling **proactive maintenance** to reduce unplanned downtime and maintenance costs.

### 商業價值 | Business Value
- 減少 30% 的非計畫性停機時間
- 降低維修成本
- 提高生產效率
- 優化維修人員調度

---

## 資料集 | Dataset

- **來源 Source**: [AI4I 2020 Predictive Maintenance Dataset](https://www.kaggle.com/datasets/stephanmatzka/predictive-maintenance-dataset-ai4i-2020)
- **資料筆數 Records**: 10,000
- **特徵數 Features**: 6
  - Type（機器類型）
  - Air Temperature（空氣溫度）
  - Process Temperature（製程溫度）
  - Rotational Speed（轉速）
  - Torque（扭力）
  - Tool Wear（刀具磨損）
- **目標變數 Target**: Machine Failure（機器故障：0=正常, 1=故障）
- **故障率 Failure Rate**: 3.4%（類別不平衡）

### 故障類型 | Failure Types
1. **TWF** - Tool Wear Failure（刀具磨損故障）
2. **HDF** - Heat Dissipation Failure（散熱故障）
3. **PWF** - Power Failure（功率故障）
4. **OSF** - Overstrain Failure（過度應變故障）
5. **RNF** - Random Failure（隨機故障）

---

## 模型表現 | Model Performance

### 效能比較表

| 模型 Model | 準確率 Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|-----------|----------------|-----------|--------|----------|---------|
| Logistic Regression | 96.75% | 0.64 | 0.10 | 0.18 | 0.900 |
| **Random Forest** | **98.30%** | **0.87** | **0.59** | **0.70** | **0.974** |

### 關鍵發現

#### Logistic Regression：
- 整體準確率高（96.75%）
- **致命缺陷**：只能找到 10% 的故障機器
- 90% 的故障會被漏掉 → 不適合實務應用

#### Random Forest：
- 準確率提升至 98.30%
- **Recall 提升 5.9 倍**（從 10% → 59%）
- 能找到約 60% 的故障機器
- ROC-AUC 高達 0.974（接近完美）
- 仍有 41% 的故障會漏掉（可進一步改進）

---

## 技術棧 | Tech Stack

### 核心技術
- **Language**: Python 3.8+
- **Data Processing**: pandas, numpy
- **Machine Learning**: scikit-learn
- **Visualization**: matplotlib, seaborn

### 使用的演算法
- Logistic Regression（基準模型）
- Random Forest Classifier（最佳模型）
- StandardScaler（特徵標準化）

---

## 專案結構 | Project Structure

```
predictive-maintenance-analysis/
├── README.md                       # 專案說明
├── iem-pm-data.ipynb              # 主要分析 Notebook
└── requirements.txt                # 套件需求（選做）
```

---

## 分析流程 | Analysis Pipeline

### 步驟 1：資料探索 (EDA)
- 檢查資料形狀、缺失值、重複值
- 分析故障分布（嚴重不平衡：正常 96.6% vs 故障 3.4%）
- 視覺化特徵分布

### 步驟 2：視覺化分析
- 故障類型分布圖
- 製程溫度 vs 故障關係
- 轉速 vs 故障關係（發現：轉速低的機器更容易故障）
- 相關性熱圖（發現：扭力與故障相關性最高 0.19）

### 步驟 3：資料前處理
- 刪除識別碼欄位（UDI, Product ID）
- 類別編碼（Type: L=0, M=1, H=2）
- 分割訓練集/測試集（80/20）
- 特徵標準化（StandardScaler）

### 步驟 4：模型訓練
- 訓練 Logistic Regression（基準）
- 訓練 Random Forest（n_estimators=100, max_depth=10）
- 使用 random_state=42 確保可重現性

### 步驟 5：模型評估
- 計算 Accuracy, Precision, Recall, F1-Score
- 繪製混淆矩陣（視覺化預測結果）
- 繪製 ROC 曲線（比較模型判斷能力）
- 分析特徵重要性（Tool Wear, Torque 最重要）

### 步驟 6：預測應用
- 實際預測範例
- 輸出故障機率

---

## 主要洞察 | Key Insights

### 成功發現
1. **Random Forest 大幅優於 Logistic Regression**
   - Recall 從 10% 提升至 59%（關鍵指標）
   - ROC-AUC 從 0.90 提升至 0.97

2. **最重要的預測特徵**（依重要性排序）
   - Tool Wear（刀具磨損）
   - Torque（扭力）
   - Rotational Speed（轉速）

3. **資料特徵關係**
   - 轉速與扭力：強負相關（-0.88）→ 符合物理定律
   - 空氣溫度與製程溫度：強正相關（0.88）→ 合理
   - 溫度對故障影響很小（相關性接近 0）

### 挑戰與限制
1. **類別嚴重不平衡**
   - 正常機器：1932 台（96.6%）
   - 故障機器：68 台（3.4%）
   - 導致模型偏向預測「正常」

2. **仍有改進空間**
   - 目前 Recall 59% → 41% 的故障會漏掉
   - 實務應用需要更高的 Recall（理想 >80%）

---

## 改進建議 | Recommendations

### 短期改進（立即可做）
1. **處理類別不平衡**
   ```python
   from imblearn.over_sampling import SMOTE
   smote = SMOTE(random_state=42)
   X_resampled, y_resampled = smote.fit_resample(X_train, y_train)
   ```

2. **調整類別權重**
   ```python
   rf_model = RandomForestClassifier(class_weight='balanced')
   ```

3. **超參數調優**
   - 增加樹的數量（n_estimators）
   - 調整樹的深度（max_depth）
   - 使用 GridSearchCV 自動搜尋

### 中期改進
4. **嘗試其他演算法**
   - XGBoost
   - LightGBM
   - CatBoost

5. **特徵工程**
   - 創建交互特徵（例如：扭力 × 轉速）
   - 溫差特徵（製程溫度 - 空氣溫度）

### 長期改進
6. **深度學習方法**
   - LSTM（如果有時序資料）
   - AutoEncoder（異常檢測）

7. **模型部署**
   - 建立 API 接口
   - 即時監控儀表板

---

## 相關連結 | Links

- **Kaggle Notebook**: [查看完整程式碼](https://www.kaggle.com/code/你的帳號/iem-pm-data)
- **Dataset**: [AI4I 2020 Predictive Maintenance](https://www.kaggle.com/datasets/stephanmatzka/predictive-maintenance-dataset-ai4i-2020)
- **原始論文**: Matzka, S. (2020). Explainable AI for Predictive Maintenance Applications

---

## 如何使用 | How to Use

### 1. Clone Repository
```bash
git clone https://github.com/Hades0800/predictive-maintenance-analysis.git
cd predictive-maintenance-analysis
```

### 2. 安裝套件（選做）
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### 3. 開啟 Notebook
```bash
jupyter notebook iem-pm-data.ipynb
```

或直接在 Kaggle 上執行！

---

## 結果展示 | Results

### 混淆矩陣比較
**Logistic Regression：** 漏掉 61/68 台故障機器  
**Random Forest：** 漏掉 28/68 台故障機器（改善 54%）

### ROC 曲線比較
- Logistic Regression: AUC = 0.900
- Random Forest: AUC = 0.974（接近完美）

---

## 學習重點 | Learning Points

### 技術層面
- 如何處理類別不平衡問題
- Recall 在預測性維護中的重要性
- 特徵重要性分析方法
- ROC 曲線的解讀

### 實務層面
- 不能只看 Accuracy！
- Macro Avg vs Weighted Avg 的差異
- 業務需求決定評估指標（這裡是 Recall）

---

## 作者 | Author

**Hades**

- GitHub: [@Hades0800](https://github.com/Hades0800)
- LinkedIn: [你的LinkedIn](https://linkedin.com/in/你的帳號)
- Email: your.email@example.com

---

## 授權 | License

MIT License - 歡迎使用和修改！

---

## 致謝 | Acknowledgments

- 感謝 [Kaggle](https://www.kaggle.com/) 提供平台和資料集
- 感謝 [UCI Machine Learning Repository](https://archive.ics.uci.edu/) 提供原始資料
- 資料集作者：Stephan Matzka

---

## 更新日誌 | Changelog

### v1.0.0 (2025-01-31)
- 完成 EDA 分析
- 實作 Logistic Regression 和 Random Forest
- 完成模型評估與比較
- 建立完整文件

---

## 問題回報 | Issues

如果你發現任何問題或有改進建議，歡迎開 Issue 或 Pull Request！

---

<div align="center">

**如果這個專案對你有幫助，請給個 Star！**

Made with ❤️ by Hades

</div>