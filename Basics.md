This file contains 5 essential Pandas practice problems for beginners, with **solutions and explanations**.
---
## 1. Read a CSV File
**Question:**  
Load a CSV file named `sales.csv` into a Pandas DataFrame and display the first 10 rows.

**Solution:**
```python
import pandas as pd

# Load CSV file into DataFrame
df = pd.read_csv('sales.csv')

# Display first 10 rows
print(df.head(10))

## 2. From a DataFrame df with columns ['Product', 'Category', 'Sales'], filter rows where Category is "Electronics" and Sales > 500.

**Solution:**
data = {'Product': ['TV', 'Laptop', 'Phone', 'Fan'],
        'Category': ['Electronics', 'Electronics', 'Electronics', 'Home'],
        'Sales': [400, 800, 1200, 300]}
df = pd.DataFrame(data)

filtered_df = df[(df['Category'] == 'Electronics') & (df['Sales'] > 500)]
print(filtered_df)

## 3. Given a DataFrame with columns ['Region', 'Sales'], calculate the total Sales for each Region

**Solution:**

data = {'Region': ['East', 'West', 'East', 'South', 'West'],
        'Sales': [100, 200, 150, 300, 250]}
df = pd.DataFrame(data)

region_sales = df.groupby('Region')['Sales'].sum().reset_index()
print(region_sales)

##4. Add a new column Discounted_Price to the DataFrame where Discounted_Price = Price * 0.9

**Solution:**
data = {'Product': ['TV', 'Laptop', 'Phone'],
        'Price': [500, 1000, 800]}
df = pd.DataFrame(data)

df['Discounted_Price'] = df['Price'] * 0.9
print(df)

##5. Merge two DataFrames:

df_customers with columns ['CustomerID', 'Name']

df_orders with columns ['OrderID', 'CustomerID', 'Amount']
Perform an inner join on CustomerID

**Solution:**
df_customers = pd.DataFrame({'CustomerID': [1, 2, 3],
                              'Name': ['Alice', 'Bob', 'Charlie']})

df_orders = pd.DataFrame({'OrderID': [101, 102, 103],
                           'CustomerID': [1, 2, 4],
                           'Amount': [250, 400, 150]})

merged_df = pd.merge(df_customers, df_orders, on='CustomerID', how='inner')
print(merged_df)
