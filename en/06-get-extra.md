# GET methods — Extra (9.32–9.56)

**Last updated:** 2026-12-25

[← Back to contents](README.md)

---

### 9.32. `getInventory` — Inventory

**Description:** Returns equipment inventory data at clients.

**Filters:**

| Filter | Description |
|--------|----------|
| `filter.period.date.from/to` | By inventory start date |

**Request:**
```json
{
    "method": "getInventory",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "period": {
                "date": {
                    "from": "2025-01-01",
                    "to": "2025-12-31"
                }
            }
        }
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "inventory": [
            {
                "SD_id": "d0_1",
                "code_1C": "INV001",
                "name": "Samsung refrigerator",
                "model": "RT35K5440S8",
                "serial_no": "SN123456",
                "inventory_no": "INV-001",
                "production_date": "2023-01-15",
                "from_date": "2025-03-01",
                "to_date": null,
                "state": "good",
                "comment": "In good condition",
                "type": {
                    "SD_id": "1",
                    "name": "Refrigerator",
                    "code_1C": "FRIDGE"
                },
                "agents": [
                    {
                        "SD_id": "d0_3",
                        "name": "Ivan Ivanov",
                        "code_1C": "000000003"
                    }
                ],
                "client": {
                    "SD_id": "d0_100",
                    "name": "Star Shop",
                    "code_1C": "000000100"
                },
                "city": {
                    "SD_id": "d0_1",
                    "name": "Chilanzar",
                    "code_1C": "000000001"
                }
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 25, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `SD_id` | string | Server ID |
| `code_1C` | string | 1C code |
| `name` | string | Equipment name |
| `model` | string | Model |
| `serial_no` | string | Serial number |
| `inventory_no` | string | Inventory number |
| `production_date` | string | Production date |
| `from_date` | string | Placement start date |
| `to_date` | string\|null | Placement end date |
| `state` | string | State (e.g. `good`) |
| `comment` | string | Comment |
| **type** | object | Equipment type |
| `type.SD_id` | string | Type server ID |
| `type.name` | string | Type name |
| `type.code_1C` | string | Type 1C code |
| **agents** | array | Agents |
| `agents[].SD_id` | string | Agent ID |
| `agents[].name` | string | Agent name |
| `agents[].code_1C` | string | Agent 1C code |
| **client** | object | Client |
| `client.SD_id` | string | Client ID |
| `client.name` | string | Client name |
| `client.code_1C` | string | Client 1C code |
| **city** | object | City |
| `city.SD_id` | string | City ID |
| `city.name` | string | City name |
| `city.code_1C` | string | City 1C code |

---

### 9.33. `getShipper` — Suppliers

**Description:** Returns the list of suppliers.

**Request:**
```json
{
    "method": "getShipper",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "shipper": [
            {
                "CS_id": "1",
                "SD_id": "1",
                "name": "Supplier LLC",
                "phone_number": "+998901112233",
                "address": "50 Navoi St",
                "active": true,
                "code_1C": "SHIP001"
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 5, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | Identifier |
| `SD_id` | string | Server ID |
| `name` | string | Supplier name |
| `phone_number` | string | Phone |
| `address` | string | Address |
| `active` | boolean | Active |
| `code_1C` | string | 1C code |

---

### 9.34. `getPaymentConfirmation` — Payment confirmation

**Description:** Returns the list of payments sent by expeditors for confirmation.

**Request:**
```json
{
    "method": "getPaymentConfirmation",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "paymentConfirmation": [
            {
                "CS_id": "F1-d0_60",
                "SD_id": "d0_60",
                "code_1C": null,
                "client": {
                    "CS_id": "F1-d0_100",
                    "SD_id": "d0_100",
                    "name": "Star Shop",
                    "code_1C": "000000100"
                },
                "order": {
                    "CS_id": "F1-d0_300",
                    "SD_id": "d0_300"
                },
                "payment_type": {
                    "CS_id": "d0_1",
                    "SD_id": "d0_1",
                    "code_1C": "000000001"
                },
                "amount": 5000000.00,
                "date": "2025-06-15 14:30:00",
                "comment": "Payment on delivery",
                "confirmed": true
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 15, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | External identifier (with prefix) |
| `SD_id` | string | Server ID |
| `code_1C` | string\|null | 1C code |
| **client** | object | Client |
| `client.CS_id` | string | Client identifier |
| `client.SD_id` | string | Client server ID |
| `client.name` | string | Client name |
| `client.code_1C` | string | Client 1C code |
| **order** | object | Order |
| `order.CS_id` | string | Order identifier |
| `order.SD_id` | string | Order server ID |
| **payment_type** | object | Payment type |
| `payment_type.CS_id` | string | Payment type identifier |
| `payment_type.SD_id` | string | Payment type server ID |
| `payment_type.code_1C` | string | Payment type 1C code |
| `amount` | float | Payment amount |
| `date` | string | Date and time |
| `comment` | string | Comment |
| `confirmed` | boolean | Confirmed: `true` — yes, `false` — no |

---

### 9.36. `getBonus` — Bonuses

**Description:** Returns the list of bonus programs.

**Request:**
```json
{
    "method": "getBonus",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "data": [
            {
                "CS_id": "d0_1",
                "SD_id": "d0_1",
                "name": "Buy 10 get 1",
                "active": "Y"
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 3, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | Identifier |
| `SD_id` | string | Server ID |
| `name` | string | Bonus program name |
| `active` | string | Active: `Y` — active, `N` — inactive |

---

### 9.37. `getPRCategory` — Photo report categories

**Description:** Returns photo report categories.

**Request:**
```json
{
    "method": "getPRCategory",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "prCategory": [
            {
                "CS_id": "1",
                "SD_id": "1",
                "name": "Product display",
                "active": "Y"
            },
            {
                "CS_id": "2",
                "SD_id": "2",
                "name": "Signboard",
                "active": "Y"
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 2, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | Identifier |
| `SD_id` | string | Server ID |
| `name` | string | Category name |
| `active` | string | Active: `Y` — active, `N` — inactive |

---

### 9.38. `getPhotoReport` — Photo reports

**Description:** Returns agent photo reports. By **default** (no date filter) it
returns reports **for today only**. To get reports for a specific period, pass
`params.filter.period.date` with **both** `from` and `to` — the result then
covers the inclusive date range `[from, to]`. For a single day, set `from == to`.

**Date filter parameters:**

| Parameter | Type | Format | Description |
|------|-----|--------|----------|
| `filter.period.date.from` | string | `YYYY-MM-DD` | Range start (inclusive). Required together with `to` to enable range mode. |
| `filter.period.date.to` | string | `YYYY-MM-DD` | Range end (inclusive). Required together with `from`. |

> If `from` or `to` is not a valid `YYYY-MM-DD` date, the request is rejected
> (see **Validation error** below). If the `date` filter is omitted, only today's
> reports are returned (backward-compatible behavior).

**Request (default — today only):**
```json
{
    "method": "getPhotoReport",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Request (date range):**
```json
{
    "method": "getPhotoReport",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "period": {
                "date": { "from": "2026-06-01", "to": "2026-06-26" }
            }
        }
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "photoReport": [
            {
                "CS_id": "F1-d0_200",
                "SD_id": "d0_200",
                "agent_id": "d0_3",
                "client_id": "d0_100",
                "cat_id": "1",
                "role": "4",
                "url": "https://example.com/upload/photoReport/photo1.jpg",
                "date": "2025-06-15 10:15:00"
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 50, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | External identifier (with prefix) |
| `SD_id` | string | Server ID |
| `agent_id` | string | Agent ID |
| `client_id` | string | Client ID |
| `cat_id` | string | Photo report category ID |
| `role` | string | Role (user type) |
| `url` | string | Photo URL |
| `date` | string | Photo report date and time |

**Validation error** (invalid `from`/`to`):
```json
{
    "status": false,
    "result": null,
    "error": {
        "code": 400,
        "message": "Invalid date format. Expected \"Y-m-d\" (e.g. 2026-06-26) for filter.period.date.from/to",
        "data": []
    }
}
```

---

### 9.39. `getFilials` — Filials

**Description:** Returns the list of active branches.

**Request:**
```json
{
    "method": "getFilials",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "filials": [
            {
                "name": "Tashkent",
                "domain": "tashkent.example.com",
                "prefix": "F1",
                "filial_id": "FIL001"
            },
            {
                "name": "Samarkand",
                "domain": "samarkand.example.com",
                "prefix": "F2",
                "filial_id": "FIL002"
            }
        ]
    }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `name` | string | Branch name |
| `domain` | string | Branch domain |
| `prefix` | string | Branch prefix (for CS_id) |
| `filial_id` | string | Branch ID |

---

### 9.40. `getStoreLog` — Store operations log

**Description:** Returns warehouse operations log for the specified period.

> ⚠️ **Limitations:**
> - Rate limit: 5 requests per 5 seconds
> - Method available **only** from 20:00 to 07:00
> - All identifiers — `SD_id` only

**Required parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `params.storeId` | string | Warehouse SD_id |
| `params.from` | string | Start date (ISO-8601) |
| `params.to` | string | End date (ISO-8601) |

**Additional filters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `params.documents` | array | Filter by document types: `Purchase`, `Order`, `OrderReplace`, `OrderDefect`, `BonusOrder`, `StoreCorrector`, `Exchange`, `Excretion` |
| `params.products` | array | Filter by product IDs |

**Request:**
```json
{
    "method": "getStoreLog",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "storeId": "d0_1",
        "from": "2025-06-01",
        "to": "2025-06-30",
        "documents": ["Purchase", "Order"]
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": [
        {
            "product_id": "d0_15",
            "document": "Purchase",
            "document_id": "d0_50",
            "date": "2025-06-15 09:00:00",
            "quantity": 100.0
        },
        {
            "product_id": "d0_15",
            "document": "Order",
            "document_id": "d0_300",
            "date": "2025-06-15 14:00:00",
            "quantity": -10.0
        }
    ]
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `product_id` | string | Product SD_id |
| `document` | string | Document type (`Purchase`, `Order`, `OrderReplace`, `OrderDefect`, `BonusOrder`, `StoreCorrector`, `Exchange`, `Excretion`) |
| `document_id` | string | Document SD_id |
| `date` | string | Operation date and time |
| `quantity` | float | Quantity: positive — receipt, negative — issue |

> **Note:** Positive quantity — receipt, negative — issue.

---

### 9.41. `getClientPending` — Client requests (pending)

**Description:** Returns client creation requests pending moderation.

**Request:**
```json
{
    "method": "getClientPending",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "limit": 50,
        "page": 1
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "clientPending": [
            {
                "CS_id": "F1-d0_500",
                "SD_id": "d0_500",
                "code_1C": null,
                "name": "New Shop",
                "firmName": "New LLC",
                "address": "15 Chilanzar St",
                "waymark": "Near the pharmacy",
                "tel": "+998901234567",
                "lon": 69.24,
                "lat": 41.30,
                "allowKredit": 0,
                "allowConsig": 0,
                "comment": "Request from agent",
                "photo": null,
                "active": null,
                "inn": "987654321",
                "contract": null,
                "source": null,
                "createdAt": "2025-06-15 11:00:00",
                "bankDetails": {
                    "bank": null,
                    "account": null,
                    "mfo": null
                },
                "category": {
                    "CS_id": "d0_1",
                    "SD_id": "d0_1",
                    "code_1C": "000000001"
                },
                "type": {
                    "CS_id": "1",
                    "SD_id": "1",
                    "code_1C": "TP001"
                },
                "channel": {
                    "CS_id": "1",
                    "SD_id": "1",
                    "code_1C": "CH001"
                },
                "city": {
                    "CS_id": "F1-d0_1",
                    "SD_id": "d0_1",
                    "code_1C": "000000001"
                },
                "createdBy": {
                    "CS_id": "F1-d0_3",
                    "SD_id": "d0_3",
                    "code_1C": "000000003",
                    "name": "Ivan Ivanov"
                }
            }
        ]
    },
    "pagination": { "limit": 50, "total": 5, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | External identifier (with prefix) |
| `SD_id` | string | Server ID |
| `code_1C` | string\|null | 1C code |
| `name` | string | Client name |
| `firmName` | string | Legal name |
| `address` | string | Address |
| `waymark` | string | Landmark |
| `tel` | string | Phone |
| `lon` | float | Longitude (GPS) |
| `lat` | float | Latitude (GPS) |
| `allowKredit` | integer | Always `0` for client requests |
| `allowConsig` | integer | Always `0` for client requests |
| `comment` | string | Comment |
| `photo` | string\|null | Photo |
| `active` | null | Always `null` for client requests |
| `inn` | string | INN |
| `contract` | string\|null | Contract number |
| `source` | string\|null | Where the request comes from: `null` — created in SalesDoc (web or mobile app), otherwise the `source` value sent in [`setClientPending`](09-finance-photo-extra.md#155-setclientpending--createupdate-client-request) (`v2` by default) |
| `createdAt` | string | Request creation date |
| **bankDetails** | object | Bank details |
| **category** | object | Client category (`CS_id`, `SD_id`, `code_1C`) |
| **type** | object | Client type (`CS_id`, `SD_id`, `code_1C`) |
| **channel** | object | Sales channel (`CS_id`, `SD_id`, `code_1C`) |
| **city** | object | City (`CS_id`, `SD_id`, `code_1C`) |
| **createdBy** | object | Request creator |
| `createdBy.CS_id` | string | Creator identifier |
| `createdBy.SD_id` | string | Creator server ID |
| `createdBy.code_1C` | string | 1C code |
| `createdBy.name` | string | Creator name |

---

### 9.42. `getCorrection` — Store corrections

**Description:** Returns the list of warehouse stock corrections.

**Filters:**

| Filter | Description |
|--------|----------|
| `filter.period.date.from/to` | By correction date |
| `filter.store` | By warehouse (`CS_id` / `SD_id` / `code_1C`) |

**Filter examples:**

**Filter by correction date:**
```json
{
    "method": "getCorrection",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "period": {
                "date": {
                    "from": "2025-06-01",
                    "to": "2025-06-30"
                }
            }
        }
    }
}
```

**Filter by warehouse (`filter.store`):**
```json
{
    "method": "getCorrection",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "store": { "code_1C": "WH001" }
        }
    }
}
```

> Alternatives for `filter.store`: you can use **CS_id** (e.g. `"F1-d0_1"`) or **SD_id** (e.g. `"d0_1"`) instead of code_1C.

**Combining filters:**
```json
{
    "method": "getCorrection",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "store": { "SD_id": "d0_1" },
            "period": {
                "date": {
                    "from": "2025-06-01",
                    "to": "2025-06-30"
                }
            }
        }
    }
}
```

> Alternatives for `filter.store`: you can use **CS_id** (e.g. `"F1-d0_1"`) or **code_1C** (e.g. `"WH001"`) instead of SD_id.

**Response:**
```json
{
    "status": true,
    "result": {
        "correction": [
            {
                "CS_id": "F1-d0_70",
                "SD_id": "d0_70",
                "code_1C": "COR000001",
                "date": "2025-06-15 08:00:00",
                "comment": "Recalculation",
                "type": "correction",
                "store": {
                    "CS_id": "F1-d0_1",
                    "SD_id": "d0_1",
                    "code_1C": "WH001",
                    "name": "Main warehouse"
                },
                "items": [
                    {
                        "CS_id": "d0_15",
                        "SD_id": "d0_15",
                        "code_1C": "000000015",
                        "product_name": "Coca-Cola 1.5L",
                        "quantity": 5.0,
                        "price": 15000.00
                    }
                ]
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 10, "page": 1 }
}
```

**Correction types:**

| Type | Description |
|------|-------------|
| `correction` | Correction |
| `inventory` | Inventory |

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | External identifier (with prefix) |
| `SD_id` | string | Server ID |
| `code_1C` | string | 1C code |
| `date` | string | Correction date and time |
| `comment` | string | Comment |
| `type` | string | Type: `correction` or `inventory` |
| **store** | object | Warehouse |
| `store.CS_id` | string | Warehouse identifier |
| `store.SD_id` | string | Warehouse server ID |
| `store.code_1C` | string | Warehouse 1C code |
| `store.name` | string | Warehouse name |
| **items** | array | Products array |
| `items[].CS_id` | string | Product identifier |
| `items[].SD_id` | string | Product server ID |
| `items[].code_1C` | string | Product 1C code |
| `items[].product_name` | string | Product name |
| `items[].quantity` | float | Quantity |
| `items[].price` | float | Price |

---

### 9.43. `getPurchase` — Purchases

**Description:** Returns the list of purchase documents.

**Filters:**

| Filter | Description |
|--------|----------|
| `filter.period.date.from/to` | By purchase date |
| `filter.period.dateUpdate.from/to` | By update date |
| `filter.store` | By warehouse (`CS_id` / `SD_id` / `code_1C`) |

**Filter examples:**

**Filter by purchase date:**
```json
{
    "method": "getPurchase",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "period": {
                "date": {
                    "from": "2025-06-01",
                    "to": "2025-06-30"
                }
            }
        }
    }
}
```

**Filter by update date (`filter.period.dateUpdate`):**
```json
{
    "method": "getPurchase",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "period": {
                "dateUpdate": {
                    "from": "2025-06-01",
                    "to": "2025-06-30"
                }
            }
        }
    }
}
```

**Filter by warehouse (`filter.store`):**
```json
{
    "method": "getPurchase",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "store": { "code_1C": "WH001" }
        }
    }
}
```

> Alternatives for `filter.store`: you can use **CS_id** (e.g. `"F1-d0_1"`) or **SD_id** (e.g. `"d0_1"`) instead of code_1C.

**Combining all filters:**
```json
{
    "method": "getPurchase",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "store": { "SD_id": "d0_1" },
            "period": {
                "date": {
                    "from": "2025-06-01",
                    "to": "2025-06-30"
                }
            }
        }
    }
}
```

> Alternatives for `filter.store`: you can use **CS_id** (e.g. `"F1-d0_1"`) or **code_1C** (e.g. `"WH001"`) instead of SD_id.

**Response:**
```json
{
    "status": true,
    "result": {
        "warehouse": [
            {
                "CS_id": "F1-d0_1",
                "SD_id": "d0_1",
                "code_1C": "WH001",
                "name": "Main warehouse",
                "date": "2025-06-15 09:00:00",
                "updated": "2025-06-15 09:00:00",
                "purchase_id": "F1-d0_50",
                "priceType": {
                    "CS_id": "d0_1",
                    "SD_id": "d0_1",
                    "code_1C": "000000001"
                },
                "shipper": {
                    "CS_id": "F1-1",
                    "SD_id": "1",
                    "name": "Supplier LLC",
                    "code_1C": "SHIP001"
                },
                "detail": [
                    {
                        "CS_id": "d0_15",
                        "SD_id": "d0_15",
                        "code_1C": "000000015",
                        "name": "Coca-Cola 1.5L",
                        "quantity": 100.0,
                        "price": 12000.00,
                        "amount": 1200000.00
                    }
                ]
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 20, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | Warehouse external identifier (with prefix) |
| `SD_id` | string | Warehouse server ID |
| `code_1C` | string | Warehouse 1C code |
| `name` | string | Warehouse name |
| `date` | string | Purchase date |
| `updated` | string | Last update date |
| `purchase_id` | string | Purchase document ID |
| **priceType** | object | Price type |
| `priceType.CS_id` | string | Price type identifier |
| `priceType.SD_id` | string | Price type server ID |
| `priceType.code_1C` | string | Price type 1C code |
| **shipper** | object | Supplier |
| `shipper.CS_id` | string | Supplier identifier |
| `shipper.SD_id` | string | Supplier server ID |
| `shipper.name` | string | Supplier name |
| `shipper.code_1C` | string | Supplier 1C code |
| **detail** | array | Products array |
| `detail[].CS_id` | string | Product identifier |
| `detail[].SD_id` | string | Product server ID |
| `detail[].code_1C` | string | Product 1C code |
| `detail[].name` | string | Product name |
| `detail[].quantity` | float | Quantity |
| `detail[].price` | float | Price per unit |
| `detail[].amount` | float | Line total |

---

### 9.44. `getMovement` — Movements

**Description:** Returns the list of transfer documents between warehouses.

**Filters:**

| Filter | Description |
|--------|----------|
| `filter.period.date.from/to` | By transfer date |
| `filter.include` | `sd`, `1c`, `all` — by source |
| `filter.type` | Transfer type (see table below) |

**Transfer types (`filter.type`):**

| Value | Code | Description |
|-------|------|-------------|
| *(not set)* | 1 | Regular transfer between warehouses (default) |
| `vansel` | 2 | Van-sel type transfer |

> If `filter.type` is not set — only regular transfers are returned. To get van-sel transfers, set `"type": "vansel"`.

**Filter examples:**

**Filter by date and source:**
```json
{
    "method": "getMovement",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "include": "all",
            "period": {
                "date": {
                    "from": "2025-06-01",
                    "to": "2025-06-30"
                }
            }
        }
    }
}
```

**Filter by source (`filter.include`):**
```json
{
    "method": "getMovement",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "include": "1c"
        }
    }
}
```
> Values: `sd` — from SalesDoc only, `1c` — from 1C only, `all` — all records.

**Filter by transfer type (`filter.type`):**
```json
{
    "method": "getMovement",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "type": "vansel"
        }
    }
}
```
> `vansel` — returns only van-sel type transfers. If not set — regular transfers are returned.

**Combining all filters:**
```json
{
    "method": "getMovement",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "include": "all",
            "type": "vansel",
            "period": {
                "date": {
                    "from": "2025-06-01",
                    "to": "2025-06-30"
                }
            }
        }
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "movement": [
            {
                "CS_id": "F1-d0_80",
                "SD_id": "d0_80",
                "code_1C": "MOV000001",
                "date": "2025-06-15 07:00:00",
                "from_store": {
                    "CS_id": "F1-d0_1",
                    "SD_id": "d0_1",
                    "name": "Main warehouse",
                    "code_1C": "WH001"
                },
                "to_store": {
                    "CS_id": "F1-d0_2",
                    "SD_id": "d0_2",
                    "name": "Agent warehouse",
                    "code_1C": "WH002"
                },
                "detail": [
                    {
                        "CS_id": "d0_15",
                        "SD_id": "d0_15",
                        "code_1C": "000000015",
                        "quantity": 50.0
                    }
                ]
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 15, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | External identifier (with prefix) |
| `SD_id` | string | Server ID |
| `code_1C` | string | 1C code |
| `date` | string | Transfer date and time |
| **from_store** | object | Source warehouse |
| `from_store.CS_id` | string | Warehouse identifier |
| `from_store.SD_id` | string | Warehouse server ID |
| `from_store.name` | string | Warehouse name |
| `from_store.code_1C` | string | Warehouse 1C code |
| **to_store** | object | Destination warehouse |
| `to_store.CS_id` | string | Warehouse identifier |
| `to_store.SD_id` | string | Warehouse server ID |
| `to_store.name` | string | Warehouse name |
| `to_store.code_1C` | string | Warehouse 1C code |
| **detail** | array | Products array |
| `detail[].CS_id` | string | Product identifier |
| `detail[].SD_id` | string | Product server ID |
| `detail[].code_1C` | string | Product 1C code |
| `detail[].quantity` | float | Quantity |

---

### 9.45. `getVsExchange` — Warehouse exchanges

**Description:** Returns the list of product exchange documents (Van-sel exchange).

**Filters:**

| Filter | Description |
|--------|----------|
| `filter.period.date.from/to` | By exchange date |
| `filter.include` | `sd`, `1c`, `all` — by source |

**Request:**
```json
{
    "method": "getVsExchange",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "filter": {
            "include": "all",
            "period": {
                "date": {
                    "from": "2025-06-01",
                    "to": "2025-06-30"
                }
            }
        }
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "vsExchange": [
            {
                "CS_id": "F1-d0_90",
                "SD_id": "d0_90",
                "code_1C": "VSE000001",
                "total_count": 20.0,
                "total_summa": 300000.00,
                "comment": "Product exchange",
                "date": "2025-06-15 08:00:00",
                "date_load": "2025-06-15",
                "from_store": {
                    "CS_id": "F1-d0_1",
                    "SD_id": "d0_1",
                    "code_1C": "WH001"
                },
                "to_store": {
                    "CS_id": "F1-d0_2",
                    "SD_id": "d0_2",
                    "code_1C": "WH002"
                },
                "agent": {
                    "CS_id": "F1-d0_3",
                    "SD_id": "d0_3",
                    "code_1C": "000000003"
                },
                "price_type": {
                    "CS_id": "F1-d0_1",
                    "SD_id": "d0_1",
                    "code_1C": "000000001"
                },
                "detail": [
                    {
                        "CS_id": "d0_15",
                        "SD_id": "d0_15",
                        "code_1C": "000000015",
                        "quantity": 20.0,
                        "price": 15000.00,
                        "summa": 300000.00
                    }
                ]
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 5, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | External identifier (with prefix) |
| `SD_id` | string | Server ID |
| `code_1C` | string | 1C code |
| `total_count` | float | Total product count |
| `total_summa` | float | Total amount |
| `comment` | string | Comment |
| `date` | string | Exchange date and time |
| `date_load` | string | Document date |
| **from_store** | object | Source warehouse |
| `from_store.CS_id` | string | Warehouse identifier |
| `from_store.SD_id` | string | Warehouse server ID |
| `from_store.code_1C` | string | Warehouse 1C code |
| **to_store** | object | Destination warehouse |
| `to_store.CS_id` | string | Warehouse identifier |
| `to_store.SD_id` | string | Warehouse server ID |
| `to_store.code_1C` | string | Warehouse 1C code |
| **agent** | object | Agent |
| `agent.CS_id` | string | Agent identifier |
| `agent.SD_id` | string | Agent server ID |
| `agent.code_1C` | string | Agent 1C code |
| **price_type** | object | Price type |
| `price_type.CS_id` | string | Price type identifier |
| `price_type.SD_id` | string | Price type server ID |
| `price_type.code_1C` | string | Price type 1C code |
| **detail** | array | Products array |
| `detail[].CS_id` | string | Product identifier |
| `detail[].SD_id` | string | Product server ID |
| `detail[].code_1C` | string | Product 1C code |
| `detail[].quantity` | float | Quantity |
| `detail[].price` | float | Price per unit |
| `detail[].summa` | float | Line amount |

---

### 9.46. `getMovementBetweenFilial` — Movements between filials

**Description:** Returns product transfers between branches.

> ⚠️ For this method `filial_id` is **required** in the request.

**Filters:**

| Filter | Description |
|--------|----------|
| `filter.period.date.from/to` | By transfer date |

**Request:**
```json
{
    "method": "getMovementBetweenFilial",
    "auth": { "userId": "d0_1", "token": "..." },
    "filial": { "filial_id": "FIL001" },
    "params": {
        "filter": {
            "period": {
                "date": {
                    "from": "2025-06-01",
                    "to": "2025-06-30"
                }
            }
        }
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "movement": [
            {
                "CS_id": "F1-d0_95",
                "SD_id": "d0_95",
                "code_1C": "MBF000001",
                "date": "2025-06-15 07:00:00",
                "count": 30,
                "amount": 450000.00,
                "comment": "Transfer to Samarkand",
                "from_store": {
                    "CS_id": "F1-d0_1",
                    "SD_id": "d0_1",
                    "name": "Main warehouse",
                    "code_1C": "WH001"
                },
                "to_filial": {
                    "CS_id": "2",
                    "SD_id": "2",
                    "name": "Samarkand",
                    "domain": "samarkand.example.com"
                },
                "to_store": {
                    "CS_id": "F2-d0_1",
                    "SD_id": "d0_1",
                    "name": "Samarkand warehouse",
                    "code_1C": "WH001-S"
                },
                "shipper": {
                    "CS_id": "1",
                    "SD_id": "1",
                    "name": "Supplier LLC",
                    "code_1C": "SHIP001"
                },
                "priceType": {
                    "CS_id": "d0_1",
                    "SD_id": "d0_1",
                    "name": "Retail",
                    "code_1C": "000000001"
                },
                "detail": [
                    {
                        "CS_id": "d0_15",
                        "SD_id": "d0_15",
                        "code_1C": "000000015",
                        "quantity": 30.0,
                        "price": 15000.00
                    }
                ]
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 3, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | External identifier (with prefix) |
| `SD_id` | string | Server ID |
| `code_1C` | string | 1C code |
| `date` | string | Transfer date and time |
| `count` | integer | Product count |
| `amount` | float | Total amount |
| `comment` | string | Comment |
| **from_store** | object | Source warehouse |
| `from_store.CS_id` | string | Warehouse identifier |
| `from_store.SD_id` | string | Warehouse server ID |
| `from_store.name` | string | Warehouse name |
| `from_store.code_1C` | string | Warehouse 1C code |
| **to_filial** | object | Destination branch |
| `to_filial.CS_id` | string | Branch identifier |
| `to_filial.SD_id` | string | Branch server ID |
| `to_filial.name` | string | Branch name |
| `to_filial.domain` | string | Branch domain |
| **to_store** | object | Destination warehouse in target branch |
| `to_store.CS_id` | string | Warehouse identifier |
| `to_store.SD_id` | string | Warehouse server ID |
| `to_store.name` | string | Warehouse name |
| `to_store.code_1C` | string | Warehouse 1C code |
| **shipper** | object | Supplier |
| `shipper.CS_id` | string | Supplier identifier |
| `shipper.SD_id` | string | Supplier server ID |
| `shipper.name` | string | Supplier name |
| `shipper.code_1C` | string | Supplier 1C code |
| **priceType** | object | Price type |
| `priceType.CS_id` | string | Price type identifier |
| `priceType.SD_id` | string | Price type server ID |
| `priceType.name` | string | Price type name |
| `priceType.code_1C` | string | Price type 1C code |
| **detail** | array | Products array |
| `detail[].CS_id` | string | Product identifier |
| `detail[].SD_id` | string | Product server ID |
| `detail[].code_1C` | string | Product 1C code |
| `detail[].quantity` | float | Quantity |
| `detail[].price` | float | Price per unit |

---

### 9.47. `getTag` — Tags

**Description:** Returns the list of tags.

**Request:**
```json
{
    "method": "getTag",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "data": [
            {
                "id": 1,
                "name": "Wholesale",
                "type": 2,
                "type_name": "Клиент",
                "active": "Y"
            },
            {
                "id": 2,
                "name": "Retail",
                "type": 1,
                "type_name": "Заказ",
                "active": "N"
            }
        ]
    }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `id` | integer | Tag identifier |
| `name` | string | Tag name |
| `type` | integer | What the tag applies to: `0` — global, `1` — order, `2` — client |
| `type_name` | string | Type name in Russian: `Глобальный`, `Заказ`, `Клиент` |
| `active` | string | Activity flag: `Y` — active, `N` — inactive |

---

### 9.48. `getMovementFilialStatus` — Inter-filial movement statuses

**Description:** Returns the list of inter-filial movements with their current status. Unlike `getMovementBetweenFilial` (which returns the movement contents), this method returns the status of the movement between the sender filial and the receiver filial.

> ⚠️ `filial_id` is **required** in the request for this method. If it is not provided, a `400` error is returned with the message `Для этого метода требуется filial_id` (the API returns this message literally, in Russian).

**Filters:**

| Filter | Description |
|--------|----------|
| `filter.period.date.from/to` | By movement date (format `Y-m-d`) |

**Limits:** `limit` and `page` are supported (paginated output).

**Request:**
```json
{
    "method": "getMovementFilialStatus",
    "auth": { "userId": "d0_1", "token": "..." },
    "filial": { "filial_id": "FIL001" },
    "params": {
        "limit": 50,
        "filter": {
            "period": {
                "date": {
                    "from": "2025-06-01",
                    "to": "2025-06-30"
                }
            }
        }
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "movement": [
            {
                "CS_id": "F1-d0_95",
                "SD_id": "d0_95",
                "code_1C": "MBF000001",
                "from_filial": {
                    "id": 1,
                    "name": "Tashkent",
                    "filial_id": "FIL001"
                },
                "to_filial": {
                    "id": 2,
                    "name": "Samarkand",
                    "filial_id": "FIL002"
                },
                "status": "approved",
                "comment": "Transfer to Samarkand"
            }
        ]
    },
    "pagination": { "limit": 50, "total": 12, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | Movement external identifier (with prefix) |
| `SD_id` | string | Movement server ID |
| `code_1C` | string | Movement 1C code |
| **from_filial** | object | Sender filial |
| `from_filial.id` | integer | Filial ID |
| `from_filial.name` | string | Filial name |
| `from_filial.filial_id` | string | Filial code |
| **to_filial** | object | Receiver filial |
| `to_filial.id` | integer | Filial ID |
| `to_filial.name` | string | Filial name |
| `to_filial.filial_id` | string | Filial code |
| `status` | string | Movement status (see table below) |
| `comment` | string | Comment |

**Movement statuses (`status`):**

| Value | Description |
|----------|----------|
| `draft` | Draft |
| `pending` | Sent, awaiting confirmation |
| `approved` | Confirmed (a purchase is created on the receiver side) |
| `rejected` | Rejected |
| `cancel` | Cancelled |

**Errors:**

The API returns these error messages literally (in Russian):

| Error | Code | Reason |
|--------|-----|---------|
| `Для этого метода требуется filial_id` | 400 | `filial.filial_id` not specified in the request |
| `Дата начала должна быть меньше даты конца` | 400 | `from` is greater than `to` |
| `` Дата должна быть в формате `Y-m-d` `` | 400 | Invalid date format in the period filter |

---

### 9.49. `getAgentLastTime` — Agent last coordinates

**Description:** Returns the time of the last GPS record for each agent. For each agent the response contains the time of their latest GPS log entry (`LAST_TIME`) and one of the agent's coordinates from the log (only records with positive `LAT` and `LON` are taken into account; the coordinate may not correspond to the very latest entry).

**Request:**
```json
{
    "method": "getAgentLastTime",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "data": [
            {
                "AGENT_ID": "d0_3",
                "LAT": "41.2995",
                "LON": "69.2401",
                "LAST_TIME": "2025-06-15 14:30:00"
            }
        ]
    }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `AGENT_ID` | string | Agent identifier |
| `LAT` | string | Latitude of the agent's coordinate |
| `LON` | string | Longitude of the agent's coordinate |
| `LAST_TIME` | string | Date and time of the agent's latest GPS record |

> **Note:** The method returns data "as is" from the database, so numeric fields (`LAT`, `LON`) may arrive as strings — cast them to the needed type on the integrator side. Field names are returned in upper case unchanged.

---

### 9.50. `getSubstatus` — Additional statuses dictionary

**Description:** Returns the dictionary of order additional statuses. An additional status refines the main order status: each additional status belongs to exactly one main status (1–5). An order can have at most one additional status; changing the additional status never changes the main order status. No pagination — the whole dictionary is returned.

**Request:**
```json
{
    "method": "getSubstatus",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "substatus": [
            {
                "id": 11,
                "name": "In processing",
                "parent_status": 1
            },
            {
                "id": 12,
                "name": "Ready for shipment",
                "parent_status": 1
            }
        ]
    }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `id` | integer | Additional status identifier |
| `name` | string | Additional status name |
| `parent_status` | integer | Main order status the additional status belongs to (1 — new, 2 — sent, 3 — delivered, 4 — returned, 5 — cancelled) |

> **How to determine which values are available for a specific order:**
> 1. Take the order's main status (`status`) and its current `additionalStatus` field from [`getOrder`](04-get-orders.md#926-getorder--orders).
> 2. Any additional status whose `parent_status` matches the order's main status may be set — regardless of which additional status the order currently has (or whether it has one at all).
> 3. The value `0` ("detach the additional status", leave the order without one) is always available.
> 4. Re-sending the currently set value is an idempotent operation: [`setSubstatus`](08-set-warehouse-orders.md#127-setsubstatus--change-order-additional-status) returns success without changing the order.

> **Note:** an order's additional status is set or detached with [`setSubstatus`](08-set-warehouse-orders.md#127-setsubstatus--change-order-additional-status); the change history is available via [`getSubstatusLog`](#951-getsubstatuslog--additional-status-change-history); in the [`getOrder`](04-get-orders.md#926-getorder--orders) response the additional status is returned in the `additionalStatus` field.

---

### 9.51. `getSubstatusLog` — Additional status change history

**Description:** Returns the history of order additional status changes. Standard pagination is supported. Both filters are optional and can be combined; without filters the whole history is returned.

**Filters:**

| Filter | Description |
|--------|-------------|
| `filter.order` | By specific order (`CS_id` / `SD_id` / `code_1C`) |
| `filter.period.dateUpdate.from/to` | By change date |

**Request:**
```json
{
    "method": "getSubstatusLog",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "limit": 100,
        "page": 1,
        "filter": {
            "order": { "SD_id": "d0_15" },
            "period": {
                "dateUpdate": {
                    "from": "2026-08-01",
                    "to": "2026-08-26"
                }
            }
        }
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "substatusLog": [
            {
                "order": {
                    "CS_id": "F1-d0_15",
                    "SD_id": "d0_15",
                    "code_1C": "ORD000001"
                },
                "oldAdditionalStatus": {
                    "id": 11,
                    "name": "In processing"
                },
                "newAdditionalStatus": null,
                "date": "2026-08-26 10:12:33",
                "user": {
                    "SD_id": "user_1",
                    "login": "integrator",
                    "name": "1C Integrator"
                }
            }
        ]
    },
    "pagination": { "limit": 100, "total": 25, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| **order** | object | Order whose additional status changed |
| `order.CS_id` | string | Order external identifier |
| `order.SD_id` | string | Order internal identifier in SalesDoc |
| `order.code_1C` | string | Order 1C code |
| `oldAdditionalStatus` | object\|null | Additional status before the change (`{id, name}`); `null` if no additional status was set |
| `newAdditionalStatus` | object\|null | Additional status after the change (`{id, name}`); `null` if the additional status was detached |
| `date` | string | Change date and time (`YYYY-MM-DD HH:MM:SS`) |
| `user` | object\|null | User who made the change (`SD_id`, `login`, `name`); `null` if unknown |

> **Note:** if the main order status changes and the current additional status does not belong to the new main status, the additional status is detached automatically. Such a change also appears in the history — as a row with `newAdditionalStatus: null`.

---

### 9.52. `getClientClass` — Client classes

**Description:** Returns the list of client classes, sorted by `sort`, then by `name`. The class of a specific client is returned by [`getClient`](02-get-references.md#910-getclient--clients) in the `clientClass` field.

**Filters:**

| Filter | Values | Description |
|--------|--------|-------------|
| `filter.clientClass.CS_id` / `SD_id` / `code_1C` | string or array of strings | Specific classes. If several identifiers are sent, only the first is used, in the order `CS_id`, `SD_id`, `code_1C` |
| `filter.clientClass.active` | `Y`, `N` | By activity |

**Request:**
```json
{
    "method": "getClientClass",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "limit": 100,
        "page": 1,
        "filter": {
            "clientClass": { "active": "Y" }
        }
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "clientClass": [
            {
                "CS_id": "1",
                "SD_id": "1",
                "code_1C": "CLS001",
                "name": "Class A",
                "description": null,
                "active": "Y",
                "sort": 100
            }
        ]
    },
    "pagination": { "limit": 100, "total": 3, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | Identifier (without filial prefix, equal to `SD_id`) |
| `SD_id` | string | Server ID |
| `code_1C` | string\|null | 1C code |
| `name` | string | Client class name |
| `description` | null | Reserved, always `null` |
| `active` | string | Active: `Y` — active, `N` — inactive |
| `sort` | integer | Sort order |

---

### 9.53. `getCashboxDisplacement` — Transfers between cashboxes

**Description:** Returns money transfers between cashboxes, including transfers with currency conversion.

**Filters:**

| Filter | Description |
|--------|-------------|
| `filter.date.from` | Period start, `YYYY-MM-DD` (inclusive, from `00:00:00`) |
| `filter.date.to` | Period end, `YYYY-MM-DD` (inclusive, until `23:59:59`) |
| `filter.dateType` | Date used for the period: `date` — transfer date (default), `created_at` — record creation date |

> Either bound may be omitted. Without `from` and `to` all transfers are returned page by page, and `dateType` is ignored.

**Request:**
```json
{
    "method": "getCashboxDisplacement",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "limit": 50,
        "page": 1,
        "filter": {
            "dateType": "created_at",
            "date": { "from": "2025-06-01", "to": "2025-06-30" }
        }
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "cashboxDisplacement": [
            {
                "CS_id": "F1-44",
                "SD_id": "44",
                "code_1C": null,
                "summaFrom": 1265800,
                "summaTo": 100,
                "exchangeRate": 12658,
                "status": "active",
                "comment": "Cash collection",
                "date": "2025-06-15 00:00:00",
                "created_at": "2025-06-15 09:10:00",
                "cashboxFrom": {
                    "CS_id": "F1-1",
                    "SD_id": "1",
                    "name": "Main cashbox",
                    "code_1C": null
                },
                "cashboxTo": {
                    "CS_id": "F1-2",
                    "SD_id": "2",
                    "name": "Currency cashbox",
                    "code_1C": null
                },
                "currencyFrom": {
                    "CS_id": "F1-d0_1",
                    "SD_id": "d0_1",
                    "code_1C": "000000001"
                },
                "currencyTo": {
                    "CS_id": "F1-d0_2",
                    "SD_id": "d0_2",
                    "code_1C": "000000002"
                }
            }
        ]
    },
    "pagination": { "limit": 50, "total": 5, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `CS_id` | string | External identifier (with branch prefix) |
| `SD_id` | string | Server ID |
| `code_1C` | null | Always `null`: transfers have no 1C code |
| `summaFrom` | float | Amount taken from the source cashbox, in `currencyFrom` |
| `summaTo` | float | Amount received by the target cashbox, in `currencyTo` |
| `exchangeRate` | float | Exchange rate of the transfer |
| `status` | string | `active` — valid, `cancelled` — cancelled in SalesDoc |
| `comment` | string\|null | Comment |
| `date` | string | Transfer date |
| `created_at` | string | Record creation date and time |
| **cashboxFrom** / **cashboxTo** | object | Source / target cashbox (`CS_id`, `SD_id`, `name`; `code_1C` is always `null`) |
| **currencyFrom** / **currencyTo** | object | Payment type of the source / target amount (`CS_id`, `SD_id`, `code_1C`) |

> **Cancelled transfers** stay in the response with `status: "cancelled"`. Reverse them in your system.

> **Avoid double counting.** Each active transfer also creates two records in [`getConsumption`](05-get-finance.md#930-getconsumption--expense--income): an expense and an income. They have `category_parent.code_1C` = `sc4cd` and `category_child.code_1C` = `sc4cd0` (expense) or `sc4cd1` (income). If you load both methods, skip these records in one of them. When a transfer is cancelled, both records are deleted from `getConsumption`.

**Validation errors:**

| `error.message` | Cause |
|-----------------|-------|
| `Invalid date format` | `filter.date.from` or `filter.date.to` is not a valid date |
| `Invalid date type` | `filter.dateType` is not `date` or `created_at` |

---

### 9.54. `getAudioSettings` — Visit audio recording settings

**Description:** Returns the audio recording mode for visits: the company-wide mode and the effective mode of every active agent. To change the mode, use [`setAudioSettings`](09-finance-photo-extra.md#156-setaudiosettings--change-visit-audio-recording-settings).

**Recording modes:**

| Mode | Description |
|------|-------------|
| `off` | Recording is off (default) |
| `optional` | Recording is on, not mandatory |
| `required` | Recording is on and mandatory |

**Request:**
```json
{
    "method": "getAudioSettings",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "audioSettings": {
            "company": { "mode": "optional" },
            "agent": [
                {
                    "CS_id": "F1-d0_3",
                    "SD_id": "d0_3",
                    "code_1C": "000000003",
                    "mode": "required",
                    "source": "agent"
                },
                {
                    "CS_id": "F1-d0_4",
                    "SD_id": "d0_4",
                    "code_1C": "000000004",
                    "mode": "optional",
                    "source": "company"
                }
            ]
        }
    },
    "pagination": { "limit": 1000, "total": null, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `company.mode` | string | Company-wide mode |
| **agent** | array | All active agents |
| `agent[].CS_id` | string | Agent external identifier (with prefix) |
| `agent[].SD_id` | string | Agent server ID |
| `agent[].code_1C` | string\|null | Agent 1C code |
| `agent[].mode` | string | Mode that applies to the agent |
| `agent[].source` | string | Where the mode comes from: `agent` — the agent's own setting, `company` — the company-wide mode |

> The method always returns all active agents. `params.limit` and `params.page` have no effect; ignore the `pagination` block.

---

### 9.55. `getAudioRecords` — Visit audio recordings

**Description:** Returns the list of visit audio recordings (metadata only), newest first. To get the audio itself, use [`getAudioFile`](#956-getaudiofile--link-to-an-audio-recording).

> **Important:** filters are passed in `data`, not in `params.filter`.

**Filters (`data`), all optional:**

| Filter | Type | Description |
|--------|------|-------------|
| `date_from` | string | Recorded from this date (`YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS`) |
| `date_to` | string | Recorded up to this date. A date without time includes the whole day |
| `agent_id` | string | Agent `SD_id` |
| `client_id` | string | Client `SD_id` |
| `visit_id` | string | Visit identifier from the mobile app (`visit_id` in the response) |
| `recording_id` | string | Recording identifier |
| `has_file` | bool | `true` — audio is available, `false` — audio has been deleted |
| `duration_from` | int | Minimum duration, milliseconds |
| `duration_to` | int | Maximum duration, milliseconds |

> The period applies to the recording start time, not the upload time. A value that is not a valid date is ignored without an error.

**Pagination:** standard, `params.limit` and `params.page`.

**Request:**
```json
{
    "method": "getAudioRecords",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": { "limit": 50, "page": 1 },
    "data": {
        "date_from": "2026-11-01",
        "date_to": "2026-11-30",
        "agent_id": "d0_3",
        "has_file": true
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "audioRecord": [
            {
                "recording_id": "rec-00001",
                "visit_id": "mv-00001",
                "agent": { "SD_id": "d0_3", "CS_id": "F1-d0_3" },
                "client": { "SD_id": "d0_100", "CS_id": "F1-d0_100" },
                "start_time": "2026-11-05 09:00:00",
                "duration_ms": 60000,
                "size": 4096,
                "stop_reason": "visit_end",
                "uploaded_at": "2026-11-05 10:00:00",
                "available": "Y",
                "deleted_at": null
            }
        ]
    },
    "pagination": { "limit": 50, "total": 1, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `recording_id` | string | Recording identifier. May repeat: one recording can consist of several segments |
| `visit_id` | string\|null | Visit identifier from the mobile app |
| **agent** | object | Agent (`SD_id`, `CS_id`) |
| **client** | object | Client (`SD_id`, `CS_id`) |
| `start_time` | string\|null | Recording start time |
| `duration_ms` | integer | Duration, milliseconds |
| `size` | integer | File size, bytes |
| `stop_reason` | string\|null | Why recording stopped: `visit_end` — visit finished, `max_duration` — maximum duration reached, `interrupted` — interrupted |
| `uploaded_at` | string | Upload date and time |
| `available` | string | `Y` — audio is available, `N` — audio has been deleted |
| `deleted_at` | string\|null | When the audio was deleted |

---

### 9.56. `getAudioFile` — Link to an audio recording

**Description:** Returns a temporary download link for one visit audio recording. Get the recording identifier from [`getAudioRecords`](#955-getaudiorecords--visit-audio-recordings).

**Request:**
```json
{
    "method": "getAudioFile",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "recording_id": "rec-00001",
        "agent_id": "d0_3",
        "start_time": "2026-11-05 09:00:00"
    }
}
```

**Request fields (`data`):**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `recording_id` | string | ✅ | Recording identifier |
| `agent_id` | string | ❌ | Agent `SD_id` |
| `start_time` | string | ❌ | Segment start time, exactly as returned by `getAudioRecords` |

> `recording_id` alone may match several segments; the newest one is returned. To get a specific segment, also send `agent_id` and `start_time`.

**Response (audio is available):**
```json
{
    "status": true,
    "result": {
        "audio": {
            "recording_id": "rec-00001",
            "available": "Y",
            "url": "https://...",
            "expires_in": 300,
            "size": 4096,
            "content_type": "audio/aac"
        }
    }
}
```

**Response (audio has been deleted):**
```json
{
    "status": true,
    "result": {
        "audio": {
            "recording_id": "rec-00001",
            "available": "N",
            "deleted_at": "2026-12-05 03:00:00"
        }
    }
}
```

**Response fields:**

| Field | Type | Description |
|------|-----|----------|
| `recording_id` | string | Recording identifier |
| `available` | string | `Y` — audio is available, `N` — audio has been deleted |
| `url` | string | Temporary download link. Only when `available` = `Y` |
| `expires_in` | integer | Link lifetime, seconds (300). Only when `available` = `Y` |
| `size` | integer | File size, bytes. Only when `available` = `Y` |
| `content_type` | string | File type, `audio/aac`. Only when `available` = `Y` |
| `deleted_at` | string | When the audio was deleted. Only when `available` = `N` |

> **Do not store the link.** It stops working after 5 minutes. Store `recording_id` and request a new link when you need it.

**Errors:**

| `error.code` | `error.message` | Cause |
|:---:|-----------------|-------|
| 404 | `Recording not found` | No such recording, or `recording_id` is missing |
| 503 | `Audio storage unavailable` | The audio storage is temporarily unavailable. Repeat the request later |

---

[← Back to contents](README.md) | [Next: SET methods — References →](07-set-references.md)

