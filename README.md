USA Financial Data Analysis Dashboard

Project Overview
This project is an end-to-end financial data analysis and automation project created to analyze USA customer financial data and generate meaningful business insights.The project uses 3 input files and combines automation, data processing, and Business Intelligence tools to transform raw financial data into an interactive Power BI dashboard.
The workflow uses:
Microsoft Outlook → Power Automate → API → Google Drive → Python → Power BI
The project focuses on customer financial behaviour, credit analysis, potential customer identification, LTV analysis, loan distribution, and customer segmentation.

Project Objective
The main objective of this project is to automate and simplify the financial data-processing workflow and create an interactive dashboard that can help businesses make data-driven decisions.
The project addresses 10 business requirements related to:
Financial KPIs
Customer age analysis
Credit limits
Credit mix
Payment behaviour
Potential customers
Credit enquiries
LTV scores
Loans and credit cards
Loan distribution

Project Workflow:-


                  ┌─────────────────┐
                  │ Microsoft       │
                  │ Outlook         │
                  └────────┬────────┘
                           ↓
                  ┌─────────────────┐
                  │ Power Automate  │
                  └────────┬────────┘
                           ↓
                  ┌─────────────────┐
                  │ API Integration  │
                  └────────┬────────┘
                           ↓
                  ┌─────────────────┐
                  │ Google Drive    │
                  └────────┬────────┘
                           ↓
                  ┌─────────────────┐
                  │ Python          │
                  │ Cleaning &      │
                  │ Processing      │
                  └────────┬────────┘
                           ↓
                  ┌─────────────────┐
                  │ Power BI        │
                  │ Data Modeling   │
                  │ DAX & Dashboard │
                  └────────┬────────┘
                           ↓
                  ┌─────────────────┐
                  │ Business        │
                  │ Insights        │
                  └─────────────────┘
Tools & Technologies
Tool	                   Purpose
Microsoft Outlook  	Receiving the financial data files
Power Automate	    Automating the file workflow
API	                Data integration and transfer
Google Drive	      File storage and management
Python            	Data cleaning and processing
Power BI	          Data modeling, analysis, and visualization
DAX	                Creating calculated measures and business calculations 


Power BI Dashboard
The final dashboard provides an interactive view of the USA financial data.
Key Performance Indicators
The dashboard includes:
Average Annual Income
Average Credit Utilisation
Average Number of Delays in Payment
Average Monthly Balance
These KPIs provide a quick overview of the financial characteristics of the customers.

📈 Analysis Performed
1. Age & Changed Credit Limit
The dashboard analyzes the relationship between customer age and changes in credit limits.
This helps understand whether credit-limit changes vary across different customer ages.

2. Age Distribution
A distribution chart was created to understand the frequency of different customer ages.
This provides an overview of the customer demographic structure.

3. Age Group & Credit Mix
Customers were categorized into age groups using the given business rules:
Age	Age Group
14–19	Teen
19–25	Young Adult
25–35	Old Adult
35–45	Old1
>45	Old2
The dashboard compares these age groups with different credit-mix categories and credit scores.

4. Payment Behaviour by Credit Mix
The dashboard analyzes how frequently different payment behaviours occur within different credit-mix categories.
This helps understand customer payment patterns and credit behaviour.

5. Potential Customer Identification
The project identifies potential customers based on their age groups and financial behaviour.
This analysis can help identify suitable customer groups for loan-related marketing.

6. Potential Customer Identification
The project identifies potential customers based on their age groups and financial behaviour.
This analysis can help identify suitable customer groups for loan-related marketing.

8. Credit Enquiry Analysis
Customers with an average credit enquiry greater than 7.5 were considered potential customers according to the project requirement.
A table was created to show:
Age
Average Credit Enquiries
Potential Customer Status

💳 7. LTV Score & Promotions
The project calculates the Lifetime Value (LTV) for different age groups.
The given formula is:
LTV =
(0.3 × Average Annual Income)
− (0.15 × Average Days in Delay)
+ (0.4 × Average Credit Score)
+ (0.075 × Average Amount Invested)
+ (0.075 × Average Monthly Balance)
The credit score is calculated using the specified scoring approach:
Good = 3
Bad = 0
The LTV score is then used to assign promotional offers.
Promotion Rules
LTV	Promotion
> 80,000	30% off on online purchases + Home Loan at 4% interest
60,000–80,000	15% off on online purchases + 10,000 worth gift hampers
50,000–60,000	Any loan at 5% interest rate

💰 8. Loans & Credit Cards by Age
The project analyzes the average number of loans and credit cards held by customers at different ages.
The Power BI dashboard uses a line chart to compare:
Average Number of Loans
Average Number of Credit Cards
This helps identify trends in credit usage across different age groups.

🏦 9. Loan Distribution
A loan distribution visual was created to show the count of different loan types.
The dashboard contains loan categories such as:
Auto Loan
Credit-Builder Loan
Debt Consolidation Loan
Home Equity Loan
Mortgage Loan
Not Specified
Payday Loan
Personal Loan
Student Loan
This helps identify popular loan types and can support future promotional strategies.
📷 Dashboard Preview
https://github.com/AayushChaudhary2026/Financial-Dashboard/blob/main/Dashboard%20Part-1.png
https://github.com/AayushChaudhary2026/Financial-Dashboard/blob/main/Dashboard%20Part-2.png

🔗 End-to-End Solution
3 Input Files
      ↓
Microsoft Outlook
      ↓
Power Automate
      ↓
API
      ↓
Google Drive
      ↓
Python
      ↓
Data Cleaning & Processing
      ↓
Power BI
      ↓
DAX Calculations
      ↓
Interactive Dashboard
      ↓
Financial Insights

👨‍💻 Author
Aayush Chaudhary
B.Tech — Computer Science & Engineering

Skills
Power BI Python SQL Excel DAX Power Automate API Google Drive Data Analytics

⭐ Conclusion

The USA Financial Data Analysis Dashboard is an end-to-end Business Intelligence project that combines automation, Python data processing, API integration, and Power BI visualization.

Using only 3 input files, the project demonstrates how raw financial data can be processed and transformed into an interactive dashboard containing meaningful insights about customers, credit behaviour, loans, LTV scores, and potential customer segments.

This project showcases practical skills in Data Analytics, Business Intelligence, Automation, Python, Power BI, and DAX.





