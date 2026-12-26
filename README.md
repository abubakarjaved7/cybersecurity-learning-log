# Cybersecurity Learning Log

Documenting my daily transition from CS fundamentals into cybersecurity and AI security—combining hands-on TryHackMe labs with real-world incident analysis.

## Progress & Lab Log

| # | Date | Type | Topic / Room | Key Takeaway |
|---|------|------|--------------|--------------|
| 1 | 2026-12-25 | TryHackMe Lab | Offensive Security Intro | Hidden URLs aren't secure—used directory enumeration (`dirb`) to find `/bank-transfer` and learned why proper access control matters. |
| 2 | 2026-12-26 | TryHackMe Lab | Defensive Security Intro | Switched to the blue-team mindset—learned core SOC workflows, Threat Intel, DFIR, and Malware Analysis by triaging a simulated alert, verifying a malicious IP, and blocking it. |

## Case Study Framework
Each real-world cyber incident I analyze follows a 5-column breakdown:
**What Happened → Technology Involved → Controls Failed → How to Detect → How to Prevent**

## Incident Analysis Log (5-Column Case Studies)

| # | Date | Incident | What Happened | Technology Involved | Controls Failed | How to Detect | How to Prevent |
|---|------|----------|---------------|---------------------|-----------------|---------------|----------------|
| 1 | 2026-12-26 | [Nexi Payment Data Breach](https://thehackernews.com/2026/12/nexi-breach-exposes-card-data-from.html) | Unauthorized access (detected Dec 10, 2026) exposed card data from ~42,000 transactions (0.0001% of annual volume), including some CVVs and contact details. | Payment processing systems, cardholder transaction databases, strong customer authentication (app push/biometrics). | Initial access control failed (exact vector undisclosed); exposure of CVV data indicates either improper retention/logging or interception during live processing. | Monitor for anomalous bulk database queries, unexpected access to payment-processing servers, unusual outbound data transfers, and spikes in card-testing/fraud alerts. | Never store CVV after authorization (PCI DSS), use tokenization and end-to-end encryption, enforce least-privilege access & MFA on payment systems, and require SCA/biometrics for transactions. |
