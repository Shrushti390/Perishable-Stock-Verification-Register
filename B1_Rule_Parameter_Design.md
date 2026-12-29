# B1. Rule Parameter Design
## Perishable Stock Verification Register

Rule 1: quantity > 0
Rule 2: expiry_date > manufacturing_date
Rule 3: batch_no must be unique
Rule 4: item_name cannot be empty
Rule 5: expired item status = Expired, not Good
Rule 6: physical_quantity = system quantity then Verified
Rule 7: physical_quantity != system quantity then Mismatch
