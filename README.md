# 🏨 Hotel Performance Dashboard

## 📄 Overview  
This is a Power BI project that visualizes hotel operational performance.  
It helps hotel managers and analysts explore key metrics like occupancy, revenue, and booking trends.

## 🎯 Objective  
To provide a clear, interactive dashboard that enables data-driven decisions in hotel operations by showcasing KPIs such as RevPAR, ADR, and occupancy rate.

## 🚀 Key Features  
- Revenue analysis: total revenue, ADR, RevPAR  
- Occupancy overview over time  
- Booking trends: total bookings, cancellations  
- Interactive filters by date, location, room type  
- Dynamic visuals and KPI indicators  

## 🛠 Tools & Technologies  
| Tool / Technology | Purpose |
|-------------------|---------|
| Power BI Desktop | Create and view the dashboard |
| Excel / CSV | Data source format |
| DAX | Build calculated measures / KPIs |
| Star Schema | Data model design structure |

## 📊 Data Modeling  
- **Fact Table**: booking & revenue data  
- **Dimension Tables**: date, customer, room type, location  
- Designed as a Star Schema for performance and clarity

## 📈 Key Performance Indicators (KPIs)  
| KPI             | Description                         |
|------------------|-------------------------------------|
| **RevPAR**        | Revenue per available room         |
| **ADR**           | Average daily rate per occupied room |
| **Occupancy %**   | Percentage of rooms occupied        |
| **Total Bookings** | Count of all bookings              |
| **Cancellations** | Count of canceled bookings          |

## 👤 My Role  
- Data cleaning and transformation  
- Building the star schema data model  
- Writing DAX measures for KPIs  
- Designing and building interactive dashboard visuals  

## 📂 Project Files  
- `Hotel Dashboard.pbix` — Power BI dashboard file  

## 🧭 How to Use  
1. Download the `Hotel Dashboard.pbix` file  
2. Open it in **Power BI Desktop**  
3. Explore dashboards via visuals and filters  
4. Optionally, connect your own dataset for analysis  

## 💡 Insights You Can Gain  
- Trends in occupancy and revenue over time  
- High and low performing periods  
- Booking vs cancellation behavior  
- Support price, marketing, and operations decisions  

## 🛠 Future Enhancements  
- Add forecasting for revenue / occupancy  
- Integrate real-time data (SQL, APIs)  
- Add customer segmentation analysis  
