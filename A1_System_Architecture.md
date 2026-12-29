# A1. System Architecture
## Project: Perishable Stock Verification Register
## Theme 1: Rule-Checked Records Register

### Team and Engines
- Engine 1: Stock Record Engine - Ruthika (Database)
- Engine 2: Frontend Interface Engine - Basamma (Frontend)
- Engine 3: Rule Checking Engine - Kushi (Backend)
- Engine 4: Verification and Testing Engine - Srushti (Testing)

### Engine 1: Stock Record Engine
Stores item, batch number, quantity, manufacturing date and expiry date in database tables.

### Engine 2: Frontend Interface Engine
Takes input from user through forms and displays stock records, errors and verification status.

### Engine 3: Rule Checking Engine
Checks rules before saving: expiry date after manufacturing date, quantity greater than 0, unique batch number, expired item cannot be marked as good stock. Invalid record is rejected.

### Engine 4: Verification and Testing Engine
Compares physical stock with system stock, marks Verified / Mismatch / Expired, and tests all rules with correct and wrong data.

### Engine Boundaries
Frontend only collects and displays data. Backend checks rules. Database stores only valid records. Testing verifies every rule and verification result.
