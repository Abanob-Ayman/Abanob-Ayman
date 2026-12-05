<img src="https://capsule-render.vercel.app/api?type=soft&color=0:0A2540,50:0B3D66,100:1E5FA8&height=190&section=header&text=Abanob%20Ayman%20Nassif&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=42&desc=Data%20Engineering%20%C2%B7%20SQL%20%2F%20PL%2FSQL%20%C2%B7%20Front-End&descAlignY=62&descSize=18" width="100%" alt="Abanob Ayman Nassif" />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=2800&pause=700&color=7DD3FC&center=true&vCenter=true&width=620&lines=ETL+and+data+pipelines+in+Python;SQL+%26+PL%2FSQL+on+Oracle+and+MySQL;Star+schema+data+warehousing;React+and+JavaScript+front-ends" />
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=2800&pause=700&color=0B3D66&center=true&vCenter=true&width=620&lines=ETL+and+data+pipelines+in+Python;SQL+%26+PL%2FSQL+on+Oracle+and+MySQL;Star+schema+data+warehousing;React+and+JavaScript+front-ends" alt="ETL and data pipelines in Python, SQL and PL/SQL on Oracle and MySQL, star schema data warehousing, React and JavaScript front-ends" />
  </picture>
</p>

<p align="center">
  <a href="mailto:aymanabanob151@gmail.com"><img src="https://img.shields.io/badge/Email-aymanabanob151%40gmail.com-0B3D66?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/abanob-ayman-a108a1344"><img src="https://img.shields.io/badge/LinkedIn-Abanob%20Ayman-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://abanob-ayman.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-Live-111827?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <img src="https://img.shields.io/badge/Minia%2C%20Egypt-38BDF8?style=flat-square&logo=googlemaps&logoColor=white" alt="Minia, Egypt" />
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B3D66,50:1F6FEB,100:38BDF8&height=3" width="100%" alt="" />

## About

I study Computer Science with a specialization in Artificial Intelligence at the Faculty of Computers and Artificial Intelligence, Minia National University, and expect to graduate in May 2028. My focus is data engineering: Python data processing, SQL and PL/SQL, ETL and data pipelines, backed by applied training in data analysis, machine learning and deep learning. I also build responsive web interfaces in HTML, CSS, JavaScript and React.

I am currently learning Microsoft Azure data technologies: Data Factory, Azure SQL, Blob Storage, Synapse, Microsoft Fabric and Databricks.

## What I work with

| Area | Tools and skills |
| --- | --- |
| Programming | Python, JavaScript, SQL, PL/SQL, PHP, C++, C# |
| Data engineering | ETL, data pipelines, data ingestion, CSV / Excel / API processing, data cleaning, data transformation |
| Data warehousing | Star schema design, fact and dimension tables, SCD Type 2, analytical reporting |
| Data analysis | Pandas, NumPy, Jupyter Notebook |
| Visualization | Matplotlib, Seaborn |
| Machine learning | scikit-learn, TensorFlow, Keras |
| Databases | Oracle, MySQL, SQL (joins, subqueries, GROUP BY, CTEs, window functions, stored procedures, functions, triggers, database design) |
| Front-end | HTML5, CSS3 (Flexbox, Grid), JavaScript and DOM manipulation, responsive design, React with Vite and React Router, Bootstrap |
| Tools | Git, GitHub, Visual Studio Code |

<p align="left">
  <img src="https://skillicons.dev/icons?i=python,javascript,html,css,mysql,react,bootstrap,git,github,vscode,jupyter,tensorflow" alt="Python, JavaScript, HTML, CSS, MySQL, React, Bootstrap, Git, GitHub, VS Code, Jupyter, TensorFlow" />
</p>

<p align="left">
  <img src="https://img.shields.io/badge/Oracle-PL%2FSQL-C74634?style=flat-square" alt="Oracle PL/SQL" />
</p>

## How I build with data

```mermaid
flowchart LR
    A["Sources<br/>CSV · Excel · APIs"] --> B["Ingestion<br/>Python · pandas"]
    B --> C["Transform<br/>clean · join · aggregate"]
    C --> D["Warehouse<br/>star schema · SCD Type 2"]
    D --> E["Analytics<br/>SQL · Matplotlib · Seaborn"]
    D --> F["Reporting<br/>stored procedures · views"]

    classDef src fill:#0B3D66,stroke:#0B3D66,color:#ffffff
    classDef proc fill:#1F6FEB,stroke:#1F6FEB,color:#ffffff
    classDef store fill:#0F766E,stroke:#0F766E,color:#ffffff
    classDef out fill:#6D28D9,stroke:#6D28D9,color:#ffffff

    class A src
    class B,C proc
    class D store
    class E,F out
```

## How I build interfaces

```mermaid
flowchart LR
    G["Layout<br/>HTML5 · CSS Grid"] --> H["Behaviour<br/>JavaScript · DOM"]
    H --> I["Components<br/>React · Vite · Router"]
    I --> J["Ship<br/>responsive · GitHub Pages"]

    classDef ui fill:#0B3D66,stroke:#0B3D66,color:#ffffff
    classDef js fill:#1F6FEB,stroke:#1F6FEB,color:#ffffff
    classDef react fill:#0F766E,stroke:#0F766E,color:#ffffff
    classDef ship fill:#6D28D9,stroke:#6D28D9,color:#ffffff

    class G ui
    class H js
    class I react
    class J ship
```

## Projects

### [Restaurant Database & Data Warehouse](https://github.com/Usf132/restaurant-db-data-warehouse)

Team project in Oracle and PL/SQL: a database for restaurant operations (customers, reservations, orders, payments, menu, inventory and purchasing) with a normalized OLTP schema, stored procedures, functions and triggers for inventory deduction, order totals and price auditing, plus a star-schema data warehouse for sales and purchasing analytics (five fact tables, conformed dimensions, SCD Type 2 history). My work on it was in SQL and PL/SQL.

`Oracle` `PL/SQL` `SQL*Plus` `Star Schema`

### [Drug Safety Intelligence Platform](https://github.com/Abanob-Ayman/Drug-safety-Intelligence-Platform)

I was responsible for the web interface: a responsive React and Vite front end for exploring reported drug-event data, with dashboard metrics, drug search, report views and an assistant panel, built against a planned openFDA / RxNorm pipeline. It currently runs on clearly labelled demo data, not live FDA figures.

`React` `Vite` `React Router` `Recharts` `Three.js`

### [FCAI Timetable](https://github.com/Abanob-Ayman/FCAI-STUDENT-TIMETABLE)

A frontend-only timetable application for the Faculty of Computers and Artificial Intelligence at Minia National University. Pick your level, group and section and get your own weekly schedule; the choice is saved on the device and the timetable can be exported to PDF.

`HTML5` `CSS3` `JavaScript (ES6)` `localStorage` · [Live demo](https://abanob-ayman.github.io/FCAI-STUDENT-TIMETABLE/)

### [WARD Coffee House](https://github.com/Abanob-Ayman/WARD-Coffee-House)

A responsive coffee-house website built as the final front-end project of the NTI Full Stack .NET training track: fixed navigation, menu sections and a mobile-friendly layout.

`HTML5` `CSS3` `Bootstrap 5` `JavaScript`

### [Personal Portfolio](https://github.com/Abanob-Ayman/portfolio)

My personal site: profile, skills and selected projects, with an Arabic / English language switch.

`HTML5` `CSS3` `JavaScript` · [Live site](https://abanob-ayman.github.io/portfolio/)

## Experience and training

**Full Stack .NET track internship** - NTI · 3 months<br/>
Three-month internship in the .NET track. The WARD Coffee House website was the final front-end project of this track.

**Data Engineer scholarship - DEPI (Digital Egypt Pioneers Initiative)** · 6 months<br/>
Six-month scholarship program as a Data Engineer.

## Education

**Minia National University** - Faculty of Computers and Artificial Intelligence<br/>
B.Sc. Computer Science, Artificial Intelligence track · Expected May 2028

## Certifications and courses

| Program | Provider | Details |
| --- | --- | --- |
| PHP Development Stack | ITI | 90 hours, score 100% |
| Building Web Applications using PHP & MySQL | ITI Mahara-Tech | 2025 |
| Mastering OOP using C++ | ITI Mahara-Tech | 2025 |
| Python Programming Basics | ITI Mahara-Tech | |
| Practical Machine Learning for Data Scientists | ITI Mahara-Tech | 2026 |
| Applied Deep Learning | ITI Mahara-Tech | 2026 |
| Developing Gen-AI Powered and Agentic Applications | ITI Mahara-Tech | 2026 |
| Machine Learning Training | NTI & ITIDA | 120 hours, score 75% |
| Data Science & Analytics | HP LIFE | |
| Microsoft Certified: Azure AI Fundamentals (AI-900) | Microsoft | |
| AI & Machine Learning Foundations | Sprints | |
| Computer Network Fundamentals | ITI Mahara-Tech | |

**Languages:** Arabic (native) · English (upper-intermediate, B2)

## Contact

- Email: [aymanabanob151@gmail.com](mailto:aymanabanob151@gmail.com)
- LinkedIn: [linkedin.com/in/abanob-ayman-a108a1344](https://www.linkedin.com/in/abanob-ayman-a108a1344)
- Portfolio: [abanob-ayman.github.io/portfolio](https://abanob-ayman.github.io/portfolio/)

Open to internships and junior roles in data engineering, data analysis and front-end development.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E5FA8,50:0B3D66,100:0A2540&height=110&section=footer" width="100%" alt="" />
