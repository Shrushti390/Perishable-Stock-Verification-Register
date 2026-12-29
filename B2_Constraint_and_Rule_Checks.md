# B2. Constraint and Rule Checks
## Perishable Stock Verification Register

Check 1: quantity <= 0 -> Reject, show Error
Check 2: expiry_date <= manufacturing_date -> Reject, show Error
Check 3: duplicate batch_no -> Reject, show Error
Check 4: empty item_name -> Reject, show Error
Check 5: expiry_date < today -> Status Expired
Check 6: physical quantity mismatch -> Status Mismatch
Check 7: all correct -> Record Saved, Status Verified
