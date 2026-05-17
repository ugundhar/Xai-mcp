# SAP HANA PAL + LIME: Explainable AI Demo Guide

## 🎯 Aim
Build an **end-to-end ML pipeline** using SAP HANA PAL with **LIME explainability** to make predictions interpretable and trustworthy.

---

## 📊 Demo Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        SAP HANA PAL + LIME WORKFLOW                         │
└─────────────────────────────────────────────────────────────────────────────┘

  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
  │   Step 1-2   │───▶│   Step 3     │───▶│   Step 4-5   │───▶│   Step 6     │
  │   Connect    │    │  Load Data   │    │ Train Model  │    │   Predict    │
  │  to HANA     │    │  (Weather)   │    │ (RandomTree) │    │  New Data    │
  └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
                                                                      │
                                                                      ▼
  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
  │   Step 9     │◀───│   Step 8     │◀───│   Step 8     │◀───│   Step 7     │
  │    Close     │    │    LIME      │    │    LIME      │    │   Evaluate   │
  │  Connection  │    │  Visualize   │    │   Explain    │    │   Metrics    │
  └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
                              │                  │
                              ▼                  ▼
                      ┌─────────────────────────────────────┐
                      │        EXPLAINABLE OUTPUT           │
                      │  • Feature contributions per case   │
                      │  • Bar chart visualization          │
                      │  • Multi-instance comparison        │
                      └─────────────────────────────────────┘
```

---

## 🔧 Where We Added LIME

| Location | Cells | Purpose |
|----------|-------|---------|
| **Step 8** (After model scoring) | Cells 24-31 | Explain individual predictions |

**LIME Components Added:**
1. Import LIME & prepare encoded data
2. Create prediction wrapper for HANA PAL model
3. Initialize `LimeTabularExplainer`
4. Generate & display explanations
5. Visualize with bar charts
6. Compare multiple instances

---

## ❓ Why We Added LIME

| Challenge | Solution with LIME |
|-----------|-------------------|
| **Black-box models** | LIME reveals which features drive each prediction |
| **Compliance needs** | Justify decisions to auditors/regulators |
| **Trust building** | Users understand why model decided |
| **Debugging** | Detect if model uses unexpected patterns |
| **Model-agnostic** | Works with SAP HANA PAL without modifications |

---

## 💡 Key Talking Points

> **Before LIME:** "The model says 'Play' with 90% confidence."  
> **After LIME:** "The model says 'Play' because HUMIDITY < 75 and OUTLOOK = Overcast."

---

## ✅ Key Takeaways

| Component | Value |
|-----------|-------|
| **SAP HANA PAL** | High-performance in-database ML |
| **LIME** | Model-agnostic local explanations |
| **Together** | Enterprise ML that's **fast** AND **interpretable** |
| **Business Impact** | Trust • Compliance • Better Decisions |

---

## 🗂️ Project Structure

```
main.ipynb
├── Steps 1-2:  Connection to SAP HANA Cloud
├── Step 3:     Load training data (weather/play dataset)
├── Steps 4-5:  Create & train RandomDecisionTree model
├── Step 6:     Make predictions on new data
├── Step 7:     Evaluate model (AUC, Precision, Recall, F1)
├── Step 8:     ★ LIME EXPLAINABILITY ★
│   ├── Prepare data & encoders
│   ├── Create HANA PAL prediction wrapper
│   ├── Generate LIME explanations
│   └── Visualize feature contributions
└── Step 9:     Close connection
```

---

## 📈 Technologies Used

- **SAP HANA Cloud** — In-memory database
- **hana-ml** — Python ML client for SAP HANA
- **PAL UnifiedClassification** — RandomDecisionTree algorithm
- **LIME** — Local Interpretable Model-agnostic Explanations
- **scikit-learn** — Label encoding for categorical features
- **matplotlib** — Visualization

---

*Demo ready! Good luck! 🚀*
