# Task 1: Masked Data Record

## Original Production Sample
- Name: Priya Mehta
- Email: priya.mehta@gmail.com
- Phone: 9876543210
- Date of Birth: 1992-03-15
- PAN Number: BZMPM1234C
- Credit Card: 4532-8765-1234-5678
- Order Amount: INR 4,850
- Shipping Address: 14B, Sector 62, Noida, Uttar Pradesh - 201309

---

## Masked Version Using Multiple Techniques

### Name: P**** M**** 
**Technique:** Character Masking  
**Reason:** Protects individual identity while maintaining recognizability that this field contains a name. This allows test scenarios to work with realistic name structures without exposing the actual person's identity.

### Email: NULL
**Technique:** Nulling Out  
**Reason:** Not required for initial registration validation test case. Removing sensitive contact information reduces exposure surface and is appropriate when the specific email address is not critical to the test scenario.

### Phone: 987654XXXX
**Technique:** Character Masking (Partial)  
**Reason:** Preserves the Indian phone number format (10 digits) for validation testing while masking the latter portion that could be used to identify or contact the individual. Allows tests to verify phone number format acceptance without exposing the real number.

### Date of Birth: 1992-06-22
**Technique:** Date Aging (Random Interval Shift)  
**Reason:** Maintains valid date format and realistic age profile for testing age-based business logic, while obscuring the actual birth date. The shift of ~3 months removes the original data's specificity while keeping the demographic category intact.

### PAN Number: BZMPM9999Z
**Technique:** Substitution (Fake but Valid Format)  
**Reason:** Replaces with a realistic but fictitious PAN number following India's PAN format (10 alphanumeric characters). Allows tax/compliance tests to validate PAN format acceptance without storing real personal identification numbers.

### Credit Card: 4532-XXXX-XXXX-5678
**Technique:** Character Masking (Tokenization Hybrid)  
**Reason:** Industry-standard approach following PCI-DSS compliance. Retains only the first 4 and last 4 digits for reconciliation purposes while masking the sensitive middle sections. This enables payment flow testing without exposing the full card number.

### Order Amount: INR 4,600
**Technique:** Number Variance (Random Offset)  
**Reason:** Shifts the order value by ±250 to preserve realistic transaction magnitude and currency format while removing the original transaction amount. Maintains business logic testing capability (e.g., tax calculation, shipping cost tiers) without exposure to actual customer spending data.

### Shipping Address: 14B, Sector 62, XXXX, Uttar Pradesh - 201309
**Technique:** Partial Substitution  
**Reason:** Substitutes the specific city name while retaining state and postal code format for location-based testing. This allows regional delivery logic testing (postal code validation, state-based tax rules) without revealing the exact delivery location of a real customer.

---

## Summary of Techniques Used

| Field | Technique | Safety Level |
|-------|-----------|--------------|
| Name | Character Masking | High |
| Email | Nulling Out | Maximum |
| Phone | Character Masking (Partial) | High |
| DOB | Date Aging | Medium-High |
| PAN | Substitution | High |
| Credit Card | Character Masking + Tokenization | Maximum |
| Order Amount | Number Variance | High |
| Address | Partial Substitution | Medium-High |

All techniques preserve format and type while removing personally identifiable information (PII) that could be used for unauthorized contact or fraud.
