# Case Study: Ransomware Threat Analysis for "BostonTorontoCoffee"

*BostonTorontoCoffee is a fictional company from a graduate course case study. This summary is my own analysis.*

## Threat
Ransomware with **double extortion**: attackers steal data, then encrypt systems and demand payment for both decryption and silence.

## Risk Rating

| Area | Potential impact | Likelihood | Impact | Rating |
|---|---|---|---|---|
| Operational disruption | POS and ordering encrypted; stores close or go cash-only; payroll stops | High | Severe | **Critical** |
| Financial loss | Lost daily sales across hundreds of stores, recovery costs, fines | High | High | **High** |
| Customer data exposure | Loyalty and payment data stolen; breach notification and PCI DSS scrutiny | Medium | Severe | **High** |
| Reputational damage | Customers move to competitors | Medium | High | **High** |

## Real-World Example: Blue Yonder and Starbucks (November 2024)
The Termite ransomware group attacked Blue Yonder, a supply-chain SaaS provider. Starbucks used the platform for barista scheduling and payroll, and had to pay staff manually across about 11,000 North American stores until service returned roughly three weeks later. The group claimed about 680 GB of stolen data. **Lesson:** a retailer can be badly disrupted without being breached directly, so suppliers are part of the attack surface.

## Recovery Priorities

| Priority | System | Interim workaround | Target |
|---|---|---|---|
| 1 | POS and payment processing | Offline card processing and cash | 4 hours |
| 2 | Web and mobile ordering | In-store orders only | 24 hours |
| 3 | Customer data and loyalty | Points honoured manually later | 48 hours |
| 4 | Payroll and scheduling | Manual pay calculation | 72 hours |
| 5 | Corporate office systems | Laptops from a clean image | 1 week |

## Key Recommendations
1. **Protect backups** so systems can be restored without paying.
2. **Monitor centrally** with a SIEM to catch attacks before encryption.
3. **Secure suppliers** with breach-notification terms and contingency plans.
4. **Keep stores trading** with a rehearsed continuity plan.
