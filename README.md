# Costco-Database-Schema-Analysis
Database Tables Overview Based on the provided data, this appears to be a retail analytics database for Costco with the following structure:

## Database Tables Overview

Based on the provided data, this appears to be a retail analytics database for Costco with the following structure:

### **1. dim_departments_costco**
**Purpose**: Department dimension table storing department information
```sql
CREATE TABLE dim_departments_costco (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50),
    dept_employees_per_store INT
);
```

**Sample Data:**
| dept_id | dept_name | dept_employees_per_store |
|---------|-----------|--------------------------|
| 1       | Pharmacy  | 20                       |

### **2. dim_stores_costco**
**Purpose**: Store dimension table containing store characteristics
```sql
CREATE TABLE dim_stores_costco (
    store_id INT PRIMARY KEY,
    store_type VARCHAR(10),
    store_size INT,
    store_location VARCHAR(50),
    running_cost_monthly DECIMAL(10,2)
);
```

**Sample Data:**
| store_id | store_type | store_size | store_location | running_cost_monthly |
|----------|------------|------------|----------------|---------------------|
| 1        | A          | 151351     | VICTORVILLE    | 300000.00           |

### **3. fact_weekly_features_costco**
**Purpose**: Weekly environmental and economic factors affecting stores
```sql
CREATE TABLE fact_weekly_features_costco (
    store_id INT,
    week_date DATE,
    week_temperature DECIMAL(5,2),
    week_fuel_price DECIMAL(8,4),
    CPI DECIMAL(10,7),
    FOREIGN KEY (store_id) REFERENCES dim_stores_costco(store_id)
);
```

**Sample Data:**
| store_id | week_date  | week_temperature | week_fuel_price | CPI         |
|----------|------------|------------------|-----------------|-------------|
| 1        | 1/7/21     | 48.27           | 2.9762          | 211.4047419 |

### **4. fact_weekly_sales_costco**
**Purpose**: Weekly sales fact table by store and department
```sql
CREATE TABLE fact_weekly_sales_costco (
    store_id INT,
    dept_id INT,
    week_date DATE,
    weekly_sales DECIMAL(10,2),
    FOREIGN KEY (store_id) REFERENCES dim_stores_costco(store_id),
    FOREIGN KEY (dept_id) REFERENCES dim_departments_costco(dept_id)
);
```

**Sample Data:**
| store_id | dept_id | week_date | weekly_sales |
|----------|---------|-----------|--------------|
| 1        | 1       | 1/7/21    | 15984.24     |

## Database Relationships

```
dim_departments_costco
    │
    │ (dept_id)
    │
    └─── fact_weekly_sales_costco ───┐
                    │                │
            (store_id)               │
                    │                │
         dim_stores_costco           │
                    │                │
            (store_id)               │
                    │                │
    fact_weekly_features_costco ────┘
```

## Data Analysis Insights

### **Store Information (Store ID: 1)**
- **Location**: Victorville
- **Type**: A (likely indicates store category/size class)
- **Size**: 151,351 (sq ft)
- **Monthly Operating Cost**: $300,000

### **Department Information (Pharmacy - Dept ID: 1)**
- **Staffing**: 20 employees per store
- **Weekly Sales**: $15,984.24 (week of 1/7/21)

### **Weekly Environmental Factors (Week of 1/7/21)**
- **Temperature**: 48.27°F
- **Fuel Price**: $2.98 per gallon
- **Consumer Price Index**: 211.40

## Potential Analysis Use Cases

### **1. Sales Performance Analysis**
```sql
-- Weekly sales by department
SELECT 
    d.dept_name,
    s.week_date,
    s.weekly_sales,
    f.week_temperature,
    f.week_fuel_price
FROM fact_weekly_sales_costco s
JOIN dim_departments_costco d ON s.dept_id = d.dept_id
JOIN fact_weekly_features_costco f ON s.store_id = f.store_id 
    AND s.week_date = f.week_date;
```

### **2. Store Efficiency Metrics**
```sql
-- Sales per square foot
SELECT 
    store.store_location,
    store.store_size,
    SUM(sales.weekly_sales) as total_sales,
    SUM(sales.weekly_sales) / store.store_size as sales_per_sqft
FROM dim_stores_costco store
JOIN fact_weekly_sales_costco sales ON store.store_id = sales.store_id
GROUP BY store.store_id, store.store_location, store.store_size;
```

### **3. Environmental Impact Analysis**
```sql
-- Correlation between temperature and sales
SELECT 
    f.week_temperature,
    AVG(s.weekly_sales) as avg_sales
FROM fact_weekly_features_costco f
JOIN fact_weekly_sales_costco s ON f.store_id = s.store_id 
    AND f.week_date = s.week_date
GROUP BY f.week_temperature
ORDER BY f.week_temperature;
```

## Data Quality Observations

### **Strengths:**
- Well-normalized star schema design
- Clear separation of dimensions and facts
- Consistent date formatting
- Appropriate data types

### **Potential Issues:**
- Limited sample data (only one record per table)
- Need more historical data for trend analysis
- Missing some potential dimensions (customer demographics, product categories)

## Recommended Next Steps

1. **Data Validation**: Verify data completeness across all time periods
2. **Additional Dimensions**: Consider adding product, customer, and seasonal dimensions
3. **Calculated Measures**: Add derived metrics like sales per employee, profit margins
4. **Time Intelligence**: Implement year-over-year, month-over-month comparisons
5. **Forecasting Models**: Use environmental factors to predict sales performance

This database structure supports comprehensive retail analytics for Costco operations, enabling insights into sales performance, operational efficiency, and environmental impact correlations.
