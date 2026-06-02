# 🏠 Hanoi Housing Market Dashboard

[![R-Shiny](https://img.shields.io/badge/R-Shiny-blue.svg)](https://shiny.rstudio.com/)
[![AWS](https://img.shields.io/badge/AWS-EC2-orange.svg)](https://aws.amazon.com/ec2/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RDS-blue.svg)](https://aws.amazon.com/rds/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

> *Note: Dashboard runs on AWS EC2 free tier. May be offline if the instance is stopped.*

---

## 📋 Overview

A production-grade real estate analytics platform deployed on AWS cloud infrastructure. The dashboard visualizes 10,000+ synthetic property records across 12 Hanoi districts with interactive mapping, price analytics, and searchable data tables.

### Key Features

| Feature | Description |
|---------|-------------|
| 🗺️ **Interactive Map** | Circle size = price, color = district. Hover for property details. |
| 📊 **Price Analytics** | Distribution histograms, district comparisons, bedroom analysis |
| 📈 **Price vs Area** | Scatter plot showing correlation with district coloring |
| 🔍 **Real-time Filters** | Filter by district, price range, and property type |
| 📋 **Data Explorer** | Searchable table with 10,000+ records. Export to CSV/Excel |
| ☁️ **AWS Cloud** | Deployed on EC2 with RDS PostgreSQL backend |

---

## 🏙️ Hanoi Districts Covered

- Quận Ba Đình
- Quận Bắc Từ Liêm
- Quận Cầu Giấy
- Quận Đống Đa
- Quận Hà Đông
- Quận Hai Bà Trưng
- Quận Hoàn Kiếm
- Quận Hoàng Mai
- Quận Long Biên
- Quận Nam Từ Liêm
- Quận Tây Hồ
- Quận Thanh Xuân

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | R Shiny, Plotly, bs4Dash, DT |
| **Backend** | R, PostgreSQL |
| **Cloud** | AWS EC2, AWS RDS, AWS S3 |
| **Visualization** | ggplot2, plotly, viridis |
| **Database** | PostgreSQL 15 |

---

## 📁 Repository Structure
hanoi-housing-dashboard/
├── app3.R # Main Shiny application
├── README.md # Project documentation
├── data/
│ └── synthetic_data.csv # Sample data (10,000+ records)
├── screenshots/
│ ├── map.png
│ ├── stats.png
│ └── datatable.png
└── deploy/
└── aws_setup.md # AWS deployment guide

text

---

## 🚀 Local Installation

### Prerequisites

- R (>= 4.1)
- RStudio (recommended)

### Install Required Packages

```r
install.packages(c(
  'shiny', 'bs4Dash', 'DT', 'dplyr', 'ggplot2', 
  'plotly', 'viridis', 'RPostgreSQL', 'DBI', 'scales'
))
Run Locally
r
shiny::runApp('app3.R')
☁️ AWS Deployment Architecture
text
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   CSV File  │────▶│  S3 Bucket  │────▶│  RDS (PgSQL)│────▶│  EC2 Shiny  │
│  (10k rows) │     │   Storage   │     │  Database   │     │  Dashboard  │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                                                                     │
                                                                     ▼
                                                              ┌─────────────┐
                                                              │   Browser   │
                                                              │  :3838 port │
                                                              └─────────────┘
```
## 📸 Screenshots

### Interactive Map
![Interactive Map](map.png)

### Statistics Dashboard
![Statistics](stats.png)

### Data Explorer
![Data Explorer](datatable.png)

📄 License
MIT License - feel free to use and modify.

👤 Author
Humberto Hernandez

GitHub: @humbertohr

VietnamWorks: Profile

🙏 Acknowledgments
Data synthesized to emulate batdongsan.com.vn structure

Built with R Shiny and AWS free tier
