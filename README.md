## Ledger-Backed Wallet System (90 minutes)

---

## 📌 Candidate Assignment

### Context
You are building a simplified custody ledger system.  
All balances must be derived from immutable ledger entries. The system must be safe under retries and concurrent requests.

You are **not required** to build any UI.

---

## Requirements

### 1. Data Model

#### Account
| Field | Type |
|-----|-----|
| id | integer |
| owner_email | string (unique, required) |
| created_at | datetime |

#### LedgerEntry
| Field | Type |
|-----|-----|
| id | integer |
| account_id | integer |
| amount_cents | integer |
| currency | string (e.g. \"USD\") |
| entry_type | enum (`deposit`, `withdrawal`) |
| request_id | string |
| created_at | datetime |

---

### 2. Business Rules

- `deposit` **adds** to balance  
- `withdrawal` **subtracts** from balance  
- `amount_cents` must be greater than 0  
- Balance **must not** go negative  
- Balance must be **derived** from ledger entries (do not store balance column)  
- Each `(account_id, request_id)` pair must be **idempotent**  
- The system must be **safe under concurrent requests**

---

### 3. API Endpoints

#### Create Account
```http
POST /accounts
```

```json
{ "owner_email": "user@example.com" }
```

---

#### Get Balance
```http
GET /accounts/:id/balance
```

Response:
```json
{
  "account_id": 1,
  "currency": "USD",
  "balance_cents": 1500
}
```

---

#### Post Ledger Entry (Idempotent)
```http
POST /accounts/:id/ledger_entries
```

```json
{
  "entry_type": "withdrawal",
  "amount_cents": 500,
  "currency": "USD",
  "request_id": "req-abc-123"
}
```

**Behavior**
- Same `request_id` for the same account must return the **original entry**
- Withdrawal that causes negative balance must fail gracefully

---

### 4. Constraints

- Balance updates must be **atomic**
- Business logic must **not** live in controllers
- Use integer cents (no floats)
- Follow Rails best practices

---

### 5. Deliverables

- Working Rails app
- Clear errors (HTTP status + JSON error)
- Clear error handling
- Reasonable structure and naming
- Tests are optional but encouraged

---

---