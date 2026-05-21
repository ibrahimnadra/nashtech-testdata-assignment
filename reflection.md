# Task 3: Reflection on Data Masking and Synthetic Data

## Question 1: Which masking technique did you find most appropriate for the Credit Card field, and why?

The **Character Masking combined with Tokenization approach** (showing only first 4 and last 4 digits: 4532-XXXX-XXXX-5678) is the most appropriate for credit cards. This technique aligns with PCI-DSS (Payment Card Industry Data Security Standard) compliance requirements, which mandate that stored or transmitted card data should never expose more than the first 6 and last 4 digits. Beyond regulatory compliance, this hybrid approach enables critical testing scenarios such as payment reconciliation and transaction matching while eliminating the ability to reconstruct or misuse the full card number even if the masked data is accidentally exposed.

## Question 2: In your team's day-to-day work, where could synthetic or masked data replace real data today?

**Synthetic data** is ideal for: User registration flow testing (creating thousands of realistic but fictional user profiles), load testing with varied demographics and regional data, and developing new features like recommendation algorithms without risking exposure of real customer information. **Masked data** is ideal for: Debugging production issues reported by customers (support teams can investigate masked customer records without seeing PII), training new team members on real data patterns without exposing actual customer details, and creating realistic regression test datasets that mirror production characteristics. Together, these approaches could replace production data in our QA, development, and training environments entirely, dramatically reducing data breach risk while maintaining testing effectiveness and realism.
