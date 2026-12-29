# A3. Engine Interface Contract
## Perishable Stock Verification Register

Frontend sends to Backend: item, batch_no, quantity, manufacturing_date, expiry_date
Backend checks rules and returns: Saved OR Error
Backend sends only valid record to Database
Database gives system quantity to Verification Engine
Verification Engine returns: Verified / Mismatch / Expired
