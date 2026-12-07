# 🚕 Vinasun Taxi Demand Hotspot Analysis & Fleet Dispatch Optimization

**A Business Analytics Project | Project Lead | Spatial-Temporal Data Analysis**

\<p align="center">
&#x20; \<img src="images/project-banner.png" width="100%" alt="Vinasun Taxi Analytics Project Banner">
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=flat\&logo=python\&logoColor=white)">
&#x20; \<img src="[https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white](https://img.shields.io/badge/Pandas-150458?style=flat\&logo=pandas\&logoColor=white)">
&#x20; \<img src="[https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat\&logo=scikitlearn\&logoColor=white)">
&#x20; \<img src="[https://img.shields.io/badge/Business-Analytics-blue](https://img.shields.io/badge/Business-Analytics-blue)">
&#x20; \<img src="[https://img.shields.io/badge/Algorithm-ST--DBSCAN-green](https://img.shields.io/badge/Algorithm-ST--DBSCAN-green)">
\</p>

## 📌 1. Project Overview

This project proposes a data-driven taxi demand hotspot analysis and fleet dispatch optimization solution for **Vinasun**, a traditional taxi company in Vietnam.

The project addresses the challenge of reactive vehicle dispatching and inefficient fleet distribution by leveraging historical taxi trip data, GPS coordinates, and temporal patterns.

The proposed solution applies **ST-DBSCAN (Spatial-Temporal Density-Based Clustering)** to identify high-demand pickup areas across different locations and time periods.

The analysis supports proactive vehicle positioning, helping improve fleet utilization and reduce unnecessary empty driving.

| Project Information | Details                                        |
| ------------------- | ---------------------------------------------- |
| Project             | Vinasun Taxi Hotspot Analysis                  |
| Role                | Project Lead                                   |
| Team                | Data Wizard – 7 members                        |
| Domain              | Transportation & Business Analytics            |
| Focus               | Spatial-Temporal Analysis & Fleet Optimization |
| Academic Context    | Business Data Analytics Project                |
| Institution         | Hanoi University of Industry                   |
| Year                | 2026                                           |

## 🎯 2. Business Problem

Traditional taxi dispatching systems primarily respond to customer requests after demand occurs. This reactive approach can result in:

- Uneven vehicle distribution across geographic areas.
- High empty-driving distance and inefficient fleet utilization.
- Difficulty identifying recurring demand hotspots.
- Delayed responses to demand fluctuations during peak hours.

**Key Business Question**

How can historical taxi trip and GPS data be leveraged to identify demand hotspots and support more proactive fleet allocation?

## 🎯 3. Project Objectives

| Objective          | Description                                                     |
| ------------------ | --------------------------------------------------------------- |
| Demand Analysis    | Analyze taxi pickup patterns by location and time               |
| Hotspot Detection  | Identify high-density pickup areas using ST-DBSCAN              |
| Temporal Analysis  | Examine demand concentration across different time periods      |
| Visualization      | Present hotspot distribution through interactive maps           |
| Fleet Optimization | Propose data-driven vehicle positioning and dispatch strategies |

## 👩‍💻 4. My Contributions

**Role: Project Lead | Business Analyst | Data Analyst**

As the project lead, I participated in most stages of the project, coordinating team activities and contributing to both business analysis and technical development.

| Area                     | Key Responsibilities                                                                              |
| ------------------------ | ------------------------------------------------------------------------------------------------- |
| Project Management       | Planned project activities, assigned tasks, coordinated team members, and monitored progress      |
| Business Analysis        | Analyzed business problems, identified stakeholders, defined KPIs, Epics, and User Stories        |
| Data Analysis            | Explored taxi trip and GPS data to understand spatial-temporal demand patterns                    |
| Algorithm Implementation | Participated in implementing ST-DBSCAN and analyzing clustering results                           |
| System Design            | Contributed to the proposed ETL/ELT pipeline, Data Warehouse architecture, and system integration |
| Business Recommendations | Developed recommendations for proactive fleet allocation and operational efficiency               |

## 🔍 5. Data & Methodology

### 5.1 Data Sources

The proposed system combines multiple data sources:

| Data Source       | Key Information                                 | Business Purpose                  |
| ----------------- | ----------------------------------------------- | --------------------------------- |
| Taxi Booking Data | Trip ID, pickup time, pickup/drop-off locations | Analyze customer demand           |
| GPS Tracking Data | Latitude, longitude, vehicle location           | Monitor vehicle distribution      |
| Weather Data      | Weather conditions                              | Provide additional demand context |
| Traffic Data      | Traffic conditions and congestion               | Support operational decisions     |

*Note: These are the data sources considered in the proposed system design. Actual notebook inputs should be documented separately according to the dataset used in the implementation.*

### 5.2 Data Processing Workflow

The analytical workflow consists of the following stages:

1. **Data Loading:** Import taxi trip data.
2. **Data Cleaning:** Handle missing values, invalid coordinates, and inconsistent data types.
3. **Data Transformation:** Prepare spatial coordinates and temporal attributes.
4. **Spatial-Temporal Clustering:** Apply ST-DBSCAN to identify demand clusters.
5. **Hotspot Analysis:** Examine cluster characteristics, density, and activity periods.
6. **Visualization:** Present analytical results through maps and statistical charts.

### 5.3 ST-DBSCAN Algorithm

ST-DBSCAN extends traditional DBSCAN by considering both spatial and temporal distances.

Unlike conventional DBSCAN, which uses a single distance threshold, ST-DBSCAN evaluates two independent dimensions:

| Parameter             | Description                                                          |
| --------------------- | -------------------------------------------------------------------- |
| ε₁ (Spatial Epsilon)  | Maximum geographical distance between two points                     |
| ε₂ (Temporal Epsilon) | Maximum time difference between two points                           |
| MinPts                | Minimum number of neighboring points required to form a dense region |

Two pickup points are considered spatial-temporal neighbors only when both conditions are satisfied:

- Spatial distance ≤ ε₁
- Temporal distance ≤ ε₂

The spatial distance is calculated using the Haversine formula.

**Why ST-DBSCAN?**

It allows the analysis to identify not only where taxi demand is concentrated but also when those locations experience high demand.

### 5.4 Hotspot Classification

After clustering, the analysis focuses on:

- Number of pickup points within each cluster.
- Geographic center of each cluster.
- Highest-density pickup location.
- Active and peak time periods.
- Demand intensity classification.

The proposed visualization distinguishes hotspots into High, Medium, and Low demand levels based on cluster size.

## 🏗️ 6. Proposed System Architecture

The proposed architecture integrates data processing, centralized storage, spatial-temporal analysis, and operational visualization.

\<p align="center">
&#x20; \<img src="images/system-architecture.png" width="100%" alt="Proposed Vinasun System Architecture">
\</p>

**Main Architecture Components**

| Component           | Proposed Technology / Function          |
| ------------------- | --------------------------------------- |
| Data Sources        | Booking, GPS, weather, and traffic data |
| Data Pipeline       | ETL / ELT                               |
| Data Infrastructure | CMC Cloud                               |
| Data Storage        | Data Lake / Data Warehouse              |
| Streaming           | Kafka                                   |
| Buffer & Cache      | Redis                                   |
| Analytical Model    | ST-DBSCAN                               |
| Visualization       | Driver App & Operator Dashboard         |

*The architecture above represents the proposed system design, not a fully deployed production system.*

## 📊 7. Analysis & Visualizations

The project focuses on translating clustering outputs into actionable operational insights.

### 7.1 Taxi Demand Heatmap

\<p align="center">
&#x20; \<img src="images/taxi-demand-heatmap.png" width="100%" alt="Taxi Demand Heatmap">
\</p>

Visualizes the geographical distribution of taxi pickup demand and highlights areas with high pickup density.

### 7.2 ST-DBSCAN Clustering Results

\<p align="center">
&#x20; \<img src="images/st-dbscan-clusters.png" width="100%" alt="ST-DBSCAN Clustering Results">
\</p>

Displays spatial clusters identified by ST-DBSCAN, supporting the analysis of demand concentration.

### 7.3 Temporal Demand Analysis

\<p align="center">
&#x20; \<img src="images/temporal-demand-analysis.png" width="100%" alt="Temporal Demand Analysis">
\</p>

Examines demand distribution across time periods to identify recurring peak-demand patterns.

### 7.4 Interactive Hotspot Map

\<p align="center">   \<img src="images/interactive-hotspot-map.png" width="100%" alt="Interactive Hotspot Map"> \</p>

The proposed visualization integrates hotspot locations, cluster centers, and demand intensity to support operational decision-making.

*Replace these image placeholders with actual outputs generated from the project notebook.*

## 💡 8. Business Recommendations

Based on the proposed hotspot analysis, the project recommends:

| Recommendation                | Expected Operational Value                                        |
| ----------------------------- | ----------------------------------------------------------------- |
| Proactive Vehicle Positioning | Position available taxis near high-demand areas                   |
| Peak-Hour Fleet Allocation    | Adjust vehicle distribution based on temporal demand              |
| Hotspot Monitoring            | Help dispatchers identify areas with insufficient vehicle supply  |
| Driver Guidance               | Provide hotspot information to support driver positioning         |
| Data-Driven Dispatching       | Improve operational decisions using historical and real-time data |

### Expected Business Impact

The project proposal defines the following operational targets:

| KPI                    |            Proposed Target |
| ---------------------- | -------------------------: |
| Empty Driving Distance | Reduce by 5–10 km per trip |
| Completed Trips        |         Increase by 10–15% |
| Fuel Costs             |            Reduce by 5–10% |

*These figures are proposed project targets, not measured results from the ST-DBSCAN notebook.*

## 🛠️ 9. Technology Stack

| Category           | Technologies                  |
| ------------------ | ----------------------------- |
| Programming        | Python                        |
| Data Processing    | Pandas, NumPy                 |
| Machine Learning   | Scikit-learn                  |
| Spatial Analysis   | Haversine Distance, ST-DBSCAN |
| Data Visualization | Folium, Matplotlib            |
| Data Management    | Excel                         |
| Project Management | GitHub, Microsoft Teams       |

*Confirm the final library list against the actual notebook and requirements file.*

## 📁 10. Repository Structure

```text
vinasun-taxi-hotspot-analysis/
│
├── README.md
├── notebooks/
│   └── st_dbscan_vinasun.ipynb
│
├── src/
│   └── st_dbscan.py
│
├── data/
│   └── README.md
│
├── outputs/
│   ├── st_dbscan_map.html
│   ├── clustering_results.png
│   └── hotspot_summary.xlsx
│
├── images/
│   ├── project-banner.png
│   ├── system-architecture.png
│   ├── taxi-demand-heatmap.png
│   ├── st-dbscan-clusters.png
│   ├── temporal-demand-analysis.png
│   └── interactive-hotspot-map.png
│
├── docs/
│   └── project-proposal.pdf
│
├── requirements.txt
└── .gitignore
```

## 🚀 11. How to Run

1. Clone this repository:

```bash
git clone https://github.com/DoHa8705/vinasun-taxi-hotspot-analysis.git
```

2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebook using Jupyter Notebook or Google Colab.

4. Load the taxi trip dataset following the notebook's data-loading instructions.

5. Run the notebook cells sequentially.

6. Explore the generated clustering results and visualizations.

## ⚠️ 12. Limitations & Future Improvements

| Current Limitations                       | Future Improvements                                |
| ----------------------------------------- | -------------------------------------------------- |
| Dependence on historical demand patterns  | Integrate real-time GPS and booking streams        |
| Potential noise in spatial-temporal data  | Improve data quality and preprocessing             |
| Hotspot analysis focuses on density       | Incorporate demand forecasting                     |
| No verified dispatch optimization results | Develop and evaluate vehicle allocation strategies |
| Proposed system architecture              | Develop and test operational integration           |

## 📚 13. References

1. Birant, D., & Kut, A. (2007). *ST-DBSCAN: An algorithm for clustering spatial-temporal data*. Data & Knowledge Engineering, 60(1), 208–221. [https://doi.org/10.1016/j.datak.2006.01.013](https://doi.org/10.1016/j.datak.2006.01.013)

2. Li, Y., et al. (2021). *A rapid density method for taxi passengers hot spot recognition and visualization based on DBSCAN+*. Scientific Reports. [https://doi.org/10.1038/s41598-021-88822-3](https://doi.org/10.1038/s41598-021-88822-3)

---

\<p align="center">
&#x20; \<b>Project Lead: Do Thi Ha\</b>\<br>
&#x20; Business Analytics Student | Hanoi University of Industry\<br>
&#x20; \<i>Turning transportation data into actionable business insights.\</i>
\</p>
