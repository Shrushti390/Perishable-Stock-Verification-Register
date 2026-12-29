# A3. Use Case and Data Flow Diagram
## Project: Perishable Stock Verification Register

## Actors
- Store Keeper
- Verifier
- Admin

## Use Cases
- Store Keeper: Add Item, Add Stock Batch, View Stock
- Verifier: Verify Physical Stock, Mark Verified / Mismatch / Expired
- Admin: View All Records, View Expired Stock, Manage Users

## Use Case Diagram
Store Keeper ----> Add Stock Batch
Store Keeper ----> View Stock
Verifier ----> Verify Physical Stock
Admin ----> View Expired Stock

## DFD Level 0
User -> [Perishable Stock Verification System] -> Database
Database -> [Perishable Stock Verification System] -> User

## DFD Level 1
1.0 Add Stock: User inputs item, batch, quantity, dates
2.0 Check Rules: System checks expiry date, quantity and unique batch number
3.0 Save Record: Valid record is saved in database, invalid record is rejected
4.0 Verify Stock: Physical quantity is compared with system quantity
5.0 Show Result: Verified / Mismatch / Expired is displayed

## Data Stores
- D1: Item Table
- D2: StockBatch Table
- D3: Verification Table
