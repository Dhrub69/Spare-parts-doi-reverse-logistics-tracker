# Spare Parts Inventory (DOI), Dispatch & Reverse Logistics Tracker (Excel)

A field-service supply-chain workbook monitoring **Days of Inventory (DOI)** across **6 Regional Service Hubs and 12 appliance spare parts (72 SKU-Hub lines)**, prioritizing warehouse dispatches for pending service calls, and tracking **85 defective spare-part returns** through reverse logistics.

## Dashboard Preview
<img width="1088" height="781" alt="WhatsApp Image 2026-12-04 at 06 03 13" src="https://github.com/user-attachments/assets/0592c5e3-a06c-4a10-a1ec-8dd50f6ebf53" />


## Service Hub DOI Inventory Tracker
<img width="1600" height="654" alt="WhatsApp Image 2026-12-04 at 06 04 02" src="https://github.com/user-attachments/assets/84937626-ca18-4a83-81f4-112cd3376fb9" />

## Key Features Built
- **DOI & Stock Health Monitoring (`DOI_Inventory_Tracker`):** Calculates `DOI = Current Stock / Avg Daily Usage` to automatically flag **Stock-Out Risk (<10 days DOI)** and **Excess Stock (>45 days DOI)** with Conditional Formatting.
- **Dispatch Priority Planning (`Dispatch_Priority_Plan`):** Uses `SUMIFS`, `COUNTIFS`, and `IF` logic to compare pending service calls and at-risk hubs against Central Warehouse stock, assigning `P1 - Immediate`, `P2 - High`, or `P3 - Routine` dispatch priorities and flagging warehouse shortages.
- **Defective Return Tracking (`Reverse_Logistics_Returns`):** Tracks faulty parts from service hubs through Pickup, Transit, QC Inspection, and Warehouse Closure using `VLOOKUP` and flags overdue returns exceeding a 7-day reverse logistics SLA.

## Key Operational Findings
- **Inventory Imbalance:** 14 SKU-hub lines are at Stock-Out Risk (heaviest in Kolkata and Delhi Hubs), while 20 lines sit in Excess Stock (>45 days DOI).
- **Dispatch Priorities:** 294 units recommended for replenishment; **Smart Lock Biometric Module** flagged as *Escalate to Supply* due to low Central Warehouse coverage.
- **Reverse Logistics:** 41 open defective returns worth ₹1,18,550 remain unclosed, including 20 shipments overdue past the 7-day SLA.

## Files Included
- `Spare_Parts_DOI_Reverse_Logistics_Tracker.xlsx` — Complete 5-tab Excel workbook (`Dashboard`, `Summary_Tables`, `DOI_Inventory_Tracker`, `Dispatch_Priority_Plan`, `Reverse_Logistics_Returns`).
