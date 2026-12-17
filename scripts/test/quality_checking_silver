/*
================================================
Quality Checks
================================================
Scripts Purpose:
  This scripts performs various quality checks for data consistency, accuracy,
  and standardization across across silver schema.
*/

-- Quality Checks
-- Check for nulls or duplicates in primary key
-- Expectation: No result
SELECT 
prd_id,
COUNT(*)
FROM bronze.crm_prd_info
GROUP BY prd_id
HAVING COUNT(*) > 1 OR prd_id IS NULL;

-- Check for unwanted spaces
-- Expectation: No result
SELECT
prd_nmn
FROM bronze.crm_prd_info
WHERE prd_nm != TRIM(prd_nm);

-- Check for nulls or negative numbers
-- Expectation: No results
SELECT
prd_cost
FROM bronze.crm_prd_info
WHERE prd_cost < 0 OR prd_cost IS NULL;

-- Data standardization & consistency
SELECT DISTINCT
cntry
FROM silver.erp_loc_a101;

-- Check for invalid date orders
SELECT * 
FROM silver.crm_prd_info
WHERE prd_end_dt < prd_start_dt;

-- Check for invalid dates
SELECT 
NULLIF(sls_due_dt, 0) AS sls_due_dt
FROM bronze.crm_sales_details
WHERE sls_due_dt <=0 -- Check for 0 or negative numbers 
OR LEN(sls_due_dt) != 8 -- Check for not likely a date numbers
OR sls_due_dt > 20500101 -- Check for boundary of the company (depends on company date)
OR sls_due_dt < 19000101 -- Check for boundary of the company (depends on company date)
;


-- Check data consistency: Between sales, quantity, and price
-- Sales = Quantity * Price
-- Values must not be NULL, zero or negative
SELECT 
DISTINCT 
sls_sales, 
sls_quantity,
sls_price
FROM silver.crm_sales_details
WHERE sls_sales != sls_quantity * sls_price
OR sls_sales IS NULL OR sls_quantity IS NULL OR sls_price IS NULL
OR sls_sales <= 0 OR sls_quantity <= 0 OR sls_price <= 0
ORDER BY sls_sales, sls_quantity, sls_price;


-- Identify out-of-range dates
SELECT DISTINCT
bdate
FROM silver.erp_cust_az12
WHERE bdate > GETDATE()


