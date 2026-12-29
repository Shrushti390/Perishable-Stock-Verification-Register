# A2. ER Diagram and Data Model
## Project: Perishable Stock Verification Register

## Entities and Attributes

### 1. Item
- item_id (PK)
- item_name
- category
- unit

### 2. StockBatch
- batch_id (PK)
- item_id (FK)
- batch_no (Unique)
- quantity
- manufacturing_date
- expiry_date
- status

### 3. Verification
- verification_id (PK)
- batch_id (FK)
- physical_quantity
- verification_date
- result (Verified / Mismatch / Expired)
- verified_by (FK)

### 4. User
- user_id (PK)
- name
- role

## Relationships
- One Item has many StockBatches (1:N)
- One StockBatch has many Verifications (1:N)
- One User does many Verifications (1:N)

## ER Diagram
Item (1) ----< (N) StockBatch (1) ----< (N) Verification (N) >---- (1) User

## Keys
- PK: item_id, batch_id, verification_id, user_id
- FK: StockBatch.item_id, Verification.batch_id, Verification.verified_by
- Unique: StockBatch.batch_no
