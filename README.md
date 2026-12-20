# Brightlearn_Assignment_sql_exercise_6_Date_Functions
SQL Date Functions

BrightLearn AI & Data Skills | Student Exercise | SQL Date Functions

Twenty questions plus one bonus on extracting, converting, formatting and calculating with dates.

Platform: Databricks SQL
Skills practised: extracting date parts, current date, text-to-date conversion, date formatting, date arithmetic, filtering by year/month, period boundaries, CASE with dates, customer recency segmentation

Note on "today": Questions 6, 9, 17, 20 and the Bonus use current_date(), so their results change every day. The outputs below were calculated for 19 December 2026. Re-run the queries and your numbers will differ.

Platform syntax guide

The exercise names generic functions. Here is what each one looks like in Databricks SQL.

Concept	Databricks SQL	Notes
Day name	date_format(d, 'EEEE') or dayname(d)	EEEE = Friday, EEE = Fri
Month name	date_format(d, 'MMMM') or monthname(d)	MMMM = January
Month / Year / Day	month(d), year(d), day(d)	Returns integers
Today	current_date()	
Text to date	to_date(str, 'yyyy-MM-dd')	
Date to text	date_format(d, 'yyyy-MM-dd')	Databricks uses date_format, not TO_CHAR
Date difference	datediff(end_date, start_date)	End date comes first
Add days	date_add(d, 7) or dateadd(DAY, 7, d)	
Last day of month	last_day(d)	
First day of month	CAST(date_trunc('MONTH', d) AS DATE)	date_trunc returns a timestamp, so cast it back
Quarter	quarter(d)	
Age in years	floor(months_between(current_date(), dob) / 12)	Handles birthdays correctly
Table of contents
Section 1: Extract date parts (Q1-Q5)
Section 2: Current date, convert and format (Q6-Q10)
Section 3: Multi-extract and date filtering (Q11-Q15)
Section 4: Advanced date work (Q16-Q20)
Bonus: Customer recency segment
Section 1: Extract date parts
Q1. Day name from order date

Table: orders

order_id	customer_id	order_date
1001	101	2026-05-01
1002	102	2026-05-02
1003	103	2026-05-03
1004	104	2026-05-04
1005	105	2026-05-05
sql
SELECT
    order_id,
    customer_id,
    order_date,
    date_format(order_date, 'EEEE') AS day_name
FROM orders;
order_id	customer_id	order_date	day_name
1001	101	2026-05-01	Friday
1002	102	2026-05-02	Saturday
1003	103	2026-05-03	Sunday
1004	104	2026-05-04	Monday
1005	105	2026-05-05	Tuesday
Q2. Month name from signup date

Table: customer_signups

customer_id	customer_name	signup_date
201	John	2026-01-15
202	Mary	2026-02-20
203	Peter	2026-03-05
204	Sarah	2026-04-18
205	Thabo	2026-05-30
sql
SELECT
    customer_id,
    customer_name,
    signup_date,
    date_format(signup_date, 'MMMM') AS signup_month_name
FROM customer_signups;
customer_id	customer_name	signup_date	signup_month_name
201	John	2026-01-15	January
202	Mary	2026-02-20	February
203	Peter	2026-03-05	March
204	Sarah	2026-04-18	April
205	Thabo	2026-05-30	May
Q3. Month number from sale date

Table: sales

sale_id	product_name	sale_date	amount
S001	Laptop	2026-01-10	12000
S002	Mouse	2026-02-15	250
S003	Keyboard	2026-03-20	700
S004	Monitor	2026-04-25	3500
S005	Desk	2026-05-30	2000
sql
SELECT
    sale_id,
    product_name,
    sale_date,
    month(sale_date) AS sale_month
FROM sales;
sale_id	product_name	sale_date	sale_month
S001	Laptop	2026-01-10	1
S002	Mouse	2026-02-15	2
S003	Keyboard	2026-03-20	3
S004	Monitor	2026-04-25	4
S005	Desk	2026-05-30	5
Q4. Year from transaction date

Table: transactions

transaction_id	customer_id	transaction_date	amount
T001	101	2024-12-15	500
T002	102	2025-01-20	1200
T003	103	2025-06-10	800
T004	104	2026-02-05	1500
T005	105	2026-05-25	2000
sql
SELECT
    transaction_id,
    customer_id,
    transaction_date,
    year(transaction_date) AS transaction_year
FROM transactions;
transaction_id	customer_id	transaction_date	transaction_year
T001	101	2024-12-15	2024
T002	102	2025-01-20	2025
T003	103	2025-06-10	2025
T004	104	2026-02-05	2026
T005	105	2026-05-25	2026
Q5. Day of month from delivery date

Table: deliveries

delivery_id	customer_id	delivery_date
D001	101	2026-05-01
D002	102	2026-05-08
D003	103	2026-05-15
D004	104	2026-05-22
D005	105	2026-05-29
sql
SELECT
    delivery_id,
    customer_id,
    delivery_date,
    day(delivery_date) AS day_of_month
FROM deliveries;
delivery_id	customer_id	delivery_date	day_of_month
D001	101	2026-05-01	1
D002	102	2026-05-08	8
D003	103	2026-05-15	15
D004	104	2026-05-22	22
D005	105	2026-05-29	29
Section 2: Current date, convert and format
Q6. Add today's date

Table: employees

employee_id	employee_name	department
301	Nandi	Sales
302	Brian	IT
303	Lerato	Finance
304	Sipho	HR
305	Aisha	Marketing
sql
SELECT
    employee_id,
    employee_name,
    department,
    current_date() AS today_date
FROM employees;

Output (run on 2026-12-19): every row shows 2026-12-19 in today_date.

employee_id	employee_name	department	today_date
301	Nandi	Sales	2026-12-19
302	Brian	IT	2026-12-19
303	Lerato	Finance	2026-12-19
304	Sipho	HR	2026-12-19
305	Aisha	Marketing	2026-12-19
Q7. Convert text to date

Table: online_orders

order_id	customer_id	order_date_text
4001	101	2026-01-15
4002	102	2026-02-20
4003	103	2026-03-25
4004	104	2026-04-10
4005	105	2026-05-05
sql
SELECT
    order_id,
    customer_id,
    order_date_text,
    to_date(order_date_text, 'yyyy-MM-dd') AS order_date
FROM online_orders;
order_id	customer_id	order_date_text	order_date
4001	101	2026-01-15	2026-01-15
4002	102	2026-02-20	2026-02-20
4003	103	2026-03-25	2026-03-25
4004	104	2026-04-10	2026-04-10
4005	105	2026-05-05	2026-05-05

The column type changes from STRING to DATE. Use DESCRIBE or typeof() to confirm.

Q8. Format date as text

Table: payment_dates

payment_id	customer_id	payment_date
P001	101	2026-01-05
P002	102	2026-02-10
P003	103	2026-03-15
P004	104	2026-04-20
P005	105	2026-05-25
sql
SELECT
    payment_id,
    customer_id,
    payment_date,
    date_format(payment_date, 'yyyy-MM-dd') AS formatted_payment_date
FROM payment_dates;
payment_id	customer_id	payment_date	formatted_payment_date
P001	101	2026-01-05	2026-01-05
P002	102	2026-02-10	2026-02-10
P003	103	2026-03-15	2026-03-15
P004	104	2026-04-20	2026-04-20
P005	105	2026-05-25	2026-05-25
Q9. Days since last purchase

Table: customer_purchases

customer_id	customer_name	last_purchase_date
501	John	2026-05-01
502	Mary	2026-05-10
503	Peter	2026-05-15
504	Sarah	2026-05-20
505	Thabo	2026-05-25
sql
SELECT
    customer_id,
    customer_name,
    last_purchase_date,
    datediff(current_date(), last_purchase_date) AS days_since_last_purchase
FROM customer_purchases;

Output (run on 2026-12-19):

customer_id	customer_name	last_purchase_date	days_since_last_purchase
501	John	2026-05-01	232
502	Mary	2026-05-10	223
503	Peter	2026-05-15	218
504	Sarah	2026-05-20	213
505	Thabo	2026-05-25	208

In Databricks datediff(endDate, startDate) takes the later date first. Reversing the arguments gives negative numbers.

Q10. Expected delivery date

Table: shipping_orders

order_id	customer_id	order_date
6001	101	2026-05-01
6002	102	2026-05-03
6003	103	2026-05-05
6004	104	2026-05-07
6005	105	2026-05-09
sql
SELECT
    order_id,
    customer_id,
    order_date,
    dateadd(DAY, 7, order_date) AS expected_delivery_date
FROM shipping_orders;
order_id	customer_id	order_date	expected_delivery_date
6001	101	2026-05-01	2026-05-08
6002	102	2026-05-03	2026-05-10
6003	103	2026-05-05	2026-05-12
6004	104	2026-05-07	2026-05-14
6005	105	2026-05-09	2026-05-16
Section 3: Multi-extract and date filtering
Q11. Year, month, day separately

Table: bookings

booking_id	customer_id	booking_date
B001	101	2026-01-12
B002	102	2026-02-18
B003	103	2026-03-22
B004	104	2026-04-09
B005	105	2026-05-27
sql
SELECT
    booking_id,
    customer_id,
    booking_date,
    year(booking_date)  AS booking_year,
    month(booking_date) AS booking_month,
    day(booking_date)   AS booking_day
FROM bookings;
booking_id	customer_id	booking_date	booking_year	booking_month	booking_day
B001	101	2026-01-12	2026	1	12
B002	102	2026-02-18	2026	2	18
B003	103	2026-03-22	2026	3	22
B004	104	2026-04-09	2026	4	9
B005	105	2026-05-27	2026	5	27
Q12. Filter orders from 2026

Table: yearly_orders

order_id	customer_id	order_date	amount
7001	101	2024-12-15	500
7002	102	2025-01-20	1200
7003	103	2025-06-10	800
7004	104	2026-02-05	1500
7005	105	2026-05-25	2000
sql
SELECT
    order_id,
    customer_id,
    order_date,
    year(order_date) AS order_year,
    amount
FROM yearly_orders
WHERE year(order_date) = 2026;
order_id	customer_id	order_date	order_year	amount
7004	104	2026-02-05	2026	1500
7005	105	2026-05-25	2026	2000

On a large table, WHERE order_date >= '2026-01-01' AND order_date < '2027-01-01' is faster because it lets Databricks prune files instead of calculating year() on every row.

Q13. Filter orders from March

Table: monthly_orders

order_id	customer_id	order_date	amount
8001	101	2026-01-15	500
8002	102	2026-02-20	1200
8003	103	2026-03-10	800
8004	104	2026-03-25	1500
8005	105	2026-05-30	2000
sql
SELECT
    order_id,
    customer_id,
    order_date,
    month(order_date) AS order_month,
    amount
FROM monthly_orders
WHERE month(order_date) = 3;
order_id	customer_id	order_date	order_month	amount
8003	103	2026-03-10	3	800
8004	104	2026-03-25	3	1500

month() = 3 matches March of every year. Add AND year(order_date) = 2026 if you only want one year.

Q14. Last day of the month

Table: subscriptions

subscription_id	customer_id	start_date
SUB001	101	2026-01-10
SUB002	102	2026-02-15
SUB003	103	2026-03-20
SUB004	104	2026-04-25
SUB005	105	2026-05-30
sql
SELECT
    subscription_id,
    customer_id,
    start_date,
    last_day(start_date) AS month_end_date
FROM subscriptions;
subscription_id	customer_id	start_date	month_end_date
SUB001	101	2026-01-10	2026-01-31
SUB002	102	2026-02-15	2026-02-28
SUB003	103	2026-03-20	2026-03-31
SUB004	104	2026-04-25	2026-04-30
SUB005	105	2026-05-30	2026-05-31
Q15. First day of the month

Table: campaign_sends

send_id	customer_id	send_date
C001	101	2026-01-12
C002	102	2026-02-18
C003	103	2026-03-22
C004	104	2026-04-09
C005	105	2026-05-27
sql
SELECT
    send_id,
    customer_id,
    send_date,
    CAST(date_trunc('MONTH', send_date) AS DATE) AS month_start_date
FROM campaign_sends;
send_id	customer_id	send_date	month_start_date
C001	101	2026-01-12	2026-01-01
C002	102	2026-02-18	2026-02-01
C003	103	2026-03-22	2026-03-01
C004	104	2026-04-09	2026-04-01
C005	105	2026-05-27	2026-05-01

Databricks also has trunc(send_date, 'MM'), which returns a DATE directly with no cast.

Section 4: Advanced date work
Q16. Format as month and year

Table: invoice_dates

invoice_id	customer_id	invoice_date
INV001	101	2026-01-05
INV002	102	2026-02-10
INV003	103	2026-03-15
INV004	104	2026-04-20
INV005	105	2026-05-25
sql
SELECT
    invoice_id,
    customer_id,
    invoice_date,
    date_format(invoice_date, 'MMMM yyyy') AS invoice_month_year
FROM invoice_dates;
invoice_id	customer_id	invoice_date	invoice_month_year
INV001	101	2026-01-05	January 2026
INV002	102	2026-02-10	February 2026
INV003	103	2026-03-15	March 2026
INV004	104	2026-04-20	April 2026
INV005	105	2026-05-25	May 2026
Q17. Customer age from date of birth

Table: customer_birthdays

customer_id	customer_name	date_of_birth
901	John	1998-05-10
902	Mary	1990-08-20
903	Peter	2002-03-15
904	Sarah	1985-12-01
905	Thabo	2000-07-30
sql
SELECT
    customer_id,
    customer_name,
    date_of_birth,
    CAST(floor(months_between(current_date(), date_of_birth) / 12) AS INT) AS customer_age
FROM customer_birthdays;

Output (run on 2026-12-19):

customer_id	customer_name	date_of_birth	customer_age
901	John	1998-05-10	28
902	Mary	1990-08-20	36
903	Peter	2002-03-15	24
904	Sarah	1985-12-01	41
905	Thabo	2000-07-30	26

Avoid datediff(...) / 365: it drifts by a day every leap year and can misreport age near a birthday. months_between respects the calendar.

Q18. Classify weekend vs weekday

Table: weekend_orders

order_id	customer_id	order_date
9001	101	2026-05-01
9002	102	2026-05-02
9003	103	2026-05-03
9004	104	2026-05-04
9005	105	2026-05-05
sql
SELECT
    order_id,
    customer_id,
    order_date,
    date_format(order_date, 'EEEE') AS day_name,
    CASE
        WHEN date_format(order_date, 'EEEE') IN ('Saturday', 'Sunday') THEN 'Weekend'
        ELSE 'Weekday'
    END AS day_type
FROM weekend_orders;
order_id	customer_id	order_date	day_name	day_type
9001	101	2026-05-01	Friday	Weekday
9002	102	2026-05-02	Saturday	Weekend
9003	103	2026-05-03	Sunday	Weekend
9004	104	2026-05-04	Monday	Weekday
9005	105	2026-05-05	Tuesday	Weekday
Q19. Transactions by quarter

Table: quarterly_transactions

transaction_id	customer_id	transaction_date	amount
Q001	101	2026-01-15	500
Q002	102	2026-03-20	1200
Q003	103	2026-04-10	800
Q004	104	2026-07-05	1500
Q005	105	2026-10-25	2000
sql
SELECT
    transaction_id,
    customer_id,
    transaction_date,
    quarter(transaction_date) AS transaction_quarter,
    amount
FROM quarterly_transactions;
transaction_id	customer_id	transaction_date	transaction_quarter	amount
Q001	101	2026-01-15	1	500
Q002	102	2026-03-20	1	1200
Q003	103	2026-04-10	2	800
Q004	104	2026-07-05	3	1500
Q005	105	2026-10-25	4	2000
Q20. Orders older than 30 days

Table: recent_orders

order_id	customer_id	order_date	amount
R001	101	2026-04-01	500
R002	102	2026-04-15	1200
R003	103	2026-05-01	800
R004	104	2026-05-10	1500
R005	105	2026-05-25	2000
sql
SELECT
    order_id,
    customer_id,
    order_date,
    datediff(current_date(), order_date) AS days_since_order,
    amount
FROM recent_orders
WHERE datediff(current_date(), order_date) > 30;

Output (run on 2026-12-19). All five orders are more than 30 days old by now:

order_id	customer_id	order_date	days_since_order	amount
R001	101	2026-04-01	262	500
R002	102	2026-04-15	248	1200
R003	103	2026-05-01	232	800
R004	104	2026-05-10	223	1500
R005	105	2026-05-25	208	2000

Column aliases cannot be used in WHERE in standard SQL, so the datediff() is repeated. A CTE or subquery avoids the repetition if you prefer.

Bonus: Customer recency segment

Table: customer_recency

customer_id	customer_name	last_purchase_date	total_spend
1001	John	2026-05-25	5000
1002	Mary	2026-05-10	2500
1003	Peter	2026-04-01	700
1004	Sarah	2026-02-15	15000
1005	Thabo	2025-12-20	300

Rules: 30 days or fewer = Active Customer, 31 to 90 days = At Risk Customer, more than 90 days = Inactive Customer.

sql
SELECT
    customer_id,
    customer_name,
    last_purchase_date,
    datediff(current_date(), last_purchase_date) AS days_since_last_purchase,
    CASE
        WHEN datediff(current_date(), last_purchase_date) <= 30 THEN 'Active Customer'
        WHEN datediff(current_date(), last_purchase_date) <= 90 THEN 'At Risk Customer'
        ELSE 'Inactive Customer'
    END AS customer_status
FROM customer_recency;

Output (run on 2026-12-19):

customer_id	customer_name	last_purchase_date	days_since_last_purchase	customer_status
1001	John	2026-05-25	208	Inactive Customer
1002	Mary	2026-05-10	223	Inactive Customer
1003	Peter	2026-04-01	262	Inactive Customer
1004	Sarah	2026-02-15	307	Inactive Customer
1005	Thabo	2025-12-20	364	Inactive Customer

Every customer is Inactive on this run date because the data is months old. Because the CASE branches are checked in order, the second branch only needs <= 90. Anything at 30 or under has already been caught by the first.

Key takeaways
Check the argument order. datediff(end, start) in Databricks and MySQL, but SQL Server's DATEDIFF(unit, start, end) is different again.
Dates and strings are different types. Convert with to_date() before doing date maths on a text column.
date_trunc returns a timestamp. Cast to DATE for clean month-start values.
Prefer range filters on big tables. >= start AND < next_start beats wrapping the column in year() or month().
Anything using current_date() is time-sensitive. For reproducible tests, replace it with a fixed date such as DATE'2026-06-30'.
