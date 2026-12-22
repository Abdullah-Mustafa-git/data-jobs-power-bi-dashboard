<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F3A37,50:305753,100:6F9C97&height=160&section=header&text=Data%20Jobs%20Dashboard&fontColor=ffffff&fontSize=40&fontAlignY=40&desc=Power%20BI%20Project%20%C2%B7%20Data%20Job%20Market%202024&descSize=16&descAlignY=62" width="100%" />

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Drill Through](https://img.shields.io/badge/Drill%20Through-305753?style=for-the-badge)
![Slicers](https://img.shields.io/badge/Slicers-4F7F7A?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data%20Visualization-6F9C97?style=for-the-badge)

[![Download](https://img.shields.io/badge/⬇️%20Download%20the%20.pbix%20file-F2C811?style=for-the-badge&labelColor=1F3A37)](powerbi/data_jobs_dashboard.pbix)

</div>

---

## 🎯 The question

**What does the data job market look like, and what does a Data Analyst job look like?**

This Power BI report explores about **479,000 data job postings from 2024**. I built it while following Luke Barousse's free [Power BI for Data Analytics course](https://www.lukebarousse.com/powerbi) on YouTube, and the dashboard follows the course's Data Jobs Dashboard project. The main page compares job titles by number of postings, pay, and trend over the year. A drill-through page then zooms into one job title, with Data Analyst shown here.

---

## 🔍 Key findings

### 🟢 The job market (main page)

| | Finding |
|---|---|
| 📊 **Scale** | 479K postings, with a median salary of **$113K a year** or **$47.62 an hour** (USD) |
| 🥇 **Most postings** | Data Engineer (129K), Data Analyst (113K), and Data Scientist (98K) together make up about **71%** of all postings |
| 💰 **Pay by title** | Data Analyst has the lowest yearly median of the titles shown (**$90K**). Senior Data Scientist and Machine Learning Engineer sit near the top, at about $155K |
| 📈 **Seniority pays** | Moving from the regular to the senior title adds about **$17K** for analysts ($90K to $107K), **$21K** for data engineers, and **$31K** for data scientists |
| ⚖️ **Hourly and yearly pay differ** | Data Engineers have a higher hourly median ($59.16) than Senior Data Scientists ($49.90), even though Senior Data Scientists have the higher yearly median |
| 📉 **A slowing year** | Monthly postings fall from roughly 55K in January to about 14K in the autumn, with a rebound at the end of the year |

### 🟠 A closer look at Data Analyst (drill-through page)

| | Finding |
|---|---|
| 💵 **Pay** | Median **$90K a year** and **$32.50 an hour** |
| 🏠 **Work from home** | Only **10%** of postings mention it |
| 🎓 **Degree** | **39%** of postings do not mention a degree requirement |
| 🏥 **Health insurance** | Mentioned in **15%** of postings |
| 🕒 **Schedule** | **88%** full-time, 7% contractor, 2% internship, 2% part-time |
| 🌍 **Where** | Postings come from around the world, with the biggest concentration in the United States and clusters across Europe |
| 🔎 **Where they're posted** | LinkedIn is the most common platform by a wide margin |

> Salary figures can only come from postings that include pay, and they are in US dollars. Pay in other countries can look quite different, so treat these as a picture of this dataset, not a forecast for any one market.

---

## 📊 The dashboard

### Main page: Data Jobs Dashboard
![Data Jobs Dashboard](dashboard/data_jobs_dashboard.png)

### Drill-through page: Data Analyst
![Job Title Drill Through](dashboard/job_title_drill_through.png)

**How to use it:**
1. Open the `.pbix` file in **Power BI Desktop** (free).
2. Pick a job title in the **Job Title** dropdown to filter the whole page.
3. Click **Drill Through Job Title** to open the detail page for that title. Use the back arrow to return.

---

## 🧩 What's in the report

| Page | Visuals |
|---|---|
| **Data Jobs Dashboard** | Job title slicer, KPI cards (job count, star rating, median salaries), a line chart with trend line for 2024, a scatter plot of hourly against yearly pay with a trend line, a bar chart of job counts, and a table with data bars and trend sparklines |
| **Job Title Drill Through** | Gauges for median pay, donut charts for work from home, degree mention and health insurance, a world map of job locations, a bar chart of posting platforms, and a treemap of schedule types |
| **Practice pages** | Pages where I tried out chart types, maps, tables, cards, and slicers while working through the course |

---

## 📁 Repository structure

```
data-jobs-power-bi-dashboard/
├── dashboard/     screenshots of the two report pages
└── powerbi/       the Power BI report (.pbix)
```

---

## 📚 Data and credit

The data is Luke Barousse's real-world data job postings dataset from 2024, shared with his free Power BI course. It covers about 479,000 postings across ten job titles such as Data Analyst, Data Engineer, Data Scientist, Business Analyst, and Software Engineer.

- **Course and dataset:** [Luke Barousse, Power BI for Data Analytics](https://www.lukebarousse.com/powerbi) (8+ hours, free on YouTube)
- **What I did:** worked through the course in Power BI Desktop and built the dashboard and drill-through page shown above.

<div align="center">

**Abdullah Mustafa** · Data Analyst · Cairo, Egypt

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6F9C97,50:305753,100:1F3A37&height=80&section=footer" width="100%" />

</div>
