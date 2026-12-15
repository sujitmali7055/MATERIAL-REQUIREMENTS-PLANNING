 Workbook Architecture (5 Tabs)
1. **` Dashboard`**: Tracks total 8-week MPS units, total planned PO spend, critical shortage counts, on-time coverage rate, and inventory turns with conditional formatting and embedded spend charts.
2. **`Item Master`**: Stores master parameters for 12 components including on-hand inventory, safety stock, supplier lead times (1–3 weeks), unit costs, and dropdown-validated lot-sizing policies (`L4L`, `MOQ`, `FOQ`).
3. **`MPS & BOM`**: Contains the 8-week finished goods build schedule, component usage per assembly, scrap percentages, and open in-transit Purchase Orders (Scheduled Receipts).
4. **`MRP `**: Executes 6-row time-phased planning grids (Gross Requirements, Scheduled Receipts, Projected On-Hand, Net Requirements, Planned Order Receipts, and Planned Order Releases) across 8 weekly buckets using `MAX`, `ROUNDUP`, nested `IF`, and `INDEX` formulas for lead-time offsetting.
5. **`Procurement & PO Action`**: Exception-driven buyer workbench prioritizing immediate Week 1 PO releases, past-due expedite quantities, and weekly cash commitment forecasts.
