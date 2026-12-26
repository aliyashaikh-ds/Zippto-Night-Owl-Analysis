# Zippto Night Owl: Are Late-Night Orders Making or Losing Money?

## Project Overview
Zippto is a 10-minute grocery delivery platform operating across four cities. This project analyzes its late-night delivery service between 12:00 AM and 4:00 AM to evaluate profitability, customer behavior, operational performance, and the impact of a free-delivery experiment.

## Business Objectives
- Compare Night and Day order performance and contribution.
- Analyze city-wise and hourly Night performance.
- Evaluate Night order trends since launch.
- Understand customer repeat behavior and refund patterns.
- Measure the impact of free delivery on order frequency and contribution.
- Develop data-driven business recommendations.

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Excel

## Project Workflow
1. Data loading and quality checks
2. Data cleaning and duplicate removal
3. City standardization and timestamp conversion to IST
4. Test record removal and order ID resolution
5. Delivered, refunded, and cancelled order analysis
6. Night vs Day classification
7. Revenue and contribution calculations
8. City-wise, hourly, and weekly analysis
9. Customer behavior and refund analysis
10. Free-delivery experiment analysis
11. Statistical significance testing
12. Business insights and recommendations

## Key Findings

| Metric | Result |
|---|---:|
| Total Delivered Orders | 316,981 |
| Night Orders | 29,343 |
| Night Share of Orders | 16.89% |
| Night Contribution per Order Before Fixed Store Costs | ₹48.71 |
| Day Contribution per Order | ₹97.17 |
| Night Contribution per Order After Fixed Store Cost Allocation | −₹21.52 |
| Night Repeat Rate | 85.72% |
| Night On-Time Delivery Rate | 80.31% |
| Day On-Time Delivery Rate | 66.58% |

## Free Delivery Experiment
- Average Night orders per assigned user increased from 0.65 to 0.75.
- Order frequency increased by approximately 14.85%.
- Contribution per assigned user decreased from ₹40.30 to ₹27.82.
- Contribution declined by approximately 30.96%.
- The financial difference was statistically significant using Welch's independent samples t-test.

## Business Recommendations
- Avoid blanket free-delivery promotions.
- Test targeted delivery incentives.
- Review fixed Night store operating costs.
- Optimize operations based on hourly and city-level demand.
- Monitor contribution after fixed costs rather than focusing only on order volume.
- Conduct further controlled experiments before expanding Night operations.

## Project Deliverables
- Python analysis notebook
- Data cleaning and preparation
- Business question analysis
- City, hourly, and weekly performance analysis
- Free-delivery experiment and statistical testing
- Excel analysis report
- Business recommendations

## Conclusion
Zippto Night service generates meaningful customer activity but faces profitability challenges under the current cost structure. Free delivery increases order frequency but significantly reduces contribution per customer.

The recommended strategy is to optimize operating costs and use targeted promotions while evaluating future growth through financial sustainability.

## Author
Computer Science Engineering Student | Data Science

## Disclaimer
This project was developed for analytical and educational purposes using the dataset provided for the business analysis challenge.
