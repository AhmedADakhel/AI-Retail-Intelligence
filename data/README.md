# Data

Data files are **not** committed (see `.gitignore`). Never upload private customer data.

Save your transaction file here as `retail_raw.csv`, one row per invoice line:

| Column | Type | Description |
| --- | --- | --- |
| `InvoiceNo` | text | Order identifier |
| `InvoiceDate` | datetime | When the order was placed |
| `CustomerID` | integer | Customer identifier |
| `Quantity` | integer | Units bought (negative for returns) |
| `UnitPrice` | number | Price per unit |

Extra columns are fine. These names match the public
[UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) dataset,
which is distributed as Excel. Convert it to CSV first:

```python
import pandas as pd
pd.read_excel("Online Retail.xlsx").to_csv("retail_raw.csv", index=False)
```
