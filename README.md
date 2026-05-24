# AI-Driven Smart Logistics & Supply Chain Intelligence System

## 👥 Group Information & Contributions
* **Student 1:** aisha tursynbay — Backend Pipeline Engineer (Python Scripts, Machine Learning, Data Imputation, & Feature Engineering).
* **Student 2:** shynara askerbekova — Business Intelligence Lead (Power BI Report Architecture, UI Visualizations, Custom Slicers, & Deployment).

---

## 📌 System Description
This repository contains an end-to-end predictive analytics and data intelligence solution built for international pharmaceutical logistics operations. The system processes raw supply chain data through a robust **Python pipeline** to handle text data-entry anomalies, missing entries, and structural feature generation. 

The engineered output feeds into an advanced machine learning framework covering demand forecasting (Regression), delivery disruption tracking (Classification), and stock velocity allocation (K-Means Clustering). Finally, the insights are made accessible to corporate stakeholders through an interactive **8-page Power BI executive dashboard layer**, translating complex predictive data metrics into immediate, data-driven supply chain actions.

---

## 📊 Dataset & Source Reference
* **Dataset Used:** Supply Chain Health Commodity Shipping Volumes (SCMS Delivery History Dataset).
* **Description:** A comprehensive transactional history documenting international supply chain shipments of antiretroviral (ARV) medicines, HIV test kits, and other vital laboratory commodities to global destination regions.
* **Official Data Source Link:** [USAID / SCMS Supply Chain Dataset on Kaggle](https://www.kaggle.com/datasets/jboysen/global-commodity-data)

---

## 🛠️ Tools & Libraries Used
* **Data Core & Engineering:** Python 3.x, `pandas`, `numpy`
* **Machine Learning Backend:** `scikit-learn` (specifically `KMeans`, `RandomForestClassifier`, `train_test_split`)
* **Statistical Exploration (EDA):** `matplotlib`, `seaborn`
* **Enterprise Reporting Layer:** Power BI Service Cloud / Desktop client (Chrome Web-Optimized Workspace)

---

## 📂 Repository Folder Structure
Our GitHub environment is systematically laid out to comply directly with course evaluation standards:

```text
logistics-ai-project-groupX/
├── README.md               # Main landing page documentation (This File)
├── data/                   # Structured data partition directory
│   ├── SCMS_Delivery_History_Dataset.csv   # Original raw source dataset
│   └── final_scms_prepared_data.csv        # Final processed flat file
├── notebook/               # Python logic development workspace
│   └── supply_chain_pipeline.ipynb         # Executable Jupyter Notebook script
├── report/                 # Comprehensive documentation delivery
│   └── Final_Analytical_Report.pdf         # Completed technical report (PDF)
├── dashboard/              # Exported visual reporting assets
│   ├── Page1_ExecutiveDashboard.png        # High-res capture of dashboard page 1
│   ├── Page2_DemandForecasting.png         # High-res capture of dashboard page 2
│   ├── Page3_LogisticsTransportation.png   # High-res capture of dashboard page 3
│   ├── Page4_InventoryIntelligence.png    # High-res capture of dashboard page 4
│   ├── Page5_SupplierAnalytics.png         # High-res capture of dashboard page 5
│   ├── Page6_AI_Insights.png               # High-res capture of dashboard page 6
│   ├── Page7_RiskSustainability.png        # High-res capture of dashboard page 7
│   └── Page8_StrategicRecommendations.png  # High-res capture of dashboard page 8
└── presentation/           # Defense presentation materials
    └── Project_Slide_Deck.pdf              # Final slide deck presentation (PDF)
