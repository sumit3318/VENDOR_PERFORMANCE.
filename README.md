📋 Project Summary: Vendor Sales & Inventory Efficiency Analysis
This analysis focuses on understanding vendor-level performance by exploring sales, purchases, profit margins, inventory turnover, and pricing efficiency. Data was extracted from a SQLite database (vendor_sales_summary) and cleansed for valid profitability and sales volume.

🔍 1. Data Cleaning & Exploration
Removed vendors with zero or negative GrossProfit, ProfitMargin, or TotalSalesQuantity.

Used boxplots and histograms to identify outliers and distribution skewness across numeric metrics.

📈 2. Vendor & Brand Sales Performance
Top vendors and brands were identified using aggregated TotalSalesDollars.

Bar plots visualized the top 10 vendors and brands by sales, enhanced with currency formatting (e.g., $1.2M, $800K).

A format_dollars() function was used to make financial data more interpretable.

🧠 3. Profitability Insights
Brands with low sales but high profit margins were filtered using quantiles.

These niche brands may be underutilized and have potential for higher marketing or distribution push.

📊 4. Vendor Contribution Analysis
Created a Pareto chart to show top 10 vendors' contribution to total purchase spend.

Added cumulative contribution % to visualize the 80/20 rule — top vendors often contribute 80% of purchase value.

Created a donut chart to visually show the gap between top vendors and "Other Vendors".

🔄 5. Inventory Efficiency Metrics
Calculated UnitPurchasePrice = TotalPurchaseDollars / TotalPurchaseQuantity.

Segmented vendors into Small, Medium, and Large order sizes using qcut.

Found that large order sizes lead to ~72% lower unit costs than small ones — confirming bulk pricing benefits.

🚨 6. Low Stock Turnover Vendors
Identified vendors with stock turnover < 1, signaling overstocking or poor sales velocity.

These vendors were listed based on average stock turnover — lowest turnover vendors were highlighted for optimization.

📦 7. Unsold Inventory Capital
Calculated unsold inventory value as: UnsoldInventoryValue = (TotalPurchaseQuantity - TotalSalesQuantity) * UnitPurchasePrice
This revealed the total capital locked in unsold inventory, which can impact cash flow and profitability.
Large unsold values suggest need for better stock planning or liquidation strategies.



✅ Conclusion
This analysis provides clear direction for operational improvements:

📉 Reduce excess stock by addressing vendors with low stock turnover and high unsold capital.

📦 Use bulk purchase benefits wisely — larger orders reduce cost per unit but must be balanced with demand.

💰 Unlock tied-up capital by reviewing slow-moving items and improving demand forecasting.

📊 Optimize vendor selection using profit margins, turnover efficiency, and purchase contribution insights.
