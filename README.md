# Campaign Management & Ad Hoc Analysis

A project library for organizing marketing and data analysis work by campaign or business question.

## At a glance

```mermaid
flowchart LR
  N0["Business question"] -->   N1["Data and scripts"] -->   N2["Report"]
```

A worked example is [Silver Price Monitoring](adhoc/Silver_Price_Monitoring/README.md). Start with the [sample PDF report](adhoc/Silver_Price_Monitoring/report/Bao_Cao_Gia_Vang_Bac_20250710.pdf), then open its [code](adhoc/Silver_Price_Monitoring/code/) and [data folder](adhoc/Silver_Price_Monitoring/data/). The report is a dated example, not a live price feed.

## Get started

Open the relevant project folder first. Use that folder’s README and dependencies before running any scripts.

---

This repository is designed to organize and manage marketing or data campaigns.

---

## 📁 Repository Structure

Each campaign is organized into a **separate folder**.

### Inside Each Campaign Folder:
- `raw_data/` — contains raw data files used in the campaign.
- `code/` — includes scripts (e.g., Python, SQL, etc.) for data processing or analysis.
- `README.md` — a short description of the campaign and a link to the associated Google Sheet or dashboard.

---

## ✅ How to Use

1. Navigate to the folder of the campaign you're interested in.
2. Read the local `README.md` for context and access to the relevant data or outputs.

---

## 📝 Example Folder Structure

```
campaign-management/
│
├── campaign-1-example/
│ ├── raw_data/
│ ├── code/
│ └── README.md
│
├── campaign-2-example/
│ ├── raw_data/
│ ├── code/
│ └── README.md
```
