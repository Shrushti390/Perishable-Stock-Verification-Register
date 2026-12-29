# A5. Test Cases
## Perishable Stock Verification Register
## Engine 4: Verification and Testing - Srushti

TC1: Quantity 50, correct dates - Record Saved - Pass
TC2: Quantity 0 - Error - Pass
TC3: Quantity -10 - Error - Pass
TC4: Expiry before Manufacturing - Error - Pass
TC5: Same Batch Number again - Error - Pass
TC6: Physical Quantity = System Quantity - Verified - Pass
TC7: Physical Quantity != System Quantity - Mismatch - Pass
TC8: Expiry date passed - Expired - Pass
