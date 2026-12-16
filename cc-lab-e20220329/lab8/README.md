
# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** KAING Sophea
- **Student ID:** e20220329
- **Date completed:** December 16, 2026
- **Public estimate link:** https://calculator.aws/#/estimate?id=bbd44a736d972757770b53bb7fb4d6204707164e
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| **Service** | **Monthly cost (USD)** | **12-month cost (USD)** |
| :--- | ---: | ---: |
| Elastic Load Balancing | 460.27 | 5,523.24 |
| Amazon EC2 | 29.86 | 358.32 |
| Amazon RDS for MySQL | 285.07 | 3,420.84 |
| **Total** | **775.20** | **9,302.40** |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

### 1. Which service costs the most in your estimate? Give one reason from its configuration.

Elastic Load Balancing costs the most at $460.27 per month. One reason is that the configuration has high traffic, including 100 new connections per second, 400 requests per second, and 20 rule evaluations per request.

### 2. Change the RDS deployment from Multi-AZ to Single-AZ (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?

When I change RDS from Multi-AZ to Single-AZ, the estimated cost decreases because Single-AZ uses only one database instance instead of multiple Availability Zones.

The Single-AZ monthly cost is: **[FILL IN AFTER CHECKING AWS]**

By choosing Single-AZ, I lose the additional standby database instance and the automatic failover protection provided by Multi-AZ. This reduces availability if the database instance or Availability Zone has a failure.

### 3. The EC2 workload uses Daily spike traffic (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?

Daily spike traffic is cheaper because the application normally uses only one EC2 instance and scales to two instances during peak traffic. This avoids paying for two instances all the time and reduces unnecessary costs.

### 4. Why is it useful to estimate the cost of an architecture before deploying it?

Estimating costs before deployment helps us understand the expected AWS expenses, choose suitable resources, control the budget, and avoid unexpected or high bills. It also helps us make better decisions about cloud infrastructure.

---

## AI note (optional)

One suggestion an AI tool gave me was to check that all three AWS services were successfully added before reviewing the cost summary. I checked this by opening My Estimate in AWS Pricing Calculator and confirming that Elastic Load Balancing, Amazon EC2, and Amazon RDS for MySQL were all displayed.
