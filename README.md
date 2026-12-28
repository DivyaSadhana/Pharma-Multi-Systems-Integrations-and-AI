-------
###  <img width="29" height="31" alt="image" src="https://github.com/user-attachments/assets/73ca4ee4-616a-4d19-b184-c555f41bab0f" /> Architectural Solution to the Business Problem:-
Human errors contribute significantly to production incidents, affecting operations and batch release timelines of Pharma Production.

<img width="1907" height="1080" alt="image" src="https://github.com/user-attachments/assets/edfebce2-02e0-49e8-9466-3765430911e9" />

## A Genie Agent was created on Databricks to address the queries from Business users.
> **🎯 Objective:** : Loaded the Synthetic dataset as Datawarehouse 'Tables' on Unity Catalog. Datawarehouse 'Views' were created with clean data to use as data source for Genie Agent.  
<img width="1900" height="991" alt="image" src="https://github.com/user-attachments/assets/a0170204-1d6b-46bb-96af-2d6c28489313" />
--------

# <img width="32" height="27" alt="image" src="https://github.com/user-attachments/assets/2af76eca-8dbb-46ee-a0c4-ac96b4b03cef" /> Pharma Multi-System Integration: ERP · LIMS · MES · Historian · QMS

# 📑 Contents

| # | Source System | Tables Covered |
|:-:|---|---|
| 1 | [ERP Dataset](#1-erp-dataset) | `erp_data` |
| 2 | [Historian Sensor](#2-historian-sensor) | `historian_sensor_readings` |
| 3 | [LIMS](#3-lims) | `lims` |
| 4 | [MES](#4-mes) | `mes` |
| 5 | [QMS Deviation](#5-qms-deviation) | `qms_devation` |

# Issue Types at a Glance

| Icon | Issue Type | Typical Fix |
|:-:|---|---|
| 🔤 | Inconsistent casing | `UPPER()` / standardize label |
| 📅 | Mixed date formats / extra spaces | `TRIM()` + `TRY_CAST(... AS DATE)` |
| ❓ | Missing values | Lookup, mode or average imputation |
| 🔗 | Business-rule violations | Detect with `SELECT`, correct with `UPDATE` |

---

# ✅ Summary of Fixes

| System | Issue | Technique |
|---|---|---|
| ERP | Null `product_name` | Lookup by `product_code` |
| ERP | Mixed date formats, extra spaces | `TRIM` + `TRY_CAST` to `DATE` |
| ERP | Inconsistent `released` casing | Direct label correction |
| ERP | Null `manufacture_date` | Mode imputation per product |
| Historian | Mixed-case `equipment_id` | `UPPER()` |
| Historian | Extra spaces in `timestamp` | `TRIM` + `TRY_CAST` |
| Historian | Null `sensor_value` | Mean imputation per sensor |
| LIMS | Mixed date formats | `TRIM` + `TRY_CAST` |
| MES | Mixed-case `operator_id` | `UPPER()` |
| MES | `Fail` step with no rework | Rule-based `UPDATE` |
| QMS | Mixed-case `deviation_type`, `status` | `UPPER()` |
| QMS | Opened after closed | Detect with `SELECT` |
| QMS | Closed without a close date | Detect with `SELECT` |


---

# 🧹 Strategies to Fix Data Quality Issues with 'Synthetic Raw Dataset' generated from each Data Source System:- 
> Data-cleaning playbook for the synthetic pharma manufacturing dataset, written as **Databricks SQL** against the `system_integration` schema. Each section lists the issue, the logic behind the fix, and the query.
> 
---

## 1. ERP Dataset

**Table:** `test.system_integration.erp_data`

### 1.1 Fix null `Product_Name` using `Product_Code`

> **🎯 Objective:** Identify the null values of `Product_Name` and the `Product_Code` associated with each one. Then replace every null with the existing `Product_Name` that belongs to its unique `Product_Code`.

```sql
UPDATE test.system_integration.erp_data
SET product_name = CASE
    WHEN product_code = 'PRD-101' THEN 'Amoxicillin 500mg Tablet'
    WHEN product_code = 'PRD-104' THEN 'Paracetamol 650mg Tablet'
    WHEN product_code = 'PRD-106' THEN 'Ibuprofen 400mg Tablet'
    WHEN product_code = 'PRD-107' THEN 'Cetirizine 10mg Tablet'
    WHEN product_code = 'PRD-108' THEN 'Azithromycin 250mg Tablet'
    WHEN product_code = 'PRD-102' THEN 'Metformin 850mg Tablet'
    ELSE product_name
  END
WHERE (product_name IS NULL OR TRIM(product_name) = '')
  AND product_code IN (
    'PRD-101', 'PRD-104', 'PRD-106', 'PRD-107', 'PRD-108', 'PRD-102'
  );
```

### 1.2 Fix inconsistent date formats and extra spaces in `Manufacture_Date`

> **🎯 Objective:** Trim extra spaces and convert mixed date formats into a proper `DATE`.

```sql
UPDATE test.system_integration.erp_data
SET manufacture_date = TRY_CAST(TRIM(manufacture_date) AS DATE)
WHERE manufacture_date IS NOT NULL AND TRIM(manufacture_date) != '';
```

### 1.3 Fix inconsistent format of `Final_Disposition`

> **🎯 Objective:** Standardize the status label where `released` appears in lowercase.

```sql
UPDATE test.system_integration.erp_data
SET final_disposition = 'Released'
WHERE final_disposition = 'released';
```

### 1.4 Fill null `Manufacture_Date` with the mode per `Product_Code`

> **🎯 Objective:** Identify the mode of `Manufacture_Date` for each `Product_Code`, then replace null dates with the mode for the product's code.

**Step 1: find the mode for a product code** (repeat for each code)

```sql
SELECT mode(manufacture_date)
FROM system_integration.erp_data
WHERE product_code = 'PRD-108';
```

### 1.5 Remove Extra Spaces and Convert the Site names to upper case.

> **🎯 Objective:** The trailing spaces between the site names must be removed. Then convert all the names to upper case to mantain data consistency.

```sql
UPDATE test.system_integration.erp_data
SET site = 'Bengaluru-Site2'
WHERE site = 'Bengaluru -Site2';

UPDATE test.system_integration.erp_data
SET site = 'Hyderabad-Site1'
WHERE site = 'hyderabad-site1';

UPDATE test.system_integration.erp_data
SET site = upper(site)
```
### 1.6 Remove Duplicate Batch-IDs.
```sql
CREATE OR REPLACE VIEW test.default.erp_cleaned_deduped AS
SELECT * FROM (
  SELECT *,
    ROW_NUMBER() OVER (PARTITION BY batch_id ORDER BY manufacture_date DESC) AS rn
  FROM test.default.erp_cleaned
)
WHERE rn = 1
```

### 1.6 Replace 'Null' values of Manufactured_Date with 'Mode' date values.

```sql
UPDATE test.system_integration.erp_data
SET manufacture_date =
  CASE
    WHEN product_code = 'PRD-101' THEN '2024-01-28'
    WHEN product_code = 'PRD-102' THEN '2025-04-05'
    WHEN product_code = 'PRD-103' THEN '2025-09-02'
    WHEN product_code = 'PRD-104' THEN '2024-06-01'
    WHEN product_code = 'PRD-105' THEN '2024-08-04'
    WHEN product_code = 'PRD-106' THEN '2025-02-09'
    WHEN product_code = 'PRD-107' THEN '2024-05-14'
    WHEN product_code = 'PRD-108' THEN '2025-08-21'
    ELSE manufacture_date
  END
WHERE (manufacture_date IS NULL OR TRIM(manufacture_date) = '')
  AND product_code IN ('PRD-101','PRD-102','PRD-103','PRD-104','PRD-105','PRD-106','PRD-107','PRD-108');
```

---


## 2. Historian Sensor

**Table:** `test.system_integration.historian_sensor_readings`

### 2.1 Standardize `Equipment_ID` to uppercase

> **🎯 Objective:** Convert all rows to uppercase to fix the format inconsistency (for example `eq-react-01` becomes `EQ-REACT-01`).

```sql
UPDATE test.system_integration.historian_sensor_readings
SET equipment_id = UPPER(equipment_id)
WHERE equipment_id IS NOT NULL;
```

### 2.2 Remove extra spaces in `Timestamp`

> **🎯 Objective:** Trim whitespace and convert the value to a proper date type.

```sql
UPDATE test.system_integration.historian_sensor_readings
SET timestamp = TRY_CAST(TRIM(timestamp) AS DATE)
WHERE timestamp IS NOT NULL AND TRIM(timestamp) != '';
```

### 2.3 Fill null `Sensor_Value` with the average per `Sensor_Name`

> **🎯 Objective:** Find the null sensor values, compute the average `sensor_value` for each `sensor_name`, and replace the nulls with that average.

**Step 1: find which sensors have nulls**

```sql
SELECT sensor_name
FROM test.system_integration.historian_sensor_readings
WHERE sensor_value IS NULL;
```

**Step 2: get the average for each sensor** (repeat per sensor)

```sql
SELECT AVG(sensor_value)
FROM test.system_integration.historian_sensor_readings
WHERE sensor_name = 'Line Vibration';
```

**Step 3: replace nulls with the averages**

```sql
UPDATE test.system_integration.historian_sensor_readings
SET sensor_value =
  CASE
    WHEN sensor_name = 'Mixer Speed' THEN 200.77632124352331601036
    WHEN sensor_name = 'Room Humidity' THEN 70.56047846889952148804
    WHEN sensor_name = 'Process Pressure' THEN 2.51100000000000003053
    WHEN sensor_name = 'Reactor Temperature' THEN 24.99053658536585365854
    WHEN sensor_name = 'Line Vibration' THEN 3.67613259668508287072
    ELSE sensor_value
  END
WHERE sensor_value IS NULL
  AND sensor_name IN (
    'Mixer Speed',
    'Room Humidity',
    'Process Pressure',
    'Reactor Temperature',
    'Line Vibration'
  );
```

---


## 3. LIMS

**Table:** `system_integration.lims`

### 3.1 Fix date format issue in `Test_Date`

> **🎯 Objective:** Trim spaces and normalize mixed date formats.

```sql
UPDATE system_integration.lims
SET test_date = TRY_CAST(TRIM(test_date) AS DATE)
WHERE test_date IS NOT NULL AND TRIM(test_date) != '';
```

---


## 4. MES

**Table:** `system_integration.mes`

### 4.1 Standardize `Operator_ID` to uppercase

> **🎯 Objective:** Convert `Operator_ID` to uppercase to fix the format inconsistency (for example `op-101` becomes `OP-101`).

```sql
UPDATE system_integration.mes
SET operator_id = UPPER(operator_id)
WHERE operator_id IS NOT NULL;
```

### 4.2 Correct `Rework_Flag` where `Step_Status` is `Fail`

> **🎯 Objective:** Find rows where `rework_flag` is `N` although `step_status` is `Fail`, then correct the flag.

**Step 1: detect the violations**

```sql
SELECT *
FROM system_integration.mes
WHERE step_status = 'Fail' AND rework_flag = 'N';
```

**Step 2: fix them**

```sql
UPDATE system_integration.mes
SET rework_flag = 'Y'
WHERE step_status = 'Fail' AND rework_flag = 'N';
```

---


## 5. QMS Deviation

**Table:** `system_integration.qms_devation`

### 5.1 Standardize `Deviation_Type` to uppercase

> **🎯 Objective:** Convert `Deviation_Type` to uppercase to fix the format inconsistency (`process` and `Process` become `PROCESS`).

```sql
UPDATE system_integration.qms_devation
SET deviation_type = UPPER(deviation_type)
WHERE deviation_type IS NOT NULL;
```

### 5.2 Standardize `Status` to uppercase

> **🎯 Objective:** Convert `Status` to uppercase to fix the format inconsistency (`open` and `Open` become `OPEN`).

```sql
UPDATE system_integration.qms_devation
SET status = UPPER(status)
WHERE status IS NOT NULL;
```

### 5.3 Find records where `Opened_Date` is later than `Closed_Date`

> **🎯 Objective:** Flag illogical date sequences for review.

```sql
SELECT *
FROM system_integration.qms_devation
WHERE opened_date > closed_date;
```

### 5.4 Find `CLOSED` records with no `Closed_Date`

> **🎯 Objective:** Flag closed deviations that are missing a closure date.

```sql
SELECT *
FROM system_integration.qms_devation
WHERE status = 'CLOSED' AND closed_date IS NULL;
```

### 5.5 Remove `Extra spaces` on `Deviation Type`

> **🎯 Objective:** Trailing spaces must be removed to maintain data consistency across all the rows.

```sql
UPDATE test.system_integration.qms_devation
SET deviation_type = TRIM(deviation_type)
WHERE deviation_type != TRIM(deviation_type);
```

> [!NOTE]
> Run 5.2 before 5.4, because the filter `status = 'CLOSED'` expects the uppercase value.



<sub>📂 Part of the **Pharma-Multi-Systems-Integrations-and-AI** project · Synthetic data for learning and demonstration only.</sub>

###   Source information for the Business Problem #
<img width="1004" height="546" alt="image" src="https://github.com/user-attachments/assets/6a1a5f36-0a48-4b0a-b27f-6121dccd5f8b" />


