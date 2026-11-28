# FINOVA FINANCIAL GROUP | Risk and Financial Impact Analysis

_Moses Noah, October 2026._

## Project Overview

This project analyzes fictional banking data including transactions, location, and customer data, to uncover the risk exposure of a finance company and the impact of a cybersecurity incident that led to the leakage of several customer data.

## Business Problem

In August 2026, Finova detected unauthorized access to a portion of its customer information following a broader cyberattack targeting financial institutions.

The exposed information included customer contact details such as email addresses and phone numbers. Although the company's core banking and transaction systems were not reported to have been compromised, the incident created significant concerns around customer security, fraud exposure, operational risk, and customer trust.

The Executive Board has requested a thorough analysis to investigate the business impact of the incident and provide evidence-based recommendations.

## Data Source

The dataset for this project was provided by Databeauty Tribe as part of its 2.0 Data Challenge.

The dataset consists of 12,000 transaction records with accompanying channel, transaction type data, and a calendar table. The dataset also includes location (branches), customer details and customer account data.

## Data Preparation

**Tools Used:** The raw dataset was cleaned and transformed using Power Query. Data modeling and visualization (including measures and KPI engineering with DAX) was done in Power BI Desktop and published to Power BI Service for sharing.

**Data Cleaning & Transformation:**

* Applied the right data type to each feature in the dataset i.e Text for textual data and identifiers, Currency for monetary records, Number for numerical records, and Date for date records.
* Removed duplicate transaction records after confirming each duplicate is a pure copy of the other. This prevents inflation of transaction records and values.
* Handled missing transaction amounts by creating a 'Missing Transaction Value' measure based on the average transaction amount, after investigating Transaction Amount distribution. This was done to present an estimate of missing Transaction Amounts to the stakeholders without manufacturing financial data or altering transaction records.
* Created Age Group feature in the Customer dimension table from Age column, using the following categorization:
  * Youths (18-29)
  * Adults (30-39)
  * Middle-Aged (40-49)
  * Late Middle-Aged (50-59)
  * Seniors (60+)
* Isolated Pending Transactions with no real resolution in the dataset. This makes sure transaction aggregates is not skewed by status and presents a data quality issue for stakeholders and the data engineering team to investigate.
* Confirmed referential integrity from Transactions to all dimensions and relating dimensions with each other to make sure there are no orphan records.
* Performing referential integrity between Customers and Accounts revealed 216 Customers who have no Account record, while these individuals have no accounts, they still pose a legal risk as they could be scammed by imposters posing as FINOVA.
* Merged Branch and Region tables to unify branches and location data into one cohesive dimension table. This further simplifies and optimize the data model, thereby improving model performance.

*Excerpt of raw dataset:*
![Excerpt of raw dataset](Screenshots/Raw-Dataset1.PNG)
![Excerpt of raw dataset](Screenshots/Raw-Dataset2.PNG)

*Excerpt of cleaned dataset:*
![Excerpt of cleaned dataset](Screenshots/Cleaned-Dataset1.PNG)
![Excerpt of cleaned dataset](Screenshots/Cleaned-Dataset2.PNG)

**Data Model:** The dataset was standardized into eight tables namely Fact_Transactions, Dim_Customers, Dim_Accounts, Dim_Channel, Dim_TransactionType, Dim_Branches, Calendar and Targets. The data was structured into a Snowflake Schema with filter directions in the following order.

* `Dim_Channel -> Fact_Transactions`
* `Dim_TransactionTypes -> Fact_Transactions`
* `Dim_Branches -> Fact_Transactions`
* `Dim_Customers -> Dim_Account -> Fact_Transactions`
* `Targets <-> Calendar -> Fact_Transactions`
![Data Model](Screenshots/Data-Model.PNG)

**Calculated Measures:** The following measures were created in Power BI Desktop using DAX to dynamically quantify risk and performance metrics. Each measure is supported with label measures for added context.

* **Capital at Risk:** Total customer balance at risk.
* **Exposed Customers:** Number of customers whose data was exposed in the attack.
* **Exposure-to-Fraud Conversion Rate:** Percentage of exposed customers who subsequently initiated a fraud transaction.
* **Fraud Rate:** Percentage of fraud transactions to total transactions.
* **Fraud Hit Rate:** Percentage of suspicious transactions later confirmed to be fraudulent.
* **Gross Transaction Value:** Gross total of transaction amounts.
* **Total Revenue:** Total fees collected on transactions.
* **Take Rate:** Percentage of total fees to total transaction value.
* **Revenue Change After Data Breach:** Percentage drop/rise in revenue performance after the attack.
* **Transactions Change After Data Breach:** Percentage drop/rise in transaction volume after the attack.
* **Suspicious Transactions Rate:** Percentage of suspicious transactions to total transactions.
* **Max Fraud Cases:** Sum of target fraud cases.
* **Revenue Target:** Sum of revenue targets.
* **Transactions Target:** Sum of transaction targets.
* **Transactions Volume:** Total count of transactions.

**Data Visualization:** Three interactive report pages were created, one for each stakeholder audience (CEO, CRO and CRO). Each report page contains multiple charts that reveal risk impact and business performance.

* Cards to show KPIs and their context label
* Line chart to show Revenue and Transactions performance over time
* Column and Line chart to show Revenue, Transactions and Fraud Transactions against targets
* Column and Bar charts to show business performance contributors and risk hotspots
* Donut charts to show Customers, Accounts and Transaction status

*Excerpt of report pages:*
![CEO Report](Report-Pages/CEO-Report.jpg)

![CRO Report](Report-Pages/CRO-Report.jpg)

![CFO Report](Report-Pages/CFO-Report.jpg)

[click this link to interact with the report online](https://app.powerbi.com/view?r=eyJrIjoiNTE3NGJlOTUtNWYwZi00NGNmLTgzODItNWQyMWVjNzc2ZjZmIiwidCI6ImJmZDA1N2Q1LThjNjQtNDEyNi1iOGQ3LTFkOGUxMWI4NGU5YSJ9)

## Insights

### Business Risk (CEO):

* Monthly revenue dropped by -0.93% after the attack, from an average of ₦399.4K in 2026, transactions on the other hand rose by 3.74% from a monthly average of 588 transactions. This indicates a margin squeeze and was caused by a change in customer transaction behavior.
* Distribution analysis of transaction amount in Aug 2026 revealed that the mean transaction amount dropped to around ₦20K, this suggests a drop in customer confidence in Finova, most likely due to news about the attack.
* The security incident led to the leakage of information of 398 customers (49.8% of customers), with a combined value of ₦349.3M (51.2% of total business value).
  This poses a serious threat as a successful access to customer accounts by bad actors can potentially lead to a loss of over 50% of the Finova's value.
* 27% of customers (216 customers) have no account with FINOVA, 96 of these customers have their data exposed in the attack. While these individuals possess no assets at risk with FINOVA, they do pose a legal risk to Finova as they could be scammed by Finova impersonators.
* While Youths are the single most exposed age group in the attack at 93 customers (23.4% of exposed customers), more vulnerable age groups consisting of Seniors and Middle to Late Middle-Aged adults actually accounts for the majority of exposed customers (59.5% of exposed customers totaling 237 customers). These age groups are especially vulnerable due to their less tech savvy nature compared to Youths and fresh Adults, this increases their chances of falling for spam and/or phishing attacks by bad actors.
* Current accounts contain the most capital at risk at ₦204M, followed by Premium accounts at ₦162M and Business accounts at ₦156M, this exposes a serious vulnerability in the business as these accounts are the major sources of cash flow and represents Finova's most lucrative relationships.
* Failure to secure and reassure this customer base can lead to a massive financial churn which could severely affect revenue generation.
* While account types tell a story of financial threat, Customer Segments tell a different story. Segment exposure analysis reveals the Retail segment to be the most exposed segment at 224 customers (56.3% of exposed customers worth ₦350.8M).
  The Retail customer segment mainly consists of everyday users and small/micro businesses, they represent the mass market reach of the business and heavily influence public reputation of the business. Panic induced fear from news about the data breach in this customer segment could hurt Finova's reputation.

### Fraud and Suspicious Activities (CRO):

* Finova recorded a total of 71 fraud transactions from Jan-2025 to August-2026 at a rate of 0.59% of total transactions (63 of which were successful), with a combined value of ₦4.63M exposed, but consistently performed under set fraud transaction limits. Assuming Finova's fraud transaction capturing system successfully and accurately captures all fraud transactions, this may suggest an effective fraud capturing system.
  It is worth noting that fraud transactions climbed from an average of roughly 3 fraud transactions per month to 9 fraud transactions after the attack. This was most likely a consequence of the data breach, indicating possible transactions initiated by bad actors. (Enemies at the gate)
* Suspicious transaction on the other hand occurred at a rate of 2.71% (325 transactions) with a Fraud Hit rate of 21.8%, this indicates a false positive rate of 78.2%.
  This points to possible poor operational efficiency as each of those suspicious transactions had to be confirmed by fraud analysts. While a Fraud Hit rate of 21.8% is good for Finova, burning labor on 78.2% false positives is quite inefficient.
* With an Exposure-to-Fraud Conversion Rate of 2.26%, 9 of the 398 customers whose data was exposed in the attack have so far initiated a successful fraud transaction.
  This points to a possible link between leaked data and fraud transactions, suggesting some customers might've fallen for targeted cyber attacks that gives bad actors access to the customer's banking credentials. This is a significant signal for Finova to act fast.
* 54.9% of fraud transactions (39 transactions) was initiated by customers in the Retail segment and coincidentally, 4 of the 9 data-exposed customers who subsequently initiated a fraud transaction were from the Retail segment.
  This indicates the Retail segment is the most exposed segment of Finova's customer base, and with the Retail segment being a major driver of transactions and revenue (57.6% and 57.3% respectively), this exposure poses a serious financial and operational risk to Finova.
* Mobile App was the most exposed transaction channel, facilitating 22.5% of fraud transactions. Mobile App also had the highest Fraud Hit Rate at 29.1%.
  This shows Mobile App to not only be the most exposed transaction channel, but also the most effective fraud transaction channel, painting Mobile App as major risk hotspot for Finova.
* While Deposits (inbound transactions) recorded the highest number of fraud transactions, outbound transactions such as Bill Payment, Cash Withdrawal and Card Payment accounted for the majority fraud transactions with a combined 80.3% of fraud transactions, exposing a total value of ₦3.45M.
  This shows outbound channels to be a major risk hotspot for Finova.

### Business Performance (CFO):

* Finova recorded a total 11.98K transactions between Jan 2025 and Aug 2026 with an average of 599 monthly transactions, processing a gross transaction value of ₦872.33M, 0.53% (₦4.63M) of which was exposed and likely lost to fraudulent transactions.
  Finova operated at a take rate of 0.96%, generating ₦8.36M in revenue from transaction fees.
* While trend analysis showed steady month over month transaction performance with no major swings to the upside or downside, monthly transactions consistently performed below set targets. The same is true for revenue performance.
  Steady monthly performance suggests Finova operates a healthy business while consistent underperformance might be a signal to revise target projections.
* The South cluster of branches, including South-East, South-South and South-West, had the highest performance in revenue and transactions, contributing a combined 59.45% of revenue and 59.49% of transactions. This indicates the geographical south to be Finova's strongest customer base.
* Its worth noting that while the geographical south performed the best in revenue, Borno (a state in the North-East) had the highest revenue and transaction performance of any single state.
* The Retail customer segment performed the best in transactions and contributed 57.3% of revenue totaling ₦4.8M. This indicates the Retail customer segment is a major driver of Finova's business performance.
* Revenue and transaction performance across transaction types and channels showed very minimal variation, with a maximum categorical difference of ₦80K for transaction types and ₦100K for channels.
  This indicates a moderate distribution of performance across transaction types and channels, suggesting equal importance of transaction types and channels to Finova's business performance.

## Reccomendations

* **Execute a VIP Retention Protocol:** To combat the margin squeeze and reverse the drop in high-value transactions, mandate immediate, one-on-one outreach by account managers to all exposed Premium and Business account holders. Securing these specific relationships is critical to locking down the ₦318M in at-risk capital and restoring the confidence required for them to resume high-yield transactions.
* **Deploy a Targeted Anti-Phishing Campaign for Vulnerable Demographics:** Since nearly 60% of exposed customers are in older, less tech-savvy age brackets, Finova must preempt secondary attacks (social engineering). Launch an immediate, plain-language SMS and email campaign specifically warning Seniors and Middle-Aged users about post-breach phishing tactics to prevent bad actors from exploiting the leaked data.
* **Implement a Mass-Market Communication Strategy:** To mitigate the reputational threat driven by the 224 exposed Retail customers, push a transparent, automated reassurance campaign through the mobile app and social channels. Providing the mass market with clear, proactive updates will stabilize public sentiment.
* **Optimize Fraud Detection Rules to Reduce False Positives:** With a false positive rate of 78.2%, Finova is burning valuable labor on suspicious transactions that turn out to be illegitimate. The fraud capturing system should be recalibrated to improve operational efficiency for the fraud analysts, ensuring that resources are focused on the post-breach spike rather than clearing false alarms.
* **Implement Stricter Controls on Mobile App Outbound Transactions:** Since the Mobile App is the most effective fraud transaction channel (29.1% Fraud Hit Rate), and outbound categories (Bill Payment, Cash Withdrawal, Card Payment) account for 80.3% of fraud volume, Finova must act fast to secure these risk hotspots. Introducing tighter security on the Mobile App channel specifically for outbound transfers will directly limit bad actors' ability to move funds out of the system.
* **Prioritize Immediate Remediation for Data-Exposed Retail Customers:** The data shows a clear link between leaked data and successful fraud transactions that is heavily concentrated in the Retail segment (which drives 57.6% of transactions). Finova needs to immediately secure the 398 exposed accounts starting with the Retail customers by forcing banking credential resets to prevent further targeted cyber attacks and protect the core operational driver.
* **Revise Transaction and Revenue Target Projections:** Because Finova demonstrates steady month-over-month performance indicative of a healthy business, the consistent underperformance against targets indicates that the goals themselves are misaligned. Management should revise the set target projections to reflect actual historical averages, providing a more realistic benchmark for measuring true business performance, and working on improvements from there.
* **Leverage the Southern Stronghold and Replicate Borno's Success:** With the South cluster (South-East, South-South, and South-West) contributing nearly 60% of transactions and revenue, business development efforts should prioritize retaining and expanding this core geographic base. Furthermore, Finova should investigate the specific drivers behind Borno's status as the highest-performing single state to see if that success can be replicated in other northern regions.
* **Protect the Retail Segment while Maintaining Even Channel Support:** Since performance variation across transaction types and channels is minimal (maximum categorical difference of ₦80K-100K), Finova should maintain equal operational support and investment across all channels rather than heavily favoring one. Alongside this balanced approach, retention strategies must heavily target the Retail segment, as it remains the primary driver of Finova's revenue (57.3%) and transaction volume.

## Limitations

While the analysis produced meaningful insights and effective reccomendations, the following limitations to the project are worth noting.

* The dataset concludes in August 2026, which is the exact month the data breach impact became visible. Consequently, the analysis only captures the immediate, short-term shock (such as the surge in ₦20K outbound transfers). It lacks the subsequent months' data required to determine if this capital flight represents permanent customer churn or a temporary, panic-induced reaction.
* The dataset exhibits a near-perfect 50/50 split regarding the "DataExposed" status among customers. This level of symmetry is highly characteristic of synthesized or constrained data. In a real-world cyber incident, data exposure is rarely this evenly distributed, meaning some of the demographic and segment-level correlations observed might exhibit more variance in a live, unstructured banking environment.
* The fraud analysis is strictly bounded by the assumption that Finova's internal detection systems successfully and accurately captured all fraudulent activity. If bad actors successfully bypassed the system without detection during the August attack, the reported 0.59% historical fraud rate and ₦4.63M exposed value are understated, meaning the true financial exposure is higher than the data indicates.

## Conclusion

The August 2026 data breach noticeably disrupted Finova's historically stable operations, triggering a critical "trust deficit" characterized by rising transaction volumes (3.74%) but declining revenue (-0.93%). This crisis presents a dual-front vulnerability: a massive reputational and operational threat from the heavily exposed Retail base, alongside a severe liquidity risk with ₦318M tied up in vulnerable Premium and Business accounts, all while the Mobile App has emerged as the primary hotspot for successful fraud transactions. To stabilize the business and prevent financial and customer churn, Finova must immediately implement stricter outbound transaction controls on the Mobile App, recalibrate its fraud detection algorithms and execute reassurance protocols to protect both its mass-market revenue engine and its most lucrative corporate relationships.