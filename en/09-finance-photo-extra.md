# Finance, Photo, Extra methods, Limits (13–16)

**Last updated:** 2026-12-25

[← Back to contents](README.md)

---

## 13. Cash and payments

### 13.1. `setPayment` — Create payment

**Description:** Create a client payment. Can be linked to a specific order.

**Request:**
```json
{
    "method": "setPayment",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "payment": [
            {
                "code_1C": "PAY000001",
                "amount": 5000000,
                "paymentDate": "2025-06-15 14:30:00",
                "expirationDate": null,
                "comment": "Payment for goods",
                "client": { "code_1C": "000000100" },
                "agent": { "code_1C": "000000003" },
                "paymentType": { "code_1C": "000000001" },
                "trade": { "SD_id": "1" },
                "order": { "SD_id": "d0_300" }
            }
        ]
    }
}
```

**Fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `code_1C` / `SD_id` | string | ✅ | Identifier |
| `amount` | float | ✅ | Amount (>0) |
| `paymentDate` | string | ✅ | Payment date |
| `expirationDate` | string | ❌ | Expiration date |
| `comment` | string | ❌ | Comment |
| `client` | object | ✅ | Client |
| `agent` | object | ❌ | Agent |
| `paymentType` | object | ✅ | Payment type |
| `trade` | object | ❌ | Trade direction. `CS_id` / `SD_id` only |
| `order` | object | ❌ | Order to link (close debt) |

**Response:** `completed`, `error`, `data.payment` — an array with `CS_id`, `SD_id`, `code_1C` for each saved payment. If the payment is linked to an `order`, the element also contains `closed` — the part of the order debt closed by this payment.

#### On a contragent server

> **Note — two entities on a contragent server:** the **client** is a salepoint (outlet) where sales actually happen; the **contragent** is the legal entity / payer that owns one or more salepoints and on which all money, balance and debt are tracked. [More about contragents](10-contragent.md)

On a **contragent server** the `client` field identifies the **contragent** (the payer) — the identifier is looked up among contragents first. A salepoint client identifier is also accepted: such a payment is automatically attributed to that client's contragent, and the link to the salepoint itself is preserved and returned in the `client` field of the `getPayment` method (the contragent is returned in `contragent`).

If the payment specifies an `order` object, the order must belong to the same contragent as the payment. Otherwise the payment is rejected with the error `Client mistmatch` (returned by the API literally, including this spelling).

No new fields appear in the `setPayment` request. On an ordinary server the behavior does not change.

[More about contragents](10-contragent.md)

---

### 13.2. `setBalance` — Set opening balance

**Description:** Create or update a client's opening balance (transaction type "Opening balance"). You can use CS_id / SD_id / code_1C to identify the record.

**Request:**
```json
{
    "method": "setBalance",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "balance": [
            {
                "code_1C": "BAL000001",
                "amount": 1000000,
                "paymentDate": "2025-01-01 00:00:00",
                "comment": "Opening balance",
                "client": { "code_1C": "000000100" },
                "agent": { "code_1C": "000000003" },
                "paymentType": { "code_1C": "000000001" }
            }
        ]
    }
}
```

**Fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `CS_id` / `SD_id` / `code_1C` | string | ❌ (one for update) | Balance record identifier |
| `amount` | float | ✅ | Amount |
| `paymentDate` | string | ✅ | Date (Y-m-d H:i:s) |
| `comment` | string | ❌ | Comment |
| `client` | object | ✅ | Client. CS_id / SD_id / code_1C |
| `agent` | object | ❌ | Agent. CS_id / SD_id / code_1C |
| `paymentType` | object | ✅ | Payment type (currency). CS_id / SD_id / code_1C |

**Response:** Standard SET response: `completed`, `error`, `data.balance` — array of objects with `CS_id`, `SD_id`, `code_1C` for each successfully processed record.

#### On a contragent server

> **Note — two entities on a contragent server:** the **client** is a salepoint (outlet) where sales actually happen; the **contragent** is the legal entity / payer that owns one or more salepoints and on which all money, balance and debt are tracked. [More about contragents](10-contragent.md)

On a **contragent server** an opening balance sent for a client (salepoint) is attributed to that client's contragent. The link to the salepoint is preserved. No new fields appear in the `setBalance` request; on an ordinary server the behavior does not change.

[More about contragents](10-contragent.md)

---

### 13.3. `setCurrentBalance` — Set current balance

**Description:** Sync the client's current balance. Calculates the difference between the sent and existing balance and creates a correcting transaction. If the difference is 0, no record is created.

> **Rate limit:** Maximum 3 requests per 5 minutes.

**Request:**
```json
{
    "method": "setCurrentBalance",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "currentBalance": [
            {
                "code_1C": "000000100",
                "balance": 500000,
                "paymentType": { "code_1C": "000000001" }
            }
        ]
    }
}
```

**Fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `CS_id` / `SD_id` / `code_1C` | string | ✅ (one of) | Client identifier |
| `balance` | float | ✅ | Target current balance (number) |
| `paymentType` | object | ✅ | Payment type (currency). CS_id / SD_id / code_1C |

**Response:** `completed`, `error`, `data.currentBalance` — array of objects with `CS_id`, `SD_id`, `code_1C` for each processed client.

---

### 13.4. `setConsumption` — Create expense

**Description:** Create an expense or income record from the cashbox (consumption). Expense category is set by `name`; if missing, a new subcategory "Integration consumption" is created.

**Request:**
```json
{
    "method": "setConsumption",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "consumption": [
            {
                "name": "Transport expense",
                "summa": 500000,
                "date": "2025-06-15 16:00:00",
                "comment": "Delivery",
                "type": "debt",
                "paymentType": { "code_1C": "000000001" },
                "cashbox": { "SD_id": "d0_1" }
            }
        ]
    }
}
```

**Fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `CS_id` / `SD_id` / `code_1C` | string | ❌ (one for update) | Consumption record identifier |
| `name` | string | ✅ | Expense/income name (category) |
| `summa` | float | ✅ | Amount (positive number) |
| `date` | string | ❌ | Date (Y-m-d H:i:s), default current |
| `comment` | string | ❌ | Comment |
| `type` | string | ❌ | `"income"` — income, otherwise expense (debt) |
| `paymentType` | object | ✅ | Payment type (currency). CS_id / SD_id / code_1C |
| `cashbox` | object | ✅ | Cashbox. CS_id / SD_id / code_1C |

**Response:** `completed`, `error`, `data.consumption` — array with `CS_id`, `SD_id`, `code_1C` for each created record.

---

### 13.5. `setShipperPayment` — Create supplier payment

**Description:** Loads payments to suppliers (1C outgoing payment orders). Each document creates two linked records in SalesDoc: a **supplier payment** and a **cashbox expense**. The debt to the supplier and the cashbox balance both decrease. The expense is marked "exclude from PNL".

**Request:**
```json
{
    "method": "setShipperPayment",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "shipperPayment": [
            {
                "code_1C": "PPI-000123",
                "shipper": { "code_1C": "SUP-77" },
                "fund": { "SD_id": "3" },
                "expenseItem": { "SD_id": "12" },
                "cashbox": { "SD_id": "1" },
                "paymentType": { "code_1C": "000000001" },
                "date": "2025-06-15 10:00:00",
                "summa": 1000000,
                "comment": "Payment order No. 123"
            }
        ]
    }
}
```

**Fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `code_1C` | string | ✅ | 1C document code. Must be a string. Identifies the document on repeated requests |
| `shipper` | object | ✅ | Supplier, see [`getShipper`](06-get-extra.md#933-getshipper--suppliers). CS_id / SD_id / code_1C |
| `fund` | object | ✅ | Fund (parent expense category). CS_id / SD_id / code_1C |
| `expenseItem` | object | ✅ | Expense item (child category). Must belong to `fund`. CS_id / SD_id / code_1C |
| `cashbox` | object | ✅ | Cashbox the money is taken from, see [`getCashbox`](05-get-finance.md#931-getcashbox--cashbox). CS_id / SD_id / code_1C |
| `paymentType` | object | ✅ | Payment type (currency), see [`getPaymentType`](02-get-references.md#914-getpaymenttype--payment-types). CS_id / SD_id / code_1C |
| `date` | string | ✅ | Payment date (Y-m-d H:i:s) |
| `summa` | float | ✅ | Amount, greater than 0, at most 2 decimal places |
| `comment` | string | ❌ | Comment |

> **Where to get `fund` and `expenseItem`:** the API has no separate reference for them. Identifiers of categories already used in expenses are returned by [`getConsumption`](05-get-finance.md#930-getconsumption--expense--income): `category_parent` is the fund, `category_child` is the expense item.

**Response:**
```json
{
    "status": true,
    "result": {
        "completed": 1,
        "error": 0,
        "data": {
            "shipperPayment": [
                {
                    "CS_id": "F1-501",
                    "SD_id": 501,
                    "consumption_SD_id": 9001,
                    "code_1C": "PPI-000123",
                    "updated": false
                }
            ]
        }
    }
}
```

**Response fields (shipperPayment[]):**

| Field | Type | Description |
|-------|------|-------------|
| `CS_id` | string | Supplier payment identifier (with prefix) |
| `SD_id` | integer | Supplier payment server ID |
| `consumption_SD_id` | integer | Server ID of the linked expense |
| `code_1C` | string | 1C document code |
| `updated` | boolean | `false` — created, `true` — an existing document was updated |

**Repeated requests:** a document with the same `code_1C` is not duplicated. The existing payment and its expense are updated with the new values. If a user has changed the "exclude from PNL" mark in SalesDoc, it is kept.

> **All or nothing:** the whole request runs in one transaction. If at least one document has an error, **no document is saved** — fix the error and send the whole batch again.

**Errors** (in `error.data.shipperPayment[].errors`):

| Message | Cause |
|---------|-------|
| `` `code_1C` of the 1C document is required `` | `code_1C` is missing, empty or not a string |
| `Shipper is not found` | Supplier not found |
| `PaymentType is not found` | Payment type not found |
| `Cashbox is not found` | Cashbox not found |
| `Fund is not found` | Fund not found |
| `Expense item is not found` | Expense item not found |
| `expense item (consumption child) is not found in this fund` | The expense item belongs to another fund |
| ``date must be in format `Y-m-d H:i:s` `` | `date` is missing or invalid |
| `summa must be greater than 0` | `summa` is missing, not a number, not positive, or has more than 2 decimal places |
| `date is in a closed period` | The new or the previously saved date is in a closed finance period |

**Error response example:**
```json
{
    "status": false,
    "result": {
        "completed": 0,
        "error": 1,
        "data": { "shipperPayment": [] }
    },
    "error": {
        "code": 400,
        "message": "Error",
        "data": {
            "shipperPayment": [
                {
                    "CS_id": null,
                    "SD_id": null,
                    "code_1C": "PPI-000123",
                    "name": null,
                    "index": 0,
                    "errors": ["date is in a closed period"]
                }
            ]
        }
    }
}
```

---

## 14. Photos

### 14.1. `setPhoto` — Upload product photo

**Description:** Upload or update a product photo. Supports image as base64.

**Request (with base64 data):**
```json
{
    "method": "setPhoto",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "product": { "code_1C": "000000015" },
        "imageData": "/9j/4AAQSkZJRgABAQ..."
    }
}
```

**Request (with image ID):**
```json
{
    "method": "setPhoto",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "product": { "code_1C": "000000015" },
        "imageId": "d0_15_abc123.jpg"
    }
}
```

**Fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `product` | object | ✅ | Product. CS_id / SD_id / code_1C |
| `imageData` | string | ✅* | Image in base64 |
| `imageId` | string | ✅* | ID of already uploaded file (for update/link) |

> *Specify one of: `imageData` or `imageId`.

**Limits:**
- Max size: 100KB
- Supported formats: JPEG, PNG, GIF

**Response:**
```json
{
    "status": true,
    "result": {
        "product": {
            "SD_id": "d0_15",
            "code_1C": "000000015"
        },
        "imageId": "d0_15_abc123.jpg"
    }
}
```

---

### 14.2. `getPhoto` — Get product photo

**Description:** Get product image by ID. Returns binary image data.

**Request:**
```json
{
    "method": "getPhoto",
    "auth": { "userId": "d0_1", "token": "..." },
    "params": {
        "imageID": "d0_15_abc123.jpg"
    }
}
```

**Request fields (params):**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `imageID` | string | ✅ | Image identifier (file name, e.g. from setPhoto response) |

**Response:** Binary image data with header `Content-Type: image/jpeg` (or other MIME type). No pagination.

---

## 15. Extra methods

### 15.1. `getFilials` — List filials

**Description:** Returns the list of all available filials (name, domain, prefix, filial_id for requests with filial).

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
                "name": "Main office",
                "domain": "app.salesdoc.io",
                "prefix": "F1",
                "filial_id": "1"
            }
        ]
    }
}
```

**Response fields (filials[]):**

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Filial name |
| `domain` | string | Filial domain |
| `prefix` | string | Prefix (for CS_id) |
| `filial_id` | string | Filial code (pass in `filial.filial_id`) |

---

### 15.2. `getStoreLog` — Store operations log

**Description:** Returns the store operations log for a period. All identifiers in SD_id format only.

> **Limits:** Rate limit 5 requests per 5 seconds. Method available **only from 20:00 to 07:00** server time.

**Parameters:** `params.storeId` (warehouse SD_id), `params.from`, `params.to` (ISO-8601 dates). Optional: `params.documents` (array of types: Purchase, Order, OrderDefect, OrderReplace, Exchange, Excretion, StoreCorrector, BonusOrder), `params.products` (array of product SD_id).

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

**Response:** Array of records in `result`: `product_id`, `document`, `document_id`, `date`, `quantity` (positive — receipt, negative — issue). See section 9.40 in [06-get-extra.md](06-get-extra.md#940-getstorelog--store-operations-log).

---

### 15.3. `getClientPending` — Client requests

**Description:** Returns the list of client create/update requests pending moderation. Supports pagination (`params.limit`, `params.page`).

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

**Response:** `result.clientPending` — array of requests (fields: CS_id, SD_id, code_1C, name, firmName, address, tel, category, type, channel, city, createdBy, createdAt, etc.). Response includes `pagination`. Full structure in [06-get-extra.md](06-get-extra.md#941-getclientpending--client-requests-pending).

---

### 15.4. `deleteClientPending` — Delete client request

**Description:** Delete one or more client requests from the pending list. The body contains the `clientPending` array (not inside `data`).

**Request:**
```json
{
    "method": "deleteClientPending",
    "auth": { "userId": "d0_1", "token": "..." },
    "clientPending": [
        { "SD_id": "d0_500" },
        { "code_1C": "PEND002" }
    ]
}
```

**Fields for each element in clientPending:**

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `CS_id` / `SD_id` / `code_1C` | string | ✅ (one of) | Client request identifier |

**Response:**
```json
{
    "status": true,
    "result": {
        "completed": 2,
        "error": 0,
        "data": [
            { "SD_id": "d0_500" },
            { "code_1C": "PEND002" }
        ]
    }
}
```

---

### 15.5. `setClientPending` — Create/update client request

**Description:** Creates a client request that waits for approval in SalesDoc. Use it instead of [`setClient`](07-set-references.md#1017-setclient--createupdate-clients) when the client data is incomplete (no INN, no bank details). A SalesDoc user then reviews the request in the client approval section of the web interface.

**Request:**
```json
{
    "method": "setClientPending",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "clientPending": [
            {
                "code_1C": "PEND001",
                "source": "my_erp",
                "shortName": "New Shop",
                "firmName": "New LLC",
                "clientCategory": { "code_1C": "000000001" },
                "territory": { "code_1C": "000000001" },
                "clientType": { "code_1C": "TP001" },
                "clientChannel": { "code_1C": "CH001" },
                "address": "15 Chilanzar St",
                "orentir": "Near the pharmacy",
                "tel": "+998901234567",
                "lat": 41.30,
                "lon": 69.24,
                "bankDetails": {
                    "bankName": "Asaka Bank",
                    "accountNumber": "20208000900123456789",
                    "bankCode": "00444"
                }
            }
        ]
    }
}
```

**Element fields:**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `code_1C` | string | ✅ | 1C code. Identifies the request on repeated calls. Must not belong to an existing client |
| `shortName` | string | ✅ | Client name. `name` is also accepted |
| `clientCategory` | object | ✅ | Client category. CS_id / SD_id / code_1C |
| `source` | string | ❌ | Name of your system: lowercase Latin letters, digits and `_`, up to 20 characters. Default for a new request: `v2` |
| `territory` | object | ❌ | Territory (city). If omitted on create, the first city in the list is used |
| `clientType` | object | ❌ | Client type. CS_id / SD_id / code_1C |
| `clientChannel` | object | ❌ | Sales channel. CS_id / SD_id / code_1C |
| `firmName` | string | ❌ | Company name |
| `address` | string | ❌ | Address |
| `orentir` | string | ❌ | Landmark |
| `tel` | string | ❌ | Phone |
| `contactPerson` | string | ❌ | Contact person |
| `comment` | string | ❌ | Comment |
| `inn` | string | ❌ | INN |
| `pinfl` | string | ❌ | PINFL |
| `nspCode` | string | ❌ | NSP code |
| `lat` / `lon` | float | ❌ | GPS coordinates |
| `bankDetails` | object | ❌ | Bank details: `bankName`, `accountNumber`, `bankCode` |

**Response:**
```json
{
    "status": true,
    "result": {
        "completed": 1,
        "error": 0,
        "data": {
            "clientPending": [
                { "CS_id": "F1-d0_500", "SD_id": "d0_500", "code_1C": "PEND001" }
            ]
        }
    }
}
```

**Repeated requests:** a call with the same `code_1C` updates the same request. Omitted and empty fields do not erase saved values. Requests created in SalesDoc itself (web or mobile app) are never changed by this method, even if their `code_1C` is the same.

> Elements are independent: valid ones are saved even if others in the same request have errors.

**Errors.** The API returns these messages literally (in Russian). Element errors are in `error.data.clientPending[].errors`:

| Message | Cause |
|---------|-------|
| `Поле clientPending является обязательным` | `data.clientPending` is missing or empty (returned in `error.message`) |
| `Поле code_1C является обязательным` | `code_1C` is missing |
| `Клиент с таким code_1C уже существует, используйте setClient` | A client with this code already exists; use `setClient` |
| `Поле shortName является обязательным` | Neither `shortName` nor `name` is sent |
| `Поле source: латиница в нижнем регистре, цифры и _, до 20 символов` | Invalid `source` format |
| `Категория клиента не найдена (поле clientCategory обязательно)` | Client category is missing or not found |
| `Территория (territory) не найдена` | Territory not found |
| `Тип клиента не найден` | Client type not found |
| `Канал сбыта не найден` | Sales channel not found |

---

### 15.6. `setAudioSettings` — Change visit audio recording settings

**Description:** Changes the audio recording mode for visits: company-wide, for individual agents, or both in one request. An agent's own mode takes priority over the company-wide mode. To read the current settings, use [`getAudioSettings`](06-get-extra.md#954-getaudiosettings--visit-audio-recording-settings).

**Request:**
```json
{
    "method": "setAudioSettings",
    "auth": { "userId": "d0_1", "token": "..." },
    "data": {
        "audioSettings": {
            "company": { "mode": "optional" },
            "agent": [
                { "SD_id": "d0_3", "mode": "required" },
                { "code_1C": "000000004", "mode": "inherit" }
            ]
        }
    }
}
```

**Fields (`data.audioSettings`):**

| Field | Type | Required | Description |
|------|-----|:---:|----------|
| `company.mode` | string | ❌ | Company-wide mode: `off`, `optional`, `required` |
| `agent` | array | ❌ | Settings of individual agents |
| `agent[].SD_id` / `agent[].code_1C` | string | ✅ (one of) | Agent identifier. `CS_id` is not supported |
| `agent[].mode` | string | ✅ | `off`, `optional`, `required`, or `inherit` — remove the agent's own setting and use the company-wide mode |

**Modes:** `off` — recording is off, `optional` — on, not mandatory, `required` — on and mandatory.

**Response:**
```json
{
    "status": true,
    "result": {
        "completed": 3,
        "error": 0,
        "data": {
            "agent": [
                { "CS_id": "F1-d0_3", "SD_id": "d0_3", "code_1C": null, "mode": "required" },
                { "CS_id": "F1-d0_4", "SD_id": "d0_4", "code_1C": "000000004", "mode": "inherit" }
            ],
            "company": { "mode": "optional" }
        }
    }
}
```

> `code_1C` in the response repeats the value from the request; it is `null` if you did not send it. The company-wide setting counts as one item in `completed`.

**Errors.** Items are independent: valid ones are applied even if others have errors. The message language depends on the `Accept-Language` header.

| Error group | Message (en) | Cause |
|-------------|--------------|-------|
| `error.data.audioSettingsCompany` | `Invalid param` | Unknown `company.mode` (`inherit` is not allowed here) |
| `error.data.audioSettingsCompany` | `Failed to create a new record` | The setting could not be saved on the server |
| `error.data.audioSettingsAgent` | `Invalid param` | `mode` is missing or unknown |
| `error.data.audioSettingsAgent` | `Agent not found` | Agent not found, or no identifier sent |

---

## 16. Limits and restrictions

### Default limits

| Parameter | Value | Description |
|-----------|:-----:|-------------|
| Response limit | 1000 | Max records in one response |
| Request limit | 250 | Max records in one SET request |

> Limits can be changed via server parameters.

### Rate limiting

Some methods have call frequency limits:

| Method | Interval | Max requests |
|--------|:--------:|:------------:|
| `setStock` | 5 sec | 5 |
| `setCurrentBalance` | 5 min | 3 |

When the limit is exceeded the request is rejected.

### Data requirements

- **JSON format:** Request must be valid JSON (UTF-8 encoding)
- **BOM:** UTF-8 BOM is automatically removed if present
- **Required fields:** `method` — always required
- **Empty request:** Returns error 400
- **Invalid JSON:** Returns error 400
- **active value:** Accepts: `true`, `false`, `"Y"`, `"N"`, `"True"`, `1`, `0`

---

[← Back to contents](README.md)

