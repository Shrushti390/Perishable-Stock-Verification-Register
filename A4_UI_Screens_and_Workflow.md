# A4. UI Screens and Workflow
## Project: Perishable Stock Verification Register

## Screens
### 1. Login Screen
User enters username and password. Role is checked: Store Keeper, Verifier or Admin.

### 2. Dashboard Screen
Shows total items, total batches, expired stock count and pending verification count.

### 3. Add Stock Screen
Fields: Item Name, Batch Number, Quantity, Manufacturing Date, Expiry Date
Button: Save Stock
Error message is shown if any rule fails.

### 4. View Stock Screen
Table showing Item, Batch No, Quantity, Expiry Date and Status.
Expired items are highlighted in red.

### 5. Verification Screen
Fields: Batch Number, Physical Quantity, Verification Date
Button: Verify
Result shown: Verified / Mismatch / Expired

## Workflow
Login -> Dashboard -> Add Stock -> Rule Checking -> Save / Reject -> View Stock -> Verify Physical Stock -> Show Result

## Rule Messages
- Quantity must be greater than 0
- Expiry date must be after manufacturing date
- Batch number already exists
- Expired item cannot be marked as good stock
