# Data Exploration Notes
### `00_data_exploration.ipynb`

---

## Initial Observations

### Geography
- São Paulo is the highest demographic city by a significant margin — over **2x** the second highest city.
- The state of São Paulo is similarly dominant, with over **3x** the second highest state.
- São Paulo is also where the majority of **sellers** are located.
- This geographic concentration is worth flagging as a potential **confound** in delivery and satisfaction analysis — São Paulo customers may have better experiences simply due to proximity to sellers, not service quality.

### Geolocation DataFrame
- `geolocation_df` appears to map zip code prefixes to city and state.
- For my purposes, this is likely **unnecessary** as `customer_df` already contains city and state information.
- Could potentially be revisited for a more precise **distance-to-seller** feature, but this is a stretch goal.

---

## Key Issues to Investigate

### `customer_df` — `customer_id` vs `customer_unique_id`
- There are **two customer identifier columns**: `customer_id` and `customer_unique_id`.
- Need to investigate whether `customer_id` is truly unique per person or per order.
- Suspicion: Olist may generate a **new `customer_id` per order** as an anonymization technique, making `customer_unique_id` the actual person-level identifier.
- This is critical. If true, **all customer-level analysis must use `customer_unique_id`**, not `customer_id`.
- This also directly explains why top `customer_id` order counts appear to be 1 — it would mean every order looks like a first-time customer at the `customer_id` level.

---

### `order_items_df` — Freight Value Per Item
- `order_items_df` contains both a `price` and `freight_value` column **per item**.
- Need to investigate whether freight is charged per item or per order.
- Hypothesis: Olist is a **multi-seller marketplace** — items from different sellers within the same order may each carry their own freight charge, while items from the same seller likely share it.
- **Action:** Check multi-item orders to understand freight structure. For `master_orders`, aggregate as:
  - `total_item_value = sum(price)`
  - `total_freight_value = sum(freight_value)`
  - `total_order_value = total_item_value + total_freight_value`
- Freight value of **409** may be an anomaly — flag for outlier check.

---

### `order_payments_df` — Three Issues

**1. Payment Sequential of 29**
- The max `payment_sequential` of 29 is likely an anomaly.
- Customers can split payment across multiple methods (e.g. multiple cards + vouchers).
- A sequential of 29 suggests either voucher stacking or a data error.
- **Action:** Inspect the specific orders involved. Decision: aggregate all payment rows per order — `total_payment_value = sum(payment_value)`.

**2. Payment Value of 0**
- A `payment_value` of 0 needs investigation.
- Likely represents a **cancelled order**, **declined card**, or a fully voucher-covered order.
- **Action:** Cross-reference with `order_status`. Likely to be excluded from revenue analysis.

**3. Payment Installments of 0 + `payment_type` = "undefined"**
- Both are likely **bad data** with no recovery path.
- Installments of 0 may correlate with payment value of 0 — likely the same set of problematic records.
- `payment_type` of "undefined" is unambiguous bad data.
- **Action:** Drop all rows where `payment_type == 'not_defined'`. Document the count lost.

---

### `review_df` — Several Issues

**Non-Unique `review_id`**
- `review_id` is not unique, which is unexpected.
- Could indicate a customer received a review request twice and responded twice, or a system logging artifact.
- **Action:** Deduplicate by keeping the most recent `review_answer_timestamp` per `order_id`. One order = one review.

**Reviews Are at Order Level, Not Item Level**
- Order reviews appear to be associated with the **complete order**, not individual items.
- This is likely a delivery/experience review rather than a product review.
- **Implication:** Cannot attribute sentiment to specific products. This is a **data limitation** to document — it affects the NLP notebook directly.

**Missing Review Titles and Messages**
- Some reviews are missing both `review_title` and `review_comment_message`.
- More titles are missing than messages — a title is likely **optional** in Olist's review flow.
- **Action:** Confirm this assumption. Missing messages are expected (~58% of reviews have no text) — the NLP notebook will work on the subset that does.

**Language — Portuguese**
- Reviews are written in **Portuguese**.
- Two options for NLP:
  - Translate to English using `deep-translator` (simple, but introduces translation error).
  - Use a **multilingual sentiment model** such as `cardiffnlp/twitter-xlm-roberta-base-sentiment` which handles Portuguese natively — more robust and more impressive.
- **Action:** Decide on approach before notebook 03. Whichever is chosen, translation or embedding should be done **once** during cleaning and saved to `data/processed/` — not recomputed each run.

---

### `orders_df` — Missing Values in Timestamp Columns

- Missing values exist in: `order_approved_at`, `order_delivered_carrier_date`, `order_delivered_customer_date`.
- Hypothesis: missing timestamps **correlate with order status** — undelivered, cancelled, or processing orders would naturally have no delivery timestamp.
- **Action:** Cross-reference nulls with `order_status`. Expected pattern:
  - `order_delivered_customer_date` is null → order not yet delivered
  - `order_delivered_carrier_date` is null → order still in processing
  - `order_approved_at` is null → payment never cleared (cancelled)
- Decision: filter to `order_status == 'delivered'` as the base dataset for most analyses. Keep cancelled orders separately for churn analysis.

---

### `products_df` — Missing Names and Category Translation

- Products are identified by **category** rather than product name — only `product_category_name`, `name_length`, and `description_length` are available.
- `description_length` is likely a more useful signal than `name_length` — a richer description may correlate with product quality or information transparency.
- A **separate translation CSV** maps Portuguese category names to English. Need to verify it covers all unique categories — likely 1–2 mappings are missing and will need to be added manually.
- **Action:** Check translation coverage. Manually map any missing categories — there are only ~70 unique categories so this is manageable. Document all manual mappings.

---

### Zip Code Prefixes — Customers and Sellers
- Both `customers_df` and `sellers_df` contain **zip code prefixes**, not full zip codes.
- These are Brazilian CEP prefixes — the first 5 digits of an 8-digit postal code.
- May be useful for regional grouping or as a proxy feature.
- **Action:** Explore what these prefixes represent geographically. Could be used to enrich features without needing full geolocation data.

---

## Notes for Downstream Notebooks

| Finding | Affects |
|---|---|
| `customer_unique_id` is the correct person-level key | `02_segmentation_churn`, `05_recommendations` |
| Repeat customer rate likely very low (~3%) | `05_recommendations` — cold start problem is real |
| Reviews are order-level, not item-level | `03_nlp_sentiment_topics` — cannot attribute to specific products |
| `seller_id` exists in `order_items_df` | Potential angle: do certain sellers drive worse outcomes? Worth exploring in `01_statistical_analysis` |
| Portuguese review text | `03_nlp_sentiment_topics` — decide on translation vs multilingual model |
| Filter to `order_status == 'delivered'` as base | All notebooks — document explicitly |

---

## Outputs to Produce

- `orders_clean.parquet` — delivered orders only, typed, delivery time computed
- `order_items_agg.parquet` — one row per order (aggregated items + freight)
- `payments_agg.parquet` — one row per order (total value, payment type, installments)
- `reviews_clean.parquet` — deduplicated, one row per order
- `products_clean.parquet` — English category names, missing values handled
- `master_orders.parquet` — all tables joined at order level
- `customer_summary.parquet` — one row per `customer_unique_id` (modeling base table)