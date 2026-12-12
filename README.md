# AI-Retail-Intelligence

Machine Learning and Business Analytics project for customer segmentation and revenue prediction.

## Goals

- Understand and clean retail transaction data
- Predict each customer's revenue over the next 90 days
- Segment customers by recency, frequency and monetary value (RFM)

## Structure

```
data/             Local data files (not committed) and data notes
notebooks/        01 understanding, 02 cleaning, 03 regression, 04 segmentation
reports/          Metrics and segment summaries written by the notebooks
visualizations/   Charts written by the notebooks
```

## Getting started

```bash
git clone https://github.com/AhmedADakhel/AI-Retail-Intelligence.git
cd AI-Retail-Intelligence
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Add your data as described in [data/README.md](data/README.md), then run the notebooks in order.

## Status

Project scaffold. No results are reported yet.

## License

[MIT](LICENSE)
