# SET methods — Warehouse and Orders (11–12)

**Last updated:** 2026-12-25

[← Back to contents](README.md)

---

## 11. Warehouse

### 11.1. `setWarehouse` — Create/update warehouses

**Request:**
```json
{
    "method": "setWarehouse",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "warehouse": [
            {
                "code_1C": "WH001",
                "name": "Main warehouse",
                "active": true
            }
        ]
    }
}
```

---

### 11.2. `setStock` — Set warehouse stock (inventory)

**Description:** Full warehouse inventory. Updates stock for all products sent in the request. By default zeroes stock for products that were **not** included in the request.

> ⚠️ **Rate limit:** Maximum 5 requests per 5 seconds.

**Request:**
```json
{
    "method": "setStock",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "warehouse": [
            {
                "code_1C": "WH001",
                "date": "2025-06-15 12:00:00",
                "dont_zero_others": false,
                "products": [
                    {
                        "code_1C": "000000015",
                        "quantity": 100,
                        "price": 15000.00
                    },
                    {
                        "code_1C": "000000016",
                        "quantity": 50,
                        "price": 12000.00
                    }
                ]
            }
        ]
    }
}
```

**Warehouse parameters:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `code_1C` / `SD_id` | string | ✅ | Warehouse ID |
| `date` | string | ❌ | Inventory date (default: current) |
| `dont_zero_others` | bool | ❌ | `true` — do not zero stock for products not in the request |
| `products` | array | ✅ | List of products with quantity |

**Product parameters:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `code_1C` / `SD_id` | string | ✅ | Product ID |
| `quantity` | float | ✅ | Quantity (≥ 0) |
| `price` | float | ❌ | Cost price |

---

### 11.3. `setPurchase` — Goods receipt

**Description:** Create or update a warehouse receipt (purchase) document. To find an existing document use CS_id / SD_id / code_1C (see identification order in 07-set-references).

**Request:**
```json
{
    "method": "setPurchase",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "purchase": [
            {
                "date": "2025-06-15 10:00:00",
                "comment": "Purchase from supplier",
                "priceType": { "code_1C": "000000001" },
                "store": { "code_1C": "WH001" },
                "shipper": { "code_1C": "SHIP001" },
                "products": [
                    {
                        "code_1C": "000000015",
                        "quantity": 100,
                        "price": 12000.00
                    },
                    {
                        "code_1C": "000000016",
                        "quantity": 50,
                        "price": 11500.00,
                        "mfg_date": "2025-01-10",
                        "exp_date": "2026-01-10"
                    }
                ]
            }
        ]
    }
}
```

**Element fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `CS_id` / `SD_id` / `code_1C` | string | ❌ (one of for update) | Receipt identifier (if empty — new is created) |
| `date` | string | ✅ | Receipt date (`Y-m-d H:i:s`) |
| `comment` | string | ❌ | Comment |
| `priceType` | object | ✅ | Price type (purchase, TYPE=1). CS_id / SD_id / code_1C |
| `store` | object | ✅ | Warehouse. CS_id / SD_id / code_1C |
| `shipper` | object | ❌ | Supplier. CS_id / SD_id / code_1C (if not set — default supplier) |
| `products` | array | ✅ | List of products with quantity and price |

**Product fields in products:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `CS_id` / `SD_id` / `code_1C` | string | ✅ (one of) | Product identifier |
| `quantity` | float | ✅ | Quantity (≥ 0) |
| `price` | float | ✅ | Price (≥ 0) |
| `mfg_date` | string | ❌ | Manufacturing date (Y-m-d) |
| `exp_date` | string | ❌ | Expiry date (Y-m-d) |

---

### 11.4. `setMovement` — Transfer

**Description:** Create a transfer document between two warehouses. Existing transfers cannot be edited. A unique `code_1C` for the document is required.

**Request:**
```json
{
    "method": "setMovement",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "movement": [
            {
                "code_1C": "MOV000001",
                "date": "2025-06-15 07:00:00",
                "comment": "Transfer to agent warehouse",
                "storeFrom": { "code_1C": "WH001" },
                "storeTo": { "code_1C": "WH002" },
                "products": [
                    { "code_1C": "000000015", "quantity": 50 },
                    { "code_1C": "000000016", "quantity": 30 }
                ]
            }
        ]
    }
}
```

**Element fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `code_1C` | string | ✅ | Unique document code (from 1C). Must not match an existing transfer |
| `date` | string | ✅ | Transfer date (`Y-m-d H:i:s`) |
| `comment` | string | ❌ | Comment |
| `storeFrom` | object | ✅ | Source warehouse. CS_id / SD_id / code_1C |
| `storeTo` | object | ✅ | Destination warehouse. CS_id / SD_id / code_1C |
| `products` | array | ✅ | Products and quantity (availability checked on source warehouse) |

**Product fields in products:** `CS_id` / `SD_id` / `code_1C` — product identifier; `quantity` — quantity (float).

---

### 11.5. `setVsExchange` — Exchange (Vansel)

**Description:** Create or update a warehouse exchange document (Vansel scheme). Agent must be VanSelling type; agent warehouse is used.

**Request:**
```json
{
    "method": "setVsExchange",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "vsExchange": [
            {
                "date": "2025-06-15 08:00:00",
                "comment": "Product exchange",
                "priceType": { "code_1C": "000000001" },
                "store": { "code_1C": "WH001" },
                "agent": { "code_1C": "000000003" },
                "products": [
                    { "code_1C": "000000015", "quantity": 20 },
                    { "code_1C": "000000016", "quantity": 10 }
                ]
            }
        ]
    }
}
```

**Element fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `CS_id` / `SD_id` / `code_1C` | string | ❌ (one of for update) | Exchange document identifier |
| `date` | string | ✅ | Date (`Y-m-d H:i:s`) |
| `comment` | string | ❌ | Comment |
| `priceType` | object | ✅ | Price type (TYPE=2). CS_id / SD_id / code_1C |
| `store` | object | ✅ | Source warehouse. CS_id / SD_id / code_1C |
| `agent` | object | ✅ | Vansel agent. CS_id / SD_id / code_1C |
| `products` | array | ✅ | Products and quantity |

**Product fields in products:** product identifier (CS_id / SD_id / code_1C), `quantity` (float, > 0). Price may be taken from price list.

---

### 11.6. `setMovingToFilial` — Move to filial

**Description:** Legacy inter-filial transfer method. Moves products from the current branch warehouse to another branch and immediately creates outgoing/incoming documents (without the `draft -> pending` approval step).

**Request:**
```json
{
    "method": "setMovingToFilial",
    "auth": { "userId": "d0_1", "token": "..." },
    "filial": { "filial_id": "F1" },
    "data": {
        "moving": [
            {
                "date": "2025-06-15 12:00:00",
                "comment": "Transfer to branch F2",
                "priceType": { "code_1C": "000000001" },
                "storeFrom": { "CS_id": "F1-d0_1" },
                "movingTo": {
                    "filialId": "F2",
                    "storeTo": { "CS_id": "F2-d0_1" }
                },
                "products": [
                    { "code_1C": "000000015", "quantity": 100, "price": 12000.00 },
                    { "code_1C": "000000016", "quantity": 50, "price": 11500.00 }
                ]
            }
        ]
    }
}
```

**Element fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `date` | string | ✅ | Transfer date |
| `comment` | string | ❌ | Comment |
| `priceType` | object | ✅ | Price type (purchase). CS_id / SD_id / code_1C |
| `storeFrom` | object | ✅ | Current branch warehouse; **CS_id required** (with branch prefix) |
| `movingTo` | object | ✅ | Destination branch and warehouse |
| `movingTo.filialId` | string | ✅ | Filial code |
| `movingTo.storeTo` | object | ✅ | Destination branch warehouse; **CS_id required** |
| `products` | array | ✅ | Products: identifier, `quantity`, `price` |

---

### 11.7. `setMovementBetweenFilial` — Movements between filials (draft)

**Description:** Creates or updates an inter-filial movement in `draft` status.

> ⚠️ Requires `filial.filial_id` in the request.  
> ⚠️ Movement to the same filial is not allowed.  
> ⚠️ Editing is blocked if movement is already in `pending`.

**Request:**
```json
{
    "method": "setMovementBetweenFilial",
    "auth": { "userId": "d0_1", "token": "..." },
    "filial": { "filial_id": "FIL001" },
    "data": {
        "movement": [
            {
                "code_1C": "MBF000001",
                "date": "2025-06-15 12:00:00",
                "comment": "Transfer to filial FIL002",
                "commForRcvr": true,
                "priceType": { "code_1C": "000000001" },
                "storeFrom": { "code_1C": "WH001" },
                "movingTo": { "filialId": "FIL002" },
                "products": [
                    { "code_1C": "000000015", "quantity": 30, "price": 15000.00 }
                ]
            }
        ]
    }
}
```

**Element fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `CS_id` / `SD_id` / `code_1C` | string | ❌ | Document identifier (for updating existing movement) |
| `date` | string | ✅ | Document date (`Y-m-d H:i:s`) |
| `comment` | string | ❌ | Comment |
| `commForRcvr` | bool | ❌ | Receiver-comment flag |
| `priceType` | object | ❌ | Price type. CS_id / SD_id / code_1C (defaults to TYPE=1 if omitted) |
| `storeFrom` | object | ✅ | Source warehouse. CS_id / SD_id / code_1C |
| `movingTo.filialId` | string | ✅ | Destination filial code |
| `products` | array | ✅ | Products: identifier, `quantity` (> 0), `price` (>= 0) |

---

### 11.8. `setMovementFilialPending` — Send inter-filial movement to pending

**Description:** Moves an inter-filial movement from `draft`/`rejected` to `pending`.

> ⚠️ Works only for inter-filial movement documents.  
> ⚠️ Requires `filial.filial_id`.

**Request:**
```json
{
    "method": "setMovementFilialPending",
    "auth": { "userId": "d0_1", "token": "..." },
    "filial": { "filial_id": "FIL001" },
    "data": {
        "movement": [
            { "SD_id": 95 }
        ]
    }
}
```

**Element fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `CS_id` / `SD_id` / `code_1C` | string | ✅* | Movement document identifier |

> *At least one identifier is required.

---

### 11.9. `setSupplierReturn` — Supplier return

**Description:** Create or update a product return-to-supplier document. Product availability on warehouse is checked.

**Request:**
```json
{
    "method": "setSupplierReturn",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "return": [
            {
                "date": "2025-06-15 14:00:00",
                "comment": "Defect return",
                "priceType": { "code_1C": "000000001" },
                "store": { "code_1C": "WH001" },
                "products": [
                    { "code_1C": "000000015", "quantity": 5, "price": 12000.00 },
                    { "code_1C": "000000016", "quantity": 3, "price": 11500.00 }
                ]
            }
        ]
    }
}
```

**Element fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `CS_id` / `SD_id` / `code_1C` | string | ❌ (one of for update) | Return document identifier |
| `date` | string | ✅ | Date (`Y-m-d H:i:s`) |
| `comment` | string | ❌ | Comment |
| `priceType` | object | ✅ | Price type. CS_id / SD_id / code_1C |
| `store` | object | ✅ | Warehouse. CS_id / SD_id / code_1C |
| `products` | array | ✅ | Products: identifier (CS_id / SD_id / code_1C), `quantity` (> 0), `price` |

---

### 11.10. `setExcretion` — Write-off

**Description:** Create or update a warehouse write-off document. Decreases warehouse stock. Product availability is checked.

**Request:**
```json
{
    "method": "setExcretion",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "excretion": [
            {
                "date": "2025-06-15 16:00:00",
                "comment": "Write-off by act",
                "fromStore": { "code_1C": "WH001" },
                "products": [
                    { "code_1C": "000000015", "quantity": 10 },
                    { "code_1C": "000000016", "quantity": 5 }
                ]
            }
        ]
    }
}
```

**Element fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `CS_id` / `SD_id` / `code_1C` | string | ❌ (one of for update) | Write-off document identifier |
| `date` | string | ✅ | Write-off date (format `Y-m-d H:i:s` or ISO-8601) |
| `comment` | string | ❌ | Comment |
| `fromStore` | object | ✅ | Warehouse. CS_id / SD_id / code_1C |
| `products` | array | ✅ | Products and quantity (positive) |

**Product fields in products:** product identifier (CS_id / SD_id / code_1C), `quantity` (float, > 0).

---

### 11.11. `setCorrection` — Stock correction

**Description:** Manual warehouse stock correction. **Only creation** of new documents is supported; editing existing ones (by SD_id or existing code_1C) is not allowed. Data is passed as an array directly in `data`. Warehouse must be linked to the created warehouse. `quantity` in a line can be positive (increase) or negative (decrease); final stock must not become negative.

**Request:**
```json
{
    "method": "setCorrection",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": [
        {
            "code_1C": "COR000001",
            "date": "2025-06-15 18:00:00",
            "warehouse": { "code_1C": "WH001" },
            "products": [
                { "code_1C": "000000015", "quantity": 5.0 },
                { "code_1C": "000000016", "quantity": -2.0 }
            ]
        }
    ]
}
```

**Element fields (each item in `data` array):**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `code_1C` | string | ❌ | Document code in 1C (new only; if set and already exists — error) |
| `SD_id` | — | ❌ | Do not send; editing by SD_id is not allowed |
| `date` | string | ❌ | Correction date (default: current) |
| `warehouse` | object | ✅ | Warehouse. CS_id / SD_id / code_1C |
| `products` | array | ✅ | Products and stock delta (+ increase, − decrease) |

**Product fields in products:** product identifier (CS_id / SD_id / code_1C), `quantity` (float; may be negative). New stock must be ≥ 0.

---

## 12. Orders

### 12.1. `setOrder` — Create/update order

**Description:** Create or update an order. Includes stock check, reservation, bonus products.

**Request:**
```json
{
    "method": "setOrder",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "order": [
            {
                "code_1C": "ORD000001",
                "status": 1,
                "dateCreate": "2025-06-15 10:00:00",
                "dateShipment": "2025-06-16",
                "comment": "Urgent order",
                "consignment": false,
                "consigDate": null,
                "client": { "code_1C": "000000100" },
                "agent": { "code_1C": "000000003" },
                "expeditor": { "code_1C": "000000005" },
                "priceType": { "code_1C": "000000001" },
                "warehouse": { "code_1C": "WH001" },
                "trade": { "SD_id": "1" },
                "auto_attach_expeditor": false,
                "debtDateExp": null,
                "orderProducts": [
                    {
                        "product": { "code_1C": "000000015" },
                        "quantity": 10,
                        "price": 15000.00,
                        "discount": 5,
                        "returned": 0
                    }
                ],
                "bonusProducts": []
            }
        ]
    }
}
```

**Order fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `code_1C` / `SD_id` | string | ✅ | Order identifier |
| `status` | int | ✅ | Status (1-5). Not required for drafts |
| `draft` | bool | ❌ | `true` — create the order as a draft, see [Draft orders](#draft-orders) |
| `dateCreate` | string | ❌ | Creation date |
| `dateShipment` | string | ❌ | Shipment date |
| `comment` | string | ❌ | Comment |
| `consignment` | bool | ❌ | Consignment |
| `consigDate` | string | ❌ | Consignment date |
| `client` | object | ✅ | Client |
| `agent` | object | ✅ | Agent. If the order has no agent, see [Order without an agent](#order-without-an-agent). The agent must be active if this is required by the [server settings](01-general.md#server-settings-that-affect-requests); otherwise the error is `Agent is not active` |
| `expeditor` | object | ❌ | Expeditor |
| `priceType` | object | ✅ | Price type |
| `warehouse` | object | ✅ | Warehouse |
| `trade` | object | ❌ | Trade direction. `CS_id` / `SD_id` only, see [`getTradeDirection`](02-get-references.md#918-gettradedirection--trade-directions). Applied only when the order is created. If omitted, the first active trade direction is used |
| `auto_attach_expeditor` | bool | ❌ | Auto-attach expeditor |
| `debtDateExp` | string | ❌ | Debt expiry date |
| `orderProducts` | array | ✅ | Order products |
| `bonusProducts` | array | ❌ | Bonus products |

**Order product fields:**

| Field | Type | Description |
|------|-----|----------|
| `product` | object | Product (`code_1C` / `SD_id`) |
| `quantity` | float | Quantity |
| `price` | float | Price (if not set — from price list) |
| `discount` | float | Discount percent (0-100) |
| `returned` | float | Return quantity |

**Order statuses:**

| Status | Description |
|--------|-------------|
| 1 | New |
| 2 | Sent |
| 3 | Delivered |
| 4 | Returned |
| 5 | Cancelled |
| 8 | Draft |
| 9 | Draft pending approval |

**Response:**
```json
{
    "status": true,
    "result": {
        "completed": 1,
        "error": 0,
        "data": {
            "order": [
                {
                    "CS_id": "F1-d0_300",
                    "SD_id": "d0_300",
                    "code_1C": "ORD000001",
                    "status": 1,
                    "orderProducts": [
                        {
                            "CS_id": "d0_15",
                            "SD_id": "d0_15",
                            "code_1C": "000000015",
                            "quantity": 10,
                            "price": 15000
                        }
                    ]
                }
            ]
        },
        "failed": []
    }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `data.order[]` | array | Saved orders: `CS_id`, `SD_id`, `code_1C`, `status`, `orderProducts` |
| `data.order[].status` | integer | Order status at the moment of saving, before the requested `status` is applied: `1` for a new order, `8` for a draft |
| `data.order[].warnings` | array | Draft orders only, see [Draft orders](#draft-orders) |
| `failed` | array | Rejected orders: `CS_id`, `SD_id`, `code_1C`, `error` (message in Russian) and, if applicable, `data` (the part of the request that caused the error) |

> Orders are processed independently: valid orders are saved even if others in the same request have errors. If there is at least one error, the response has `status: false` and `error.code` 400.

#### Order without an agent

Some orders have no sales agent, for example when the client orders directly from the office. The `agent` field is still required, so send this value in it:

```json
{ "agent": { "SD_id": "d0_0" } }
```

The order is saved and shown in SalesDoc as an order without an agent.

#### Draft orders

A draft is an order sent for approval. It does not reserve stock, does not change the client's debt and is not a sale until it is turned into an order. Drafts are available only if they are enabled in the [server settings](01-general.md#server-settings-that-affect-requests).

**Create a draft:** add `"draft": true` to the order. The order is saved with status `8`; the `status` field is ignored and may be omitted.

```json
{
    "method": "setOrder",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "order": [
            {
                "code_1C": "ORD000002",
                "draft": true,
                "dateCreate": "2025-06-15 10:00:00",
                "client": { "code_1C": "000000100" },
                "agent": { "code_1C": "000000003" },
                "priceType": { "code_1C": "000000001" },
                "warehouse": { "code_1C": "WH001" },
                "orderProducts": [
                    { "product": { "code_1C": "000000015" }, "quantity": 10, "price": 15000 }
                ]
            }
        ]
    }
}
```

**How drafts work:**

- **Stock and debt problems are not errors.** The draft is saved, and the problems are listed in `warnings` of the response. Each warning has `code` (e.g. `out of stock`, `not enough balance`), `message` and `details`.
- **`bonusProducts` are not saved** for a draft.
- **Update:** a repeated `setOrder` with the same identifier updates the draft, and it stays in status `8`. `draft: true` has no effect on an order that already exists.
- **A draft pending approval (status `9`) cannot be edited** with `setOrder`. The error is `Order is pending approval (STATUS 9): change it with setStatus`.
- **Change the status** only with [`setStatus`](#123-setstatus--change-order-status).
- **Read drafts** with [`getOrder`](04-get-orders.md#926-getorder--orders) and the filter `"status": [8, 9]`.

If drafts are disabled on the server, the order is rejected with the error `Draft orders are disabled for this distributor` (the message language depends on the `Accept-Language` header).

#### On a contragent server

> **Note — two entities on a contragent server:** the **client** is a salepoint (outlet) where sales actually happen; the **contragent** is the legal entity / payer that owns one or more salepoints and on which all money, balance and debt are tracked. [More about contragents](10-contragent.md)

On a **contragent server** the order is automatically linked to the contragent of the client (salepoint) specified in the `client` field. No new fields appear in the request; on an ordinary server the behavior does not change. [More about contragents](10-contragent.md)

---

### 12.2. `setDeletedOrder` — Cancel order

**Description:** Cancel order (set status 5 — Cancelled).

**Request:**
```json
{
    "method": "setDeletedOrder",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "deletedOrder": [
            {
                "code_1C": "ORD000001"
            }
        ]
    }
}
```

---

### 12.3. `setStatus` — Change order status

**Description:** Change status of one or more orders.

**Request:**
```json
{
    "method": "setStatus",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "order": [
            {
                "code_1C": "ORD000001",
                "status": 3,
                "dateShipment": "2025-06-16"
            }
        ]
    }
}
```

**Fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `code_1C` / `SD_id` | string | ✅ | Order identifier |
| `status` | int | ✅ | New status |
| `dateShipment` | string | ❌ | Shipment date (format: Y-m-d) |
| `comment` | string | ❌ | Reason for rejecting a draft. Used only for the `9` → `8` change |

**Response:** `completed`, `error`, `data.order` — an array with `CS_id`, `SD_id`, `code_1C` and the new `status` of each order. Errors are in `error.data.setStatus[]`.

#### Draft order statuses

For a [draft order](#draft-orders) (status `8` or `9`) the `status` field means the next step of the draft:

| Current status | `status` | Result |
|:---:|:---:|--------|
| 8 | 9 | The draft is submitted for approval. If the approval step is off on the server, it becomes an order at once (status `1`) |
| 8, 9 | 1 | The draft becomes a new order: stock and debt are checked, stock is reserved, the order date changes to today. Prices from the draft are kept |
| 9 | 8 | Approval is rejected. The reason is taken from `comment` |
| 8, 9 | 5 | The draft is cancelled |

- If a check fails (stock, debt, inactive product), the order is returned in `error.data.setStatus[]` and stays a draft.
- Any other status returns the error `Невозможно изменить статус заявки`, and the order does not change.
- Repeating a request for a status that has already been reached is not an error.

#### On a contragent server

> **Note — two entities on a contragent server:** the **client** is a salepoint (outlet) where sales actually happen; the **contragent** is the legal entity / payer that owns one or more salepoints and on which all money, balance and debt are tracked. [More about contragents](10-contragent.md)

On a **contragent server**, if the order does not yet have a contragent link, on a status change it is automatically linked to the contragent of the order's client (salepoint). No new fields appear in the request; on an ordinary server the behavior does not change. [More about contragents](10-contragent.md)

---

### 12.4. `setCode` — Set 1C code for documents

**Description:** Set the code for various documents (orders, returns, exchanges, etc.).

**Request:**
```json
{
    "method": "setCode",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "document": "Order",
        "documents": [
            {
                "SD_id": "d0_300",
                "code_1C": "ORD000001"
            }
        ]
    }
}
```

**Supported document types:**
- `Order` — Order
- `OrderDefect` — Client return
- `OrderReplace` — Exchange
- `Purchase` — Receipt (purchase)
- `PurchaseRefund` — Supplier return
- `Exchange` — Transfer between warehouses
- `VsExchange` — Exchange (Vansel)
- `Excretion` — Write-off
- Any other existing model with code_1C field

---

### 12.5. `setOrderDefect` — Create return

**Description:** Create a client return document (in the web UI called **"Shelf return"**). The document records return of goods from client to warehouse: client, agent, warehouse, price type and list of returned products with quantity and price.

**Request:**
```json
{
    "method": "setOrderDefect",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "orderDefect": [
            {
                "code_1C": "DEF000001",
                "status": 1,
                "dateCreate": "2025-06-15 10:00:00",
                "dateDefect": "2025-06-15",
                "comment": "Defect",
                "client": { "code_1C": "000000100" },
                "agent": { "code_1C": "000000003" },
                "expeditor": { "code_1C": "000000005" },
                "priceType": { "code_1C": "000000001" },
                "warehouse": { "code_1C": "WH001" },
                "defectProducts": [
                    {
                        "product": { "code_1C": "000000015" },
                        "quantity": 5,
                        "price": 15000.00
                    }
                ]
            }
        ]
    }
}
```

**Fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `code_1C` / `SD_id` | string | ✅ (one of) | Return document identifier |
| `status` | int | ✅ | Status (1–5) |
| `dateCreate` | string | ✅ | Creation date (`Y-m-d H:i:s`) |
| `dateDefect` | string | ✅ | Return date (Y-m-d) |
| `comment` | string | ❌ | Comment (return reason) |
| `client` | object | ✅ | Client. CS_id / SD_id / code_1C |
| `agent` | object | ✅ | Agent. CS_id / SD_id / code_1C. The agent must be active if this is required by the [server settings](01-general.md#server-settings-that-affect-requests); otherwise the error is `Agent is not active` |
| `expeditor` | object | ❌ | Expeditor. CS_id / SD_id / code_1C |
| `priceType` | object | ✅ | Price type. CS_id / SD_id / code_1C |
| `warehouse` | object | ✅ | Warehouse. CS_id / SD_id / code_1C |
| `defectProducts` | array | ✅ | List of returned products |

**Product fields in defectProducts:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `product` | object | ✅ | Product. CS_id / SD_id / code_1C |
| `quantity` | float | ✅ | Return quantity |
| `price` | float | ❌ | Price (if not set — from price list) |

#### On a contragent server

> **Note — two entities on a contragent server:** the **client** is a salepoint (outlet) where sales actually happen; the **contragent** is the legal entity / payer that owns one or more salepoints and on which all money, balance and debt are tracked. [More about contragents](10-contragent.md)

On a **contragent server** the return is automatically linked to the contragent of the client (salepoint) specified in the `client` field. No new fields appear in the request; on an ordinary server the behavior does not change. [More about contragents](10-contragent.md)

---

### 12.6. `syncOrder` — Order sync

**Description:** Assign 1C code and optionally change status for orders, returns and exchanges. Used after the document is processed in 1C: the integrator sends the document's `SD_id` from SalesDoc and the code assigned in 1C (`code_order` for order, `code_return` for return, `code_replace` for exchange). Optionally pass new `status` (1–5).

**Typical integrator scenario:**

1. **Get unsynchronized documents** — in `getOrder`, `getOrderDefect`, `getOrderReplace` use filter **`filter.include`**:
   - `"include": "sd"` — only documents created in SalesDoc (usually without 1C code yet). Use to select only orders/returns/exchanges to send to 1C and then "confirm" via `syncOrder`.
   - `"include": "1c"` — only documents that already have a 1C code (synchronized).
   - `"include": "all"` — all documents, no source filter.
2. Send selected documents to 1C, get assigned codes from 1C.
3. Call **`syncOrder`**, passing for each document `SD_id` and the corresponding codes (`code_order`, `code_return`, `code_replace`) and optionally `status`.
4. After a successful call the document is considered synchronized; with subsequent requests using `include: "1c"` it will be included in the result.

**Request:**
```json
{
    "method": "syncOrder",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": [
        {
            "SD_id": "d0_300",
            "code_order": "ORD000001",
            "status": 3
        },
        {
            "SD_id": "d0_301",
            "code_return": "RET000001",
            "code_replace": "REP000001",
            "status": 3
        }
    ]
}
```

**Fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `SD_id` | string | ✅ | Order ID in SalesDoc |
| `code_order` | string | ❌* | Order code in 1C |
| `code_return` | string | ❌* | Return code in 1C |
| `code_replace` | string | ❌ | Exchange code in 1C |
| `status` | int | ❌ | New status (1–5). If 0 or not sent — status is not changed |

> *At least one of `code_order`, `code_return`, `code_replace` must be specified (for exchange — both `code_return` and `code_replace`).

**Response:** Unlike other SET methods, returns an object with arrays `completed` (successfully processed items from `data`) and `failed` (items with error and `error` field). No pagination.

---

### 12.7. `setSubstatus` — Change order additional status

**Description:** Sets, changes or detaches the additional status of one or more orders. An additional status refines the main order status; the dictionary of additional statuses is returned by [`getSubstatus`](06-get-extra.md#950-getsubstatus--additional-statuses-dictionary). An order can have at most one additional status.

> ⚠️ **The main order status is never changed by this method.** The only rule: the new additional status must belong to the order's current main status (the `parent_status` field in the dictionary). The order's current additional status (or its absence) does not matter — any additional status of the order's current main status may be set.

> Re-sending the currently set value is idempotent: the record counts as `completed`, the order is not re-saved and no history row is created. Retries are safe.

**Request:**
```json
{
    "method": "setSubstatus",
    "auth": { "userId": "d0_1", "token": "..." },
    "filial": { "filial_id": "0001" },
    "data": {
        "order": [
            {
                "SD_id": "d0_15",
                "additionalStatus": 12
            }
        ]
    }
}
```

**Fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `CS_id` / `SD_id` / `code_1C` | string | ✅ (one of) | Order identifier (same resolution order as in `setStatus`) |
| `additionalStatus` | int | ✅ | ID of the new additional status (see [`getSubstatus`](06-get-extra.md#950-getsubstatus--additional-statuses-dictionary)). The value `0` detaches the additional status — always allowed |

> Maximum **250** records per request; exceeding the limit returns the standard limit error (code 407).

**Success response:**
```json
{
    "status": true,
    "result": {
        "completed": 1,
        "error": 0,
        "data": {
            "order": [
                {
                    "CS_id": "F1-d0_15",
                    "SD_id": "d0_15",
                    "code_1C": "ORD000001",
                    "status": 1,
                    "additionalStatus": {
                        "id": 12,
                        "name": "Ready for shipment"
                    }
                }
            ]
        }
    }
}
```

> In the response row, `status` is the order's current (unchanged) main status, and `additionalStatus` is the assigned additional status (`null` if the additional status was detached with `0`).

**Errors** (accumulated per record; standard SET response format with `completed` / `error` counters and a `data` block):

| Message | Reason |
|---------|--------|
| Order not found | No order matches the given `CS_id` / `SD_id` / `code_1C` |
| Additional status not found | A non-existent additional status ID was passed |
| `Доп. статус не доступен для статуса этой заявки` (additional status is not available for this order's status) | The additional status belongs to a different main status than the order's current one. The main order status is not modified |
| `Не удалось сохранить доп. статус` (failed to save the additional status) | The order could not be saved; the additional status is unchanged — the record can be re-sent |

> **Note:** if the main order status changes (e.g. via `setStatus`) and the current additional status does not belong to the new main status, the additional status is detached automatically; such a change is also recorded in [`getSubstatusLog`](06-get-extra.md#951-getsubstatuslog--additional-status-change-history) — as a row with `newAdditionalStatus: null`.

---

[← Back to contents](README.md) | [Next: Finance, Photo, Extra →](09-finance-photo-extra.md)

