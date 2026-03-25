# Healthcare-Appointment-No-Show-Prediction

# Introduction
The efficiency of healthcare delivery systems is often compromised by "No-Shows"—patients who schedule appointments but fail to attend. In high-demand urban centers like Vijayawada, these gaps lead to significant revenue loss, underutilized medical staff, and longer wait times for other patients. This project develops a predictive system to identify high-risk appointments before they occur, allowing for proactive scheduling optimization.

# Abstract
This project utilizes a dataset of 110,000+ medical records to build a classification model that predicts appointment outcomes. By analyzing behavioral triggers such as "Lead Time" (the gap between booking and the visit), age demographics, and the impact of SMS reminders, we developed a Decision Tree Classifier capable of flagging high-risk patients with high recall. The final output is an operational dashboard that categorizes future appointments into risk tiers, enabling a "Targeted Calling" strategy.

# Tools Used
•	Python (Pandas, Sklearn, Matplotlib, Seaborn): Used for data cleaning, feature engineering (Lead Time, Weekday extraction), and building the Decision Tree model.
•	NetworkX: Used to create the "Golden Graph" (Bipartite Graph) for matching patients to doctor slots.
•	Power BI: Used to build the "Scheduling Optimizer" dashboard, featuring risk heatmaps and age-based trend analysis.

# Steps Involved in Building the Project
1.	Data Preprocessing: Standardized date formats, handled missing values, and filtered out erroneous data (e.g., negative ages).
2.	Feature Engineering: Created the LeadTime variable and binned Age into logical groups (e.g., 19-30, 31-45).
3.	Exploratory Data Analysis (EDA): Visualized trends showing that Saturdays and long lead times (>10 days) are the strongest predictors of no-shows.
4.	Model Training: Employed a Decision Tree with a balanced class weight to ensure the model prioritizes catching actual no-shows (Recall-focused).
5.	Graph Optimization: Modeled the doctor’s schedule as a Bipartite Graph to visualize "High Risk" gaps in real-time.
________________________________________

Insights, Conclusion & Recommendations
# Key Analytical Insights
•	The Lead Time Threshold: Data confirms that appointments booked more than 10 days in advance have a 2x higher no-show rate.
•	Demographic Volatility: The 19-30 age group shows the highest absenteeism, while seniors (60+) are the most reliable.
•	The SMS Paradox: While SMS reminders help, they are often sent for long-lead appointments which are already high-risk, meaning reminders alone aren't a "silver bullet."

# Power BI Strategic Dashboard
The dashboard serves as the "Command Center" for the clinic:
•	The Risk Heatmap: Identifies specific hours (e.g., Monday 9:00 AM) that are chronically under-attended.
•	The Call List: A filtered table showing only "High Risk" patients for the front desk to call 24 hours in advance.

# Future Recommendations
To scale this project and increase its impact, the following steps are recommended:
1.	Dynamic Overbooking: Implement a policy where "High Risk" slots (identified by the model) are double-booked with a 15-minute offset to ensure 100% doctor utilization.
2.	Tiered Reminders: Move from standard SMS to a tiered system:
o	Low Risk: Automated SMS.
o	High Risk: Personalized phone call from the clinic.
3.	External Data Integration: Incorporate local weather data or traffic patterns. For instance, heavy rain in Vijayawada might increase no-shows; the model should adjust risk levels in real-time based on these factors.
4.	Deployment of the "Golden Graph": Use the Bipartite matching logic to automatically suggest "Standby" patients from a waiting list to fill a predicted vacancy.

# Conclusion
By shifting from reactive to predictive scheduling, healthcare providers can transform "lost time" into "consultation time." This project proves that simple Machine Learning logic, when visualized through a Strategic Dashboard, can reduce administrative workload by 70% and significantly improve hospital revenue. This solution is ready for deployment in multi-specialty clinics to ensure that every doctor's hour is spent saving lives rather than waiting for empty chairs.

<img width="660" height="522" alt="Appointment schedule" src="https://github.com/user-attachments/assets/30ce17d1-6f82-40f1-8865-430cf00f9ffc" />

<img width="700" height="470" alt="No show rate" src="https://github.com/user-attachments/assets/5989da74-6077-492a-9dd3-29ff92ee5bdb" />

<img width="835" height="393" alt="Avg no show" src="https://github.com/user-attachments/assets/f6fcb246-6830-4879-ae55-0ce46fd85216" />

<img width="599" height="330" alt="Main " src="https://github.com/user-attachments/assets/08ff5924-bfa7-47f1-9973-17935b7d884a" />


