# E-commerce EDA Scenario Challenge – Answers

## Phase 1: Audit the data first
**Where to begin?**
1. Inspect shape, data types and column meanings.
2. Check missing values.
3. Detect duplicates.
4. Validate ranges and outliers.
5. Review categorical cardinality.
6. Analyze target distribution.

**Dataset findings**
- Rows: 500,000
- Columns: 30
- Return rate: 11.98%
- Major missing columns:
  - return_reason: 440,096
  - days_to_deliver: 15,249
  - shipping_cost: 15,066
  - customer_lifetime_value: 15,004

## Phase 2: Is pricing data skewed?
Yes. The pricing variables are positively skewed.

- product_base_price skewness = 2.01
- final_price skewness = 2.11
- total_amount skewness = 4.38

Interpretation:
A small number of very expensive orders create a long right tail. RobustScaler or log transformations may help.

## Phase 3: Which categorical columns may break an ML pipeline?
High-cardinality columns create encoding challenges.

| Column | Unique Values |
|---------|---------|
| city | 15 |
| order_date | 1095 |
| sub_category | 45 |

Recommended handling:
- OneHotEncoder for low-cardinality categoricals.
- OrdinalEncoder for loyalty_tier.
- Date feature extraction for order_date.
- Consider target/frequency encoding if cardinality grows.

## Phase 4: Why are customers returning products?
Observed return rate: 11.98%

Top return reasons:
return_reason
Not as Described      12080
Defective             12047
Wrong Item            11962
Better Price Found    11933
Changed Mind          11882

Business insights:
- Defective products and incorrect product descriptions are major drivers.
- Category-wise return rates are relatively similar.
- Cancellation status shows the strongest relationship with returns among numeric features.

## Phase 5: ColumnTransformer Pipeline
Recommended pipeline:
- Median imputation + RobustScaler for skewed numeric features.
- Most-frequent imputation + OneHotEncoder for nominal categoricals.
- Ordinal encoding for loyalty tier.

## Phase 6: Correlation & Predictive Power
Most correlated numeric features with returns:
is_returned              1.000000
is_cancelled            -0.094577
rating                  -0.004459
discount_percentage      0.002670
order_id                 0.002068
session_duration_mins    0.002037
final_price             -0.001599
total_amount            -0.001512
product_id              -0.001383
pages_viewed             0.001297

Findings:
- is_cancelled has the strongest relationship with returns.
- Most numeric variables show very weak linear correlation.
- Feature importance methods (Random Forest, XGBoost, Mutual Information) are recommended for deeper analysis.
