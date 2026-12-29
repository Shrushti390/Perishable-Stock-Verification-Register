# A5. Integration Map
## Perishable Stock Verification Register

Engine 1 Database (Basamma) connects to Engine 3 Backend
Engine 2 Frontend (Kushi) connects to Engine 3 Backend
Engine 3 Rules (Basamma) connects to Engine 1 Database
Engine 4 Verification (Srushti) connects to Engine 1 Database

Flow:
User -> Frontend Form -> Backend Rule Check -> Database Save
User -> Physical Count -> Verification Engine -> Database -> Result Verified / Mismatch / Expired
