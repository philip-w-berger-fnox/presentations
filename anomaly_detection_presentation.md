---
marp: true
theme: fortnox
math: katex
footer: 'Fortnox'
paginate: true
---

<!-- _class: lead -->

# HS-6069 Anomaly detection model selection

<!--
This is the title slide. The _class: lead directive applies
the dark green background with decorative bars.
-->

---

# Background

- Monitor how our clients use our products to detect suspicious activity. 
- A common scenario is to compare recent activity with historical activity.

---

# Baseline -- simple moving average thresholding (1/2)

The absolute easiest rule to implement is to compute a simple moving average (SMA) over a historical window (like 12 months) and flag any activity that deviates from this average by a certain threshold.

* For example, flag if: 

    $$ current\_month > 2 * Mean(last\_12\_months)$$

* Where:

  - $current\_month$ is the activity in the current month, could be amount / count for any service
  - $Mean(last\_12\_months)$ is the average activity over the last 12 months
  - $2$ is the threshold multiplier, can be tuned based on sensitivity needs 

---

# Baseline -- simple moving average thresholding (2/2)

**Weaknesses of this approach:**

| Problem                   | Description                                                                     | Consequence                                                                                                  |
| ------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Outlier contamination** | A single large legitimate transaction in history inflates the mean              | Future anomalies must be even larger to trigger; false negatives increase                                    |
| **Variance blindness**    | Treats a client with stable 10k ± 500/month the same as one with 10k ± 5k/month | Either too sensitive for volatile clients (false positives) or too lenient for stable ones (false negatives) |
| **Cold start**            | New clients have no history                                                     | Cannot monitor during the highest-risk onboarding period                                                     |

---

# Z-score Thresholding (1/2)

$$Z = \frac{X - \mu}{\sigma}$$

* Where:
  - X = current month's value
  - $\mu$ = mean of historical window
  - $\sigma$ = standard deviation of historical window

* **Flag if:** $|Z| > threshold$ (typically 2 for ~95% coverage, 3 for ~99.7%)

    Solves for variance blindness.

---

# Z-score Thresholding (2/2)

* **Example:**
  - Client A: $\mu$ = 10 000 kr, $\sigma$ = 500 kr → $Z > 2$ triggers at 11 000 kr
  - Client B: $\mu$ = 10 000 kr, $\sigma$ = 3 000 kr → $Z > 2$ triggers at 16 000 kr

* With a mean 2× threshold, both would trigger at 20 000 kr. That means we miss the spike of Client A of 15 000 kr which is $10 \sigma$!

* **Weaknesses:**
  - Still sensitive to outliers in historical data that can affect $\mu$ and $\sigma$.

---

#  Modified Z-Score Thresholding (1/2)

$$M = \frac{0.6745 * (X - \tilde{X})}{MAD}$$

* Where:
  - $X$ = Current month's value
  - $\tilde{X}$ = Median of historical window
  - $MAD = median(|X_i - \tilde{X}|)$ = Median Absolute Deviation
  - $0.6745$ = Scaling factor to make comparable to standard deviation for normal distributions

* **Flag if:** |M| > threshold (typically 3.5)

    Solves for outlier contamination and variance blindness.


---

# Modified Z-Score Thresholding (2/2)

Median and MAD are robust estimators that are less influenced by extreme values in the historical data. If a money launderer "tests" the system with a large transaction in month 3, the mean would rise, desensitizing future detection. The median remains unchanged.

* **Example:**

    Historical monthly values: $[10, 12, 11, 10, 150, 11, 12, 10, 11, 12, 10, 11]$

    | Statistic | Value |
    | --------- | ----- |
    | Mean      | 22.5  |
    | Median    | 11    |
    | Std Dev   | 38.5  |
    | MAD       | 1.0   |

* Standard Z = $(25.0 - 22.5) / 38.5 = 0.065$ (not flagged)
* Modified Z = $0.6745 * (25.0 - 11) / 1.0 = 9.4$ (flagged!)

---

# Peer group analysis

Tresholding of choice against a peer group rather than client's own historical data.

**Flag if:** $X_{client} ​> P_k$ ​(Peer Group)

**Where:**

- $X_{client}$ = Current month's value for the client
- $P_k$ = k-th percentile of peer group for the current month

Solves the cold start problem. A client with not that much history can still be monitored against similar clients. Takes advantage of Fortnox's large customer base.

**Can group by:**
- Entity type (sole proprietor vs company)
- SNI code
- Etc.

Just need to watch out to not make the peer groups too small.

---

# Benford's Law

Benford's Law states that in many naturally occurring datasets, the leading digit d follows:

$$P(d) = \log_{10}\left(1 + \frac{1}{d}\right)$$

| Leading Digit | 1    | 2    | 3    | 4   | 5   | 6   | 7   | 8   | 9   |
| ------------- | ---- | ---- | ---- | --- | --- | --- | --- | --- | --- |
| Expected %    | 30.1 | 17.6 | 12.5 | 9.7 | 7.9 | 6.7 | 5.8 | 5.1 | 4.6 |


Compute the observed distribution of leading digits in a client's transaction amounts. Flag if significantly different from expected. Example (chi-square test: reject if $\chi ^ 2 > 20.09$ at $\alpha = 0.05$ with 8 degrees of freedom).

Humans creating fake invoices tend to distribute data more uniformly, leading to deviations from Benford's distribution.

**Applicability:**
- Invoice amounts, loan amounts, transaction values
- Requires: Sufficient sample size (~50+ transactions for reliable testing)

---

<!--
End with another title slide for Q&A
-->