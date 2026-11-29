# NovaPay Transaction Reliability and Customer Experience: SQL Case Study
NovaPay is a fictional Nigerian digital financial services company that allows customers to transfer money, fund their wallets, withdraw money, pay bills and make payments to merchants.

## Business Question
How do transaction reliability issues relate to customer experience and subsequent customer behaviour at NovaPay?

## Tools
Excel

Postgresql

## SQL Query
### Transaction activity
#### What transaction type do customers use the most?
```sql
SELECT Transaction_Type AS service_type,
       COUNT(DISTINCT Transaction_ID) AS transaction_volume,
	   ROUND(COUNT(DISTINCT Transaction_ID)*100.0/SUM(COUNT(DISTINCT Transaction_ID))
	   OVER(),2) AS percentage_rate_across_transaction_type
FROM fintech_transaction
GROUP BY service_type
ORDER BY transaction_volume DESC
```
#### Which transaction channel do customers use the most to carry out transactions?
```sql
SELECT Transaction_Channel AS channel,
       COUNT(DISTINCT Transaction_ID) AS transaction_volume,
	   ROUND(COUNT(DISTINCT Transaction_ID)*100.0/SUM(COUNT(DISTINCT Transaction_ID))
	   OVER(),2) AS percentage_rate_across_transaction_type
FROM fintech_transaction
GROUP BY Transaction_Channel
ORDER BY transaction_volume DESC
```
### Which states have the highest number of transactions?
```sql
SELECT Location_State AS State,
       COUNT(DISTINCT Transaction_ID) AS transaction_volume,
	   ROUND(COUNT(DISTINCT Transaction_ID)*100.0/SUM(COUNT(DISTINCT Transaction_ID))
	   OVER(),2) AS percentage_rate_across_transaction_type
FROM fintech_transaction
GROUP BY Location_State
ORDER BY transaction_volume DESC
```
## Transaction Reliability
### How many transactions were successful?
```sql
SELECT COUNT(DISTINCT Transaction_ID) AS transactions,
	   ROUND(COUNT(DISTINCT Transaction_ID)*100.0/(SELECT COUNT(DISTINCT Transaction_ID)
	   FROM fintech_transaction),2) AS percentage_change
FROM fintech_transaction
WHERE Transaction_Status = 'Successful';
```
### What transaction type have the highest success rates?
```sql
SELECT Transaction_Type AS service_type, COUNT(DISTINCT Transaction_ID) FILTER 
       (WHERE Transaction_Status = 'Successful') AS successful_transactions, 
	   COUNT(DISTINCT Transaction_ID) AS total_transaction, ROUND(COUNT(DISTINCT 
	   Transaction_ID) FILTER (WHERE Transaction_Status = 'Successful')*100.0/COUNT
	   (DISTINCT Transaction_ID),2) AS success_rate
FROM fintech_transaction
GROUP BY service_type
ORDER BY success_rate DESC
```
### Do some channels have higher success rate than others?
```sql
SELECT Transaction_channel AS channel, COUNT(DISTINCT Transaction_ID) FILTER 
       (WHERE Transaction_Status = 'Successful') AS successful_transactions, 
	   COUNT(DISTINCT Transaction_ID) AS total_transaction, ROUND(COUNT(DISTINCT 
	   Transaction_ID) FILTER (WHERE Transaction_Status = 'Successful')*100.0/COUNT
	   (DISTINCT Transaction_ID),2) AS success_rate
FROM fintech_transaction
GROUP BY channel
ORDER BY success_rate DESC
```
### What state have the highest transaction success rate?
```sql
SELECT Location_State AS state, COUNT(DISTINCT Transaction_ID) FILTER 
       (WHERE Transaction_Status = 'Successful') AS successful_transactions, 
	   COUNT(DISTINCT Transaction_ID) AS total_transaction, ROUND(COUNT(DISTINCT 
	   Transaction_ID) FILTER (WHERE Transaction_Status = 'Successful')*100.0/COUNT
	   (DISTINCT Transaction_ID),2) AS success_rate
FROM fintech_transaction
GROUP BY state
ORDER BY success_rate DESC
```
### What percentage of successful transactions were delayed?
```sql
SELECT COUNT(CASE WHEN Processing_Time_Minutes>Expected_Processing_Time_Minutes
	   THEN 1 END) AS delayed_transaction, COUNT(DISTINCT Transaction_ID) AS total_transactions,
       ROUND(COUNT(CASE WHEN Processing_Time_Minutes>Expected_Processing_Time_Minutes
	   THEN 1 END)*100.0/COUNT(DISTINCT Transaction_ID),2) AS delayed_rate
FROM fintech_transaction 
WHERE Transaction_Status = 'Successful'
ORDER BY delayed_rate DESC
```
### Which transaction types have the most delayed successful transaction?
```sql
SELECT Transaction_Type,COUNT(CASE WHEN Processing_Time_Minutes>Expected_Processing_Time_Minutes
	   THEN 1 END) AS delayed_transaction, COUNT(DISTINCT Transaction_ID) AS total_transactions,
       ROUND(COUNT(CASE WHEN Processing_Time_Minutes>Expected_Processing_Time_Minutes
	   THEN 1 END)*100.0/COUNT(DISTINCT Transaction_ID),2) AS delayed_rate
FROM fintech_transaction 
WHERE Transaction_Status = 'Successful'
GROUP BY Transaction_Type
ORDER BY delayed_rate DESC
```
### Which state have the most delayed successful transaction?
```sql
SELECT Location_State,COUNT(CASE WHEN Processing_Time_Minutes>Expected_Processing_Time_Minutes
	   THEN 1 END) AS delayed_transaction, COUNT(DISTINCT Transaction_ID) AS total_transactions,
       ROUND(COUNT(CASE WHEN Processing_Time_Minutes>Expected_Processing_Time_Minutes
	   THEN 1 END)*100.0/COUNT(DISTINCT Transaction_ID),2) AS delayed_rate
FROM fintech_transaction 
WHERE Transaction_Status = 'Successful'
GROUP BY Location_State
ORDER BY delayed_rate DESC
```
### Which channel have the most delayed successful transaction?
```sql
SELECT Transaction_Channel, COUNT(CASE WHEN Processing_Time_Minutes>Expected_Processing_Time_Minutes
	   THEN 1 END) AS delayed_transaction, COUNT(DISTINCT Transaction_ID) AS total_transaction,
       ROUND(COUNT(CASE WHEN Processing_Time_Minutes>Expected_Processing_Time_Minutes
	   THEN 1 END)*100.0/COUNT(DISTINCT Transaction_ID),2) AS delayed_rate
FROM fintech_transaction
WHERE Transaction_Status = 'Successful'
GROUP BY Transaction_Channel
ORDER BY delayed_rate DESC
```
### Which channel have the most delayed transaction?
```sql
SELECT Transaction_Channel, COUNT(CASE WHEN Processing_Time_Minutes>Expected_Processing_Time_Minutes
	   THEN 1 END) AS delayed_transaction, COUNT(DISTINCT Transaction_ID) AS total_transaction,
       ROUND(COUNT(CASE WHEN Processing_Time_Minutes>Expected_Processing_Time_Minutes
	   THEN 1 END)*100.0/COUNT(DISTINCT Transaction_ID),2) AS delayed_rate
FROM fintech_transaction
GROUP BY Transaction_Channel
ORDER BY delayed_rate DESC
```
## Customer complaints
### How many successful transactions had customer complaints?
```sql
SELECT cc.Complaint_Category AS complaints,
       COUNT(DISTINCT ft.Transaction_ID) AS transactions_with_complaints
FROM fintech_transaction ft
JOIN customer_complaints cc
ON ft.Transaction_ID=cc.Transaction_ID
WHERE ft.Transaction_Status = 'Successful'
GROUP BY complaints
ORDER BY transactions_with_complaints DESC
```
### How many complaints were resolved, unresolved and in progress?
```sql
SELECT cc.Complaint_Category AS complaints, cc.Complaint_Status AS status,
       COUNT(DISTINCT ft.Transaction_ID) AS transactions_with_complaints,
	   ROUND(COUNT(DISTINCT ft.Transaction_ID)*100.0/SUM(COUNT(DISTINCT ft.Transaction_ID))
	  OVER (PARTITION BY cc.Complaint_Category),2) AS percentage_change
FROM fintech_transaction ft
JOIN customer_complaints cc
ON ft.Transaction_ID=cc.Transaction_ID
WHERE ft.Transaction_Status = 'Successful'
GROUP BY complaints, status
ORDER BY transactions_with_complaints DESC
```
### Which complaint types had the highest percentage of complaints resolved after 24 hours?
```sql
SELECT cc.Complaint_Category AS complaints, 
       COUNT(DISTINCT cc.Complaint_ID) FILTER (WHERE Resolution_Time_Hours >= 24) AS transactions_after_24hrs,
	   ROUND(COUNT(DISTINCT cc.Complaint_ID) FILTER (WHERE Resolution_Time_Hours >= 24)*100.0/COUNT(DISTINCT cc.Complaint_ID)
	  ,2) AS percentage_change
FROM fintech_transaction ft
JOIN customer_complaints cc
ON ft.Transaction_ID=cc.Transaction_ID
WHERE ft.Transaction_Status = 'Successful'
AND Complaint_Status = 'Resolved'
GROUP BY complaints
ORDER BY transactions_after_24hrs DESC
```
### Which complaint type were resolved within the assumed 24-hour timeframe?
```sql
SELECT cc.Complaint_Category AS complaints, 
       COUNT(DISTINCT cc.Complaint_ID) FILTER (WHERE Resolution_Time_Hours <= 24) AS transactions_within_24hrs,
	   ROUND(COUNT(DISTINCT cc.Complaint_ID) FILTER (WHERE Resolution_Time_Hours <= 24)*100.0/COUNT(DISTINCT cc.Complaint_ID)
	  ,2) AS percentage_change
FROM fintech_transaction ft
JOIN customer_complaints cc
ON ft.Transaction_ID=cc.Transaction_ID
WHERE ft.Transaction_Status = 'Successful'
AND Complaint_Status = 'Resolved'
GROUP BY complaints
ORDER BY transactions_within_24hrs DESC
```
### Which complaint types took the longest to resolve?   
```sql
SELECT COUNT(DISTINCT ft.Transaction_ID) FILTER (WHERE Resolution_Time_Hours >= 24) AS transactions_within_24hrs,
	   ROUND(COUNT(DISTINCT ft.Transaction_ID) FILTER (WHERE Resolution_Time_Hours >= 24)*100.0/SUM(COUNT(DISTINCT ft.Transaction_ID))
	  OVER(),2) AS percentage_change_after_24hrs,
       COUNT(DISTINCT ft.Transaction_ID) FILTER (WHERE Resolution_Time_Hours <= 24) AS transactions_within_24hrs,
	   ROUND(COUNT(DISTINCT ft.Transaction_ID) FILTER (WHERE Resolution_Time_Hours <= 24)*100.0/SUM(COUNT(DISTINCT ft.Transaction_ID))
	  OVER(),2) AS percentage_change_within_24hrs
FROM fintech_transaction ft
JOIN customer_complaints cc
ON ft.Transaction_ID=cc.Transaction_ID
WHERE ft.Transaction_Status = 'Successful'
AND Complaint_Status = 'Resolved'
```
## Customer feedback
### How did customers rate their experience with successful transactions?
```sql
SELECT COUNT(DISTINCT Transaction_ID) AS transaction,
       ROUND(COUNT(DISTINCT Transaction_ID)*100.0/SUM(COUNT(DISTINCT Transaction_ID))
	   OVER(),2) AS percentage_rate,
CASE WHEN Satisfaction_Rating_1_to_5 >=4 THEN 'High_satisaction'
     WHEN Satisfaction_Rating_1_to_5 =3 THEN 'Average_satisaction'   
     ELSE 'Low_satisaction'
	 END AS satisfaction_rating
FROM customer_feedback 
WHERE Transaction_ID IN(
      SELECT Transaction_ID
	  FROM fintech_transaction
	  WHERE Transaction_Status ='Successful')
GROUP BY satisfaction_rating
```
## Key Findings and Insights
I started by looking at transaction activity to understand how customers use NovaPay. The dataset shows that Bank Transfer accounted for 22.95% of all transactions, making it the most common transaction type. The Mobile App was the most used channel, accounting for 70.01% of transactions. Lagos also recorded the highest transaction volume. These findings gave me an understanding of the main transaction activities before investigating their reliability.

The dataset shows that 94.15% of the 30,000 transactions were successful. At first, this makes the transaction performance look good. Success rates were fairly similar across the different transaction types, ranging from 92.75% to 95.58%. I found a similar pattern across the channels and states, where success rates were also above 91%. This shows that transactions were successful across the different services, channels and states, although some had slightly better success rates than others. However, a successful transaction does not necessarily mean it was completed on time. I therefore investigated processing times and found that 46.37% of successful transactions were delayed. This means that almost half of the transactions that eventually succeeded took longer than their expected processing time.

Delays occurred across all transaction types, but Airtime Purchase and Data Purchase recorded the highest delay rates, at 82.94% and 82.36%, respectively. I also investigated the channels and found that delays occurred across them. Mobile App and USSD recorded similar delay rates of 47.03% and 46.80%, while Agent Network recorded a lower rate of 39.09%. Online Checkout had the highest rate, but it also had the fewest transactions, making it difficult to draw a strong conclusion. I found a similar pattern when I investigated all transactions, not just successful ones. Delays were also recorded across the different states, with no clear geographical pattern. The dataset does not provide enough information to identify the underlying operational or technical factors causing these delays.

I then investigated complaints linked to successful transactions to understand whether transactions recorded as successful could still generate customer complaints. Customers made complaints about 169 out of the 28,245 successful transactions, representing 0.60%. The main complaint categories were unexpected deductions, merchant payment issues and bill payment issues. This shows that a successful transaction does not necessarily mean the customer had a problem-free experience. However, the dataset does not establish the underlying causes of these complaints.

To understand how these complaints were handled, I investigated their resolution times. Of the resolved complaints linked to successful transactions, 66.10% were resolved within the assumed 24-hour timeframe for this project, while 33.90% took longer. Bill payment issues recorded the highest percentage of complaints resolved after 24 hours, at 42.11%. This shows that although most resolved complaints were handled within the assumed timeframe, a substantial proportion took longer.

I also investigated why some complaints remained unresolved or in progress. Similar interaction outcomes were recorded across different complaint statuses. This suggests that the interaction outcomes alone do not explain why some complaints were resolved while others remained unresolved or in progress. More information about the actual interactions and reasons behind the complaint statuses would be needed to understand this further.

Customer feedback provided another way to understand the experience of customers who completed successful transactions. Of the feedback records linked to successful transactions, 70.49% had high satisfaction ratings, 19.04% had average ratings and 10.47% had low ratings. This shows that a substantial proportion of the feedback responses were positive. However, the feedback records cover only a portion of successful transactions, so the ratings may not represent the experience of all customers.

## Current Progress and Further Investigation
The project is still ongoing. So far, I have investigated transaction activity, reliability, delays and some aspects of customer experience, focusing mainly on successful transactions. Further investigation will cover the experience touchpoints and adjustment events for successful transactions. I will then carry out similar investigations for failed, pending and reversed transactions. I also intend to investigate whether customers continue using NovaPay after reporting transaction problems. These remaining analyses will help me better understand how transaction problems relate to customer experience and subsequent customer behaviour.
