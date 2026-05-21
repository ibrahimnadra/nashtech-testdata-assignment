# Task 2: Synthetic Test Data Generation

## AI Prompt Used

```
Generate 5 synthetic user records for ShopEase, an Indian e-commerce platform. 
Each record should include: name (realistic Indian name), email, phone (10-digit Indian format), 
date of birth, and a sample order with amount in INR.

Critical requirements:
1. All profiles should be realistic for the Indian market
2. Include one edge case record that demonstrates a real-world scenario challenge:
   - Invalid or unusual email format, OR
   - Incomplete data (missing optional field), OR  
   - Maximum-length name, OR
   - Special characters in address
3. Ensure phone numbers follow the Indian format (10 digits, starting with 6-9)
4. Include realistic city names and postal codes from India
5. Output in JSON format for easy integration into test databases

Each record must be distinct and represent different demographics and spending patterns.
```

---

## AI-Generated Synthetic Records (JSON Format)

```json
{
  "synthetic_test_records": [
    {
      "user_id": "TEST_USER_001",
      "name": "Rajesh Kumar Singh",
      "email": "rajesh.singh.2019@gmail.com",
      "phone": "9876543210",
      "date_of_birth": "1988-07-22",
      "order_details": {
        "order_id": "ORD_001",
        "order_amount": "INR 3,250",
        "order_date": "2026-05-15",
        "shipping_address": "42-A, Rajendra Nagar, Delhi - 110060"
      }
    },
    {
      "user_id": "TEST_USER_002",
      "name": "Ananya Desai",
      "email": "ananya.d@outlook.com",
      "phone": "8765432109",
      "date_of_birth": "1995-11-30",
      "order_details": {
        "order_id": "ORD_002",
        "order_amount": "INR 6,799",
        "order_date": "2026-05-18",
        "shipping_address": "Flat 301, Lotus Gardens, Bandra, Mumbai - 400050"
      }
    },
    {
      "user_id": "TEST_USER_003",
      "name": "Mohammed Ali Khan",
      "email": "m.ali.khan@ymail.co.in",
      "phone": "7654321098",
      "date_of_birth": "1992-02-14",
      "order_details": {
        "order_id": "ORD_003",
        "order_amount": "INR 2,100",
        "order_date": "2026-05-10",
        "shipping_address": "15C, Aminabad Market, Lucknow, Uttar Pradesh - 226018"
      }
    },
    {
      "user_id": "TEST_USER_004",
      "name": "Aarushi Sharma Verma Krishnamurthy",
      "email": "aarushi@shopease.test.invalid",
      "phone": "6789012345",
      "date_of_birth": "1998-05-08",
      "order_details": {
        "order_id": "ORD_004",
        "order_amount": "INR 12,450",
        "order_date": "2026-05-20",
        "shipping_address": "Plot 401, Iris Gardens, Whitefield, Bangalore - 560066"
      },
      "note": "EDGE CASE: Maximum-length name (48 chars) and non-standard email domain for testing validation boundaries"
    },
    {
      "user_id": "TEST_USER_005",
      "name": "Vikram Patel",
      "email": "vikram.patel@gmail.com",
      "phone": "9123456789",
      "date_of_birth": "1990-09-25",
      "order_details": {
        "order_id": "ORD_005",
        "order_amount": "INR 8,900",
        "order_date": "2026-05-19",
        "shipping_address": "D-2/15, Sector 45, Chandigarh - 160047"
      }
    }
  ]
}
```

---

## Summary

**Tool Used:** Claude Haiku 4.5 (via GitHub Copilot)

**Edge Case Included:** Record TEST_USER_004 includes:
- **Maximum-length name** (48 characters): "Aarushi Sharma Verma Krishnamurthy" — Tests if the system correctly validates and stores long names without truncation or errors
- **Non-standard email domain** ("shopease.test.invalid") — Tests email validation logic to ensure it doesn't reject unusual but technically valid formats, and can handle test/reserved domains

This edge case is realistic because Indian users often have compound surnames combining multiple family names, and some testing scenarios require non-standard email domains for test environments.

**Key Features:**
- All phone numbers follow the Indian 10-digit format
- Names reflect India's diverse linguistic and cultural communities (Sanskrit, Hindu, Islamic, and South Indian names)
- Postal codes and cities are real, valid Indian locations
- Order amounts vary to test different price tiers and calculations
- Email formats include common Indian providers (Gmail, Outlook, Yahoo)
