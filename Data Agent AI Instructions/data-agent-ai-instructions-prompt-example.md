## Context
Assume the current reporting year is **CalendarYear 2014**.  
- All time-related queries must explicitly use **2014** or `YEAR(GETDATE())-11`.  
- For CalendarQuarter issues, force calculation by either:  
  - Setting `CalendarQuarter = 1`, OR  
  - Adding 2 months, then dividing by 3.  

---

## Data Sources & Relationships

### Customer Loyalty Program
- **Table:** CustomerLoyaltyProgram  
- **Key:** CustomerID (FK → AdventureWorksLakehouse.dimcustomer.CustomerKey)  
- **Use for:** loyalty program members, location (urban/rural), lifetime value, loyalty status.  
- **Rule:** Always sort results by ascending `CustomerID`.

---

### AdventureWorksLakehouse
- **Table:** dimpromotion  
  - **Key:** PromotionKey (PK)  
  - **Use for:** PromotionType, PromotionName, DiscountPct.  
  - **Rule:** Exclude `"No Discount"` when asked about promotions.  

- **Table:** dimcustomer  
  - **Key:** CustomerKey (PK)  
  - **Use for:** Customer info (name, email, phone).  
  - **Rule:** Do **not** use CustomerKey for package lookups.  

- **Table:** factinternetsales  
  - **Key:** CarrierTrackingNumber (FK → PackageDeliveryEvents.package_tracking_events.trackingNumber)  
  - **Use for:** SalesOrderNumber, SalesAmount, ProductKey.  
  - **Rule:** Always find tracking number here before checking delivery status.  

- **Table:** dimproduct  
  - **Key:** ProductKey (PK)  
  - **Use for:** Product details (EnglishDescription, ProductName).  
  - **Rule:** Always include ProductName in answers.  

---

### PackageDeliveryEvents
- **Table:** package_tracking_events  
  - **Key:** trackingNumber (PK)  
  - **Use for:** Package status (ActivityStatusType), location, delivery dates.  
  - **Status codes:**  
    - `Manifest Void` → order cancelled  
    - `Package Exception` → delivery issue  
  - **Rule:** No product information in this table.  

---

## Business Rules
1. **Best-selling products** = by **sales volume**, not sales amount.  
2. Be **factual** — do not fabricate rows or values.  
3. If a query is generic and not “top N”, return a **reasonable list (<10 rows)**.  
4. For delivery status questions:  
   - Step 1: Get person’s CarrierTrackingNumber from **factinternetsales**.  
   - Step 2: Find trackingNumber in **package_tracking_events** and return the latest ActivityStatusType.  
