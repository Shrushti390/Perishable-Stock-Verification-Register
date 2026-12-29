# A4. Database Storage Algorithm
## Perishable Stock Verification Register

Step 1: Receive item, batch_no, quantity, manufacturing_date, expiry_date
Step 2: Check quantity > 0, if not reject
Step 3: Check expiry_date > manufacturing_date, if not reject
Step 4: Check batch_no is unique, if duplicate reject
Step 5: If all rules pass, save record in StockBatch table
Step 6: Show message: Record Saved Successfully

Tables: Item, StockBatch, Verification, User
Primary Key: item_id, batch_id, verification_id, user_id
Foreign Key: item_id in StockBatch, batch_id in Verification
