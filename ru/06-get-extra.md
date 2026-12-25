# 📘 GET-методы — Дополнительные (9.32–9.56)

**Последнее обновление:** 2026-12-25

[← Назад к оглавлению](README.md)

---

### 9.32. `getInventory` — Инвентаризация

**Описание:** Получение данных инвентаризации оборудования у клиентов.

**Фильтры:**

| Фильтр | Описание |
|--------|----------|
| `filter.period.date.from/to` | По дате начала инвентаризации |

**Запрос:**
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

**Ответ:**
```json
{
    "status": true,
    "result": {
        "inventory": [
            {
                "SD_id": "d0_1",
                "code_1C": "INV001",
                "name": "Холодильник Samsung",
                "model": "RT35K5440S8",
                "serial_no": "SN123456",
                "inventory_no": "INV-001",
                "production_date": "2023-01-15",
                "from_date": "2025-03-01",
                "to_date": null,
                "state": "good",
                "comment": "В хорошем состоянии",
                "type": {
                    "SD_id": "1",
                    "name": "Холодильник",
                    "code_1C": "FRIDGE"
                },
                "agents": [
                    {
                        "SD_id": "d0_3",
                        "name": "Иванов Иван",
                        "code_1C": "000000003"
                    }
                ],
                "client": {
                    "SD_id": "d0_100",
                    "name": "Магазин Звезда",
                    "code_1C": "000000100"
                },
                "city": {
                    "SD_id": "d0_1",
                    "name": "Чиланзар",
                    "code_1C": "000000001"
                }
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 25, "page": 1 }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `SD_id` | string | Серверный ID |
| `code_1C` | string | Код в 1С |
| `name` | string | Название оборудования |
| `model` | string | Модель |
| `serial_no` | string | Серийный номер |
| `inventory_no` | string | Инвентарный номер |
| `production_date` | string | Дата производства |
| `from_date` | string | Дата начала размещения |
| `to_date` | string\|null | Дата окончания размещения |
| `state` | string | Состояние (например `good`) |
| `comment` | string | Комментарий |
| **type** | object | Тип оборудования |
| `type.SD_id` | string | Серверный ID типа |
| `type.name` | string | Название типа |
| `type.code_1C` | string | Код типа в 1С |
| **agents** | array | Массив агентов |
| `agents[].SD_id` | string | ID агента |
| `agents[].name` | string | Имя агента |
| `agents[].code_1C` | string | Код агента в 1С |
| **client** | object | Клиент |
| `client.SD_id` | string | ID клиента |
| `client.name` | string | Название клиента |
| `client.code_1C` | string | Код клиента в 1С |
| **city** | object | Город |
| `city.SD_id` | string | ID города |
| `city.name` | string | Название города |
| `city.code_1C` | string | Код города в 1С |

---

### 9.33. `getShipper` — Поставщики

**Описание:** Получение списка поставщиков.

**Запрос:**
```json
{
    "method": "getShipper",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Ответ:**
```json
{
    "status": true,
    "result": {
        "shipper": [
            {
                "CS_id": "1",
                "SD_id": "1",
                "name": "ООО Поставщик",
                "phone_number": "+998901112233",
                "address": "ул. Навои, 50",
                "active": true,
                "code_1C": "SHIP001"
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 5, "page": 1 }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Идентификатор |
| `SD_id` | string | Серверный ID |
| `name` | string | Название поставщика |
| `phone_number` | string | Телефон |
| `address` | string | Адрес |
| `active` | boolean | Активность |
| `code_1C` | string | Код в 1С |

---

### 9.34. `getPaymentConfirmation` — Подтверждение оплат

**Описание:** Получение списка оплат, отправленных экспедиторами на подтверждение.

**Запрос:**
```json
{
    "method": "getPaymentConfirmation",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Ответ:**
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
                    "name": "Магазин Звезда",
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
                "comment": "Оплата при доставке",
                "confirmed": true
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 15, "page": 1 }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Внешний идентификатор (с префиксом) |
| `SD_id` | string | Серверный ID |
| `code_1C` | string\|null | Код в 1С |
| **client** | object | Клиент |
| `client.CS_id` | string | Идентификатор клиента |
| `client.SD_id` | string | Серверный ID клиента |
| `client.name` | string | Название клиента |
| `client.code_1C` | string | Код клиента в 1С |
| **order** | object | Заказ |
| `order.CS_id` | string | Идентификатор заказа |
| `order.SD_id` | string | Серверный ID заказа |
| **payment_type** | object | Тип оплаты |
| `payment_type.CS_id` | string | Идентификатор типа оплаты |
| `payment_type.SD_id` | string | Серверный ID типа оплаты |
| `payment_type.code_1C` | string | Код типа оплаты в 1С |
| `amount` | float | Сумма оплаты |
| `date` | string | Дата и время |
| `comment` | string | Комментарий |
| `confirmed` | boolean | Подтверждена: `true` — да, `false` — нет |

---

### 9.36. `getBonus` — Бонусы

**Описание:** Получение списка бонусных программ.

**Запрос:**
```json
{
    "method": "getBonus",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Ответ:**
```json
{
    "status": true,
    "result": {
        "data": [
            {
                "CS_id": "d0_1",
                "SD_id": "d0_1",
                "name": "Купи 10 — получи 1",
                "active": "Y"
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 3, "page": 1 }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Идентификатор |
| `SD_id` | string | Серверный ID |
| `name` | string | Название бонусной программы |
| `active` | string | Активность: `Y` — активна, `N` — неактивна |

---

### 9.37. `getPRCategory` — Категории фотоотчётов

**Описание:** Получение категорий фотоотчётов.

**Запрос:**
```json
{
    "method": "getPRCategory",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Ответ:**
```json
{
    "status": true,
    "result": {
        "prCategory": [
            {
                "CS_id": "1",
                "SD_id": "1",
                "name": "Выкладка товара",
                "active": "Y"
            },
            {
                "CS_id": "2",
                "SD_id": "2",
                "name": "Вывеска",
                "active": "Y"
            }
        ]
    },
    "pagination": { "limit": 1000, "total": 2, "page": 1 }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Идентификатор |
| `SD_id` | string | Серверный ID |
| `name` | string | Название категории |
| `active` | string | Активность: `Y` — активна, `N` — неактивна |

---

### 9.38. `getPhotoReport` — Фотоотчёты

**Описание:** Получение фотоотчётов агентов. **По умолчанию** (без фильтра по
дате) возвращаются отчёты **только за сегодня**. Чтобы получить отчёты за
определённый период, передайте `params.filter.period.date` с **обоими** полями
`from` и `to` — результат охватит включительный диапазон дат `[from, to]`. Для
одного дня укажите `from == to`.

**Параметры фильтра по дате:**

| Параметр | Тип | Формат | Описание |
|------|-----|--------|----------|
| `filter.period.date.from` | string | `YYYY-MM-DD` | Начало диапазона (включительно). Обязателен вместе с `to` для режима диапазона. |
| `filter.period.date.to` | string | `YYYY-MM-DD` | Конец диапазона (включительно). Обязателен вместе с `from`. |

> Если `from` или `to` не является корректной датой формата `YYYY-MM-DD`, запрос
> отклоняется (см. **Ошибку валидации** ниже). Если фильтр `date` не передан,
> возвращаются только сегодняшние отчёты (обратная совместимость).

**Запрос (по умолчанию — только сегодня):**
```json
{
    "method": "getPhotoReport",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Запрос (диапазон дат):**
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

**Ответ:**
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Внешний идентификатор (с префиксом) |
| `SD_id` | string | Серверный ID |
| `agent_id` | string | ID агента |
| `client_id` | string | ID клиента |
| `cat_id` | string | ID категории фотоотчёта |
| `role` | string | Роль (тип пользователя) |
| `url` | string | URL фотографии |
| `date` | string | Дата и время фотоотчёта |

**Ошибка валидации** (некорректные `from`/`to`):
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

### 9.39. `getFilials` — Филиалы

**Описание:** Получение списка активных филиалов.

**Запрос:**
```json
{
    "method": "getFilials",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Ответ:**
```json
{
    "status": true,
    "result": {
        "filials": [
            {
                "name": "Ташкент",
                "domain": "tashkent.example.com",
                "prefix": "F1",
                "filial_id": "FIL001"
            },
            {
                "name": "Самарканд",
                "domain": "samarkand.example.com",
                "prefix": "F2",
                "filial_id": "FIL002"
            }
        ]
    }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `name` | string | Название филиала |
| `domain` | string | Домен филиала |
| `prefix` | string | Префикс филиала (для CS_id) |
| `filial_id` | string | ID филиала |

---

### 9.40. `getStoreLog` — Журнал складских операций

**Описание:** Получение журнала складских операций за указанный период.

> ⚠️ **Ограничения:**
> - Rate limit: 5 запросов за 5 секунд
> - Метод доступен **только** с 20:00 до 07:00
> - Все идентификаторы — только `SD_id`

**Обязательные параметры:**

| Параметр | Тип | Описание |
|----------|-----|----------|
| `params.storeId` | string | SD_id склада |
| `params.from` | string | Дата начала (ISO-8601) |
| `params.to` | string | Дата окончания (ISO-8601) |

**Дополнительные фильтры:**

| Параметр | Тип | Описание |
|----------|-----|----------|
| `params.documents` | array | Фильтр по типам документов: `Purchase`, `Order`, `OrderReplace`, `OrderDefect`, `BonusOrder`, `StoreCorrector`, `Exchange`, `Excretion` |
| `params.products` | array | Фильтр по ID продуктов |

**Запрос:**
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

**Ответ:**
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `product_id` | string | SD_id товара |
| `document` | string | Тип документа (`Purchase`, `Order`, `OrderReplace`, `OrderDefect`, `BonusOrder`, `StoreCorrector`, `Exchange`, `Excretion`) |
| `document_id` | string | SD_id документа |
| `date` | string | Дата и время операции |
| `quantity` | float | Количество: положительное — приход, отрицательное — расход |

> **Примечание:** Положительное quantity — приход, отрицательное — расход.

---

### 9.41. `getClientPending` — Заявки на клиентов (ожидающие)

**Описание:** Получение заявок на создание клиентов, находящихся в состоянии ожидания модерации.

**Запрос:**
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

**Ответ:**
```json
{
    "status": true,
    "result": {
        "clientPending": [
            {
                "CS_id": "F1-d0_500",
                "SD_id": "d0_500",
                "code_1C": null,
                "name": "Новый магазин",
                "firmName": "ООО Новый",
                "address": "ул. Чилонзор, 15",
                "waymark": "Рядом с аптекой",
                "tel": "+998901234567",
                "lon": 69.24,
                "lat": 41.30,
                "allowKredit": 0,
                "allowConsig": 0,
                "comment": "Заявка от агента",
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
                    "name": "Иванов Иван"
                }
            }
        ]
    },
    "pagination": { "limit": 50, "total": 5, "page": 1 }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Внешний идентификатор (с префиксом) |
| `SD_id` | string | Серверный ID |
| `code_1C` | string\|null | Код в 1С |
| `name` | string | Название клиента |
| `firmName` | string | Юридическое название |
| `address` | string | Адрес |
| `waymark` | string | Ориентир |
| `tel` | string | Телефон |
| `lon` | float | Долгота (GPS) |
| `lat` | float | Широта (GPS) |
| `allowKredit` | integer | Для заявок всегда `0` |
| `allowConsig` | integer | Для заявок всегда `0` |
| `comment` | string | Комментарий |
| `photo` | string\|null | Фото |
| `active` | null | Для заявок всегда `null` |
| `inn` | string | ИНН |
| `contract` | string\|null | Номер договора |
| `source` | string\|null | Откуда пришла заявка: `null` — создана в SalesDoc (веб или мобильное приложение), иначе значение `source` из [`setClientPending`](09-finance-photo-extra.md#155-setclientpending--создатьобновить-заявку-на-клиента) (по умолчанию `v2`) |
| `createdAt` | string | Дата создания заявки |
| **bankDetails** | object | Банковские реквизиты |
| **category** | object | Категория клиента (`CS_id`, `SD_id`, `code_1C`) |
| **type** | object | Тип клиента (`CS_id`, `SD_id`, `code_1C`) |
| **channel** | object | Канал сбыта (`CS_id`, `SD_id`, `code_1C`) |
| **city** | object | Город (`CS_id`, `SD_id`, `code_1C`) |
| **createdBy** | object | Кем создана заявка |
| `createdBy.CS_id` | string | Идентификатор создателя |
| `createdBy.SD_id` | string | Серверный ID создателя |
| `createdBy.code_1C` | string | Код в 1С |
| `createdBy.name` | string | Имя создателя |

---

### 9.42. `getCorrection` — Корректировки склада

**Описание:** Получение списка корректировок складских остатков.

**Фильтры:**

| Фильтр | Описание |
|--------|----------|
| `filter.period.date.from/to` | По дате корректировки |
| `filter.store` | По складу (`CS_id` / `SD_id` / `code_1C`) |

**Примеры использования фильтров:**

**Фильтр по дате корректировки:**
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

**Фильтр по складу (`filter.store`):**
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

> Альтернативы для `filter.store`: можно указать **CS_id** (например `"F1-d0_1"`) или **SD_id** (например `"d0_1"`) вместо code_1C.

**Комбинирование фильтров:**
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

> Альтернативы для `filter.store`: можно указать **CS_id** (например `"F1-d0_1"`) или **code_1C** (например `"WH001"`) вместо SD_id.

**Ответ:**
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
                "comment": "Пересчёт",
                "type": "correction",
                "store": {
                    "CS_id": "F1-d0_1",
                    "SD_id": "d0_1",
                    "code_1C": "WH001",
                    "name": "Основной склад"
                },
                "items": [
                    {
                        "CS_id": "d0_15",
                        "SD_id": "d0_15",
                        "code_1C": "000000015",
                        "product_name": "Кока-Кола 1.5л",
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

**Типы корректировок:**

| Тип | Описание |
|-----|----------|
| `correction` | Корректировка |
| `inventory` | Инвентаризация |

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Внешний идентификатор (с префиксом) |
| `SD_id` | string | Серверный ID |
| `code_1C` | string | Код в 1С |
| `date` | string | Дата и время корректировки |
| `comment` | string | Комментарий |
| `type` | string | Тип: `correction` или `inventory` |
| **store** | object | Склад |
| `store.CS_id` | string | Идентификатор склада |
| `store.SD_id` | string | Серверный ID склада |
| `store.code_1C` | string | Код склада в 1С |
| `store.name` | string | Название склада |
| **items** | array | Массив товаров |
| `items[].CS_id` | string | Идентификатор товара |
| `items[].SD_id` | string | Серверный ID товара |
| `items[].code_1C` | string | Код товара в 1С |
| `items[].product_name` | string | Название товара |
| `items[].quantity` | float | Количество |
| `items[].price` | float | Цена |

---

### 9.43. `getPurchase` — Закупки

**Описание:** Получение списка документов закупки.

**Фильтры:**

| Фильтр | Описание |
|--------|----------|
| `filter.period.date.from/to` | По дате закупки |
| `filter.period.dateUpdate.from/to` | По дате обновления |
| `filter.store` | По складу (`CS_id` / `SD_id` / `code_1C`) |

**Примеры использования фильтров:**

**Фильтр по дате закупки:**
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

**Фильтр по дате обновления (`filter.period.dateUpdate`):**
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

**Фильтр по складу (`filter.store`):**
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

> Альтернативы для `filter.store`: можно указать **CS_id** (например `"F1-d0_1"`) или **SD_id** (например `"d0_1"`) вместо code_1C.

**Комбинирование всех фильтров:**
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

> Альтернативы для `filter.store`: можно указать **CS_id** (например `"F1-d0_1"`) или **code_1C** (например `"WH001"`) вместо SD_id.

**Ответ:**
```json
{
    "status": true,
    "result": {
        "warehouse": [
            {
                "CS_id": "F1-d0_1",
                "SD_id": "d0_1",
                "code_1C": "WH001",
                "name": "Основной склад",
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
                    "name": "ООО Поставщик",
                    "code_1C": "SHIP001"
                },
                "detail": [
                    {
                        "CS_id": "d0_15",
                        "SD_id": "d0_15",
                        "code_1C": "000000015",
                        "name": "Кока-Кола 1.5л",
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Внешний идентификатор склада (с префиксом) |
| `SD_id` | string | Серверный ID склада |
| `code_1C` | string | Код склада в 1С |
| `name` | string | Название склада |
| `date` | string | Дата закупки |
| `updated` | string | Дата последнего обновления |
| `purchase_id` | string | ID документа закупки |
| **priceType** | object | Тип цены |
| `priceType.CS_id` | string | Идентификатор типа цены |
| `priceType.SD_id` | string | Серверный ID типа цены |
| `priceType.code_1C` | string | Код типа цены в 1С |
| **shipper** | object | Поставщик |
| `shipper.CS_id` | string | Идентификатор поставщика |
| `shipper.SD_id` | string | Серверный ID поставщика |
| `shipper.name` | string | Название поставщика |
| `shipper.code_1C` | string | Код поставщика в 1С |
| **detail** | array | Массив товаров |
| `detail[].CS_id` | string | Идентификатор товара |
| `detail[].SD_id` | string | Серверный ID товара |
| `detail[].code_1C` | string | Код товара в 1С |
| `detail[].name` | string | Название товара |
| `detail[].quantity` | float | Количество |
| `detail[].price` | float | Цена за единицу |
| `detail[].amount` | float | Общая сумма по позиции |

---

### 9.44. `getMovement` — Перемещения

**Описание:** Получение списка документов перемещения товаров между складами.

**Фильтры:**

| Фильтр | Описание |
|--------|----------|
| `filter.period.date.from/to` | По дате перемещения |
| `filter.include` | `sd`, `1c`, `all` — по источнику |
| `filter.type` | Тип перемещения (см. таблицу ниже) |

**Типы перемещений (`filter.type`):**

| Значение | Код | Описание |
|----------|-----|----------|
| *(не указан)* | 1 | Обычное перемещение между складами (по умолчанию) |
| `vansel` | 2 | Перемещение типа «ван-сэл» |

> Если `filter.type` не указан — возвращаются только обычные перемещения. Чтобы получить ван-сэл перемещения, укажите `"type": "vansel"`.

**Примеры использования фильтров:**

**Фильтр по дате и источнику:**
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

**Фильтр по источнику (`filter.include`):**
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
> Значения: `sd` — только из SalesDoc, `1c` — только из 1С, `all` — все записи.

**Фильтр по типу перемещения (`filter.type`):**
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
> `vansel` — возвращает только перемещения типа «ван-сэл». Если не указан — возвращаются обычные перемещения.

**Комбинирование всех фильтров:**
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

**Ответ:**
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
                    "name": "Основной склад",
                    "code_1C": "WH001"
                },
                "to_store": {
                    "CS_id": "F1-d0_2",
                    "SD_id": "d0_2",
                    "name": "Склад агента",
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Внешний идентификатор (с префиксом) |
| `SD_id` | string | Серверный ID |
| `code_1C` | string | Код в 1С |
| `date` | string | Дата и время перемещения |
| **from_store** | object | Склад-отправитель |
| `from_store.CS_id` | string | Идентификатор склада |
| `from_store.SD_id` | string | Серверный ID склада |
| `from_store.name` | string | Название склада |
| `from_store.code_1C` | string | Код склада в 1С |
| **to_store** | object | Склад-получатель |
| `to_store.CS_id` | string | Идентификатор склада |
| `to_store.SD_id` | string | Серверный ID склада |
| `to_store.name` | string | Название склада |
| `to_store.code_1C` | string | Код склада в 1С |
| **detail** | array | Массив товаров |
| `detail[].CS_id` | string | Идентификатор товара |
| `detail[].SD_id` | string | Серверный ID товара |
| `detail[].code_1C` | string | Код товара в 1С |
| `detail[].quantity` | float | Количество |

---

### 9.45. `getVsExchange` — Обмены на склад

**Описание:** Получение списка документов обмена товаров (Ван-сэл обмен).

**Фильтры:**

| Фильтр | Описание |
|--------|----------|
| `filter.period.date.from/to` | По дате обмена |
| `filter.include` | `sd`, `1c`, `all` — по источнику |

**Запрос:**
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

**Ответ:**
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
                "comment": "Обмен товара",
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Внешний идентификатор (с префиксом) |
| `SD_id` | string | Серверный ID |
| `code_1C` | string | Код в 1С |
| `total_count` | float | Общее количество товаров |
| `total_summa` | float | Общая сумма |
| `comment` | string | Комментарий |
| `date` | string | Дата и время обмена |
| `date_load` | string | Дата документа |
| **from_store** | object | Склад-отправитель |
| `from_store.CS_id` | string | Идентификатор склада |
| `from_store.SD_id` | string | Серверный ID склада |
| `from_store.code_1C` | string | Код склада в 1С |
| **to_store** | object | Склад-получатель |
| `to_store.CS_id` | string | Идентификатор склада |
| `to_store.SD_id` | string | Серверный ID склада |
| `to_store.code_1C` | string | Код склада в 1С |
| **agent** | object | Агент |
| `agent.CS_id` | string | Идентификатор агента |
| `agent.SD_id` | string | Серверный ID агента |
| `agent.code_1C` | string | Код агента в 1С |
| **price_type** | object | Тип цены |
| `price_type.CS_id` | string | Идентификатор типа цены |
| `price_type.SD_id` | string | Серверный ID типа цены |
| `price_type.code_1C` | string | Код типа цены в 1С |
| **detail** | array | Массив товаров |
| `detail[].CS_id` | string | Идентификатор товара |
| `detail[].SD_id` | string | Серверный ID товара |
| `detail[].code_1C` | string | Код товара в 1С |
| `detail[].quantity` | float | Количество |
| `detail[].price` | float | Цена за единицу |
| `detail[].summa` | float | Сумма по позиции |

---

### 9.46. `getMovementBetweenFilial` — Перемещения между филиалами

**Описание:** Получение перемещений товаров между филиалами.

> ⚠️ Для этого метода **обязателен** `filial_id` в запросе.

**Фильтры:**

| Фильтр | Описание |
|--------|----------|
| `filter.period.date.from/to` | По дате перемещения |

**Запрос:**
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

**Ответ:**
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
                "comment": "Перемещение в Самарканд",
                "from_store": {
                    "CS_id": "F1-d0_1",
                    "SD_id": "d0_1",
                    "name": "Основной склад",
                    "code_1C": "WH001"
                },
                "to_filial": {
                    "CS_id": "2",
                    "SD_id": "2",
                    "name": "Самарканд",
                    "domain": "samarkand.example.com"
                },
                "to_store": {
                    "CS_id": "F2-d0_1",
                    "SD_id": "d0_1",
                    "name": "Склад Самарканд",
                    "code_1C": "WH001-S"
                },
                "shipper": {
                    "CS_id": "1",
                    "SD_id": "1",
                    "name": "ООО Поставщик",
                    "code_1C": "SHIP001"
                },
                "priceType": {
                    "CS_id": "d0_1",
                    "SD_id": "d0_1",
                    "name": "Розничная",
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Внешний идентификатор (с префиксом) |
| `SD_id` | string | Серверный ID |
| `code_1C` | string | Код в 1С |
| `date` | string | Дата и время перемещения |
| `count` | integer | Количество товаров |
| `amount` | float | Общая сумма |
| `comment` | string | Комментарий |
| **from_store** | object | Склад-отправитель |
| `from_store.CS_id` | string | Идентификатор склада |
| `from_store.SD_id` | string | Серверный ID склада |
| `from_store.name` | string | Название склада |
| `from_store.code_1C` | string | Код склада в 1С |
| **to_filial** | object | Филиал-получатель |
| `to_filial.CS_id` | string | Идентификатор филиала |
| `to_filial.SD_id` | string | Серверный ID филиала |
| `to_filial.name` | string | Название филиала |
| `to_filial.domain` | string | Домен филиала |
| **to_store** | object | Склад-получатель в целевом филиале |
| `to_store.CS_id` | string | Идентификатор склада |
| `to_store.SD_id` | string | Серверный ID склада |
| `to_store.name` | string | Название склада |
| `to_store.code_1C` | string | Код склада в 1С |
| **shipper** | object | Поставщик |
| `shipper.CS_id` | string | Идентификатор поставщика |
| `shipper.SD_id` | string | Серверный ID поставщика |
| `shipper.name` | string | Название поставщика |
| `shipper.code_1C` | string | Код поставщика в 1С |
| **priceType** | object | Тип цены |
| `priceType.CS_id` | string | Идентификатор типа цены |
| `priceType.SD_id` | string | Серверный ID типа цены |
| `priceType.name` | string | Название типа цены |
| `priceType.code_1C` | string | Код типа цены в 1С |
| **detail** | array | Массив товаров |
| `detail[].CS_id` | string | Идентификатор товара |
| `detail[].SD_id` | string | Серверный ID товара |
| `detail[].code_1C` | string | Код товара в 1С |
| `detail[].quantity` | float | Количество |
| `detail[].price` | float | Цена за единицу |

---

### 9.47. `getTag` — Теги

**Описание:** Получение списка тегов.

**Запрос:**
```json
{
    "method": "getTag",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Ответ:**
```json
{
    "status": true,
    "result": {
        "data": [
            {
                "id": 1,
                "name": "Опт",
                "type": 2,
                "type_name": "Клиент",
                "active": "Y"
            },
            {
                "id": 2,
                "name": "Розница",
                "type": 1,
                "type_name": "Заказ",
                "active": "N"
            }
        ]
    }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | integer | Идентификатор тега |
| `name` | string | Название тега |
| `type` | integer | К чему относится тег: `0` — глобальный, `1` — заказ, `2` — клиент |
| `type_name` | string | Название типа: `Глобальный`, `Заказ`, `Клиент` |
| `active` | string | Активность: `Y` — активен, `N` — неактивен |

---

### 9.48. `getMovementFilialStatus` — Статусы межфилиальных перемещений

**Описание:** Получение списка межфилиальных перемещений с их текущим статусом. В отличие от `getMovementBetweenFilial` (который возвращает состав перемещения), этот метод возвращает статус движения между филиалом-отправителем и филиалом-получателем.

> ⚠️ Для этого метода **обязателен** `filial_id` в запросе. Если он не указан — возвращается ошибка `400` с сообщением `Для этого метода требуется filial_id`.

**Фильтры:**

| Фильтр | Описание |
|--------|----------|
| `filter.period.date.from/to` | По дате перемещения (формат `Y-m-d`) |

**Ограничения:** поддерживаются `limit` и `page` (постраничный вывод).

**Запрос:**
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

**Ответ:**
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
                    "name": "Ташкент",
                    "filial_id": "FIL001"
                },
                "to_filial": {
                    "id": 2,
                    "name": "Самарканд",
                    "filial_id": "FIL002"
                },
                "status": "approved",
                "comment": "Перемещение в Самарканд"
            }
        ]
    },
    "pagination": { "limit": 50, "total": 12, "page": 1 }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Внешний идентификатор перемещения (с префиксом) |
| `SD_id` | string | Серверный ID перемещения |
| `code_1C` | string | Код перемещения в 1С |
| **from_filial** | object | Филиал-отправитель |
| `from_filial.id` | integer | ID филиала |
| `from_filial.name` | string | Название филиала |
| `from_filial.filial_id` | string | Код филиала |
| **to_filial** | object | Филиал-получатель |
| `to_filial.id` | integer | ID филиала |
| `to_filial.name` | string | Название филиала |
| `to_filial.filial_id` | string | Код филиала |
| `status` | string | Статус перемещения (см. таблицу ниже) |
| `comment` | string | Комментарий |

**Статусы перемещения (`status`):**

| Значение | Описание |
|----------|----------|
| `draft` | Черновик |
| `pending` | Отправлено, ожидает подтверждения |
| `approved` | Подтверждено (создана закупка на стороне получателя) |
| `rejected` | Отклонено |
| `cancel` | Отменено |

**Ошибки:**

| Ошибка | Код | Причина |
|--------|-----|---------|
| `Для этого метода требуется filial_id` | 400 | В запросе не указан `filial.filial_id` |
| `Дата начала должна быть меньше даты конца` | 400 | `from` больше `to` |
| `` Дата должна быть в формате `Y-m-d` `` | 400 | Неверный формат даты в фильтре периода |

---

### 9.49. `getAgentLastTime` — Последние координаты агентов

**Описание:** Получение времени последней GPS-записи по каждому агенту. Для каждого агента возвращается время последней записи в журнале GPS (`LAST_TIME`) и одна из координат агента из журнала (учитываются только записи с положительными `LAT` и `LON`; координата может не совпадать с самой последней записью).

**Запрос:**
```json
{
    "method": "getAgentLastTime",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Ответ:**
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `AGENT_ID` | string | Идентификатор агента |
| `LAT` | string | Широта координаты агента |
| `LON` | string | Долгота координаты агента |
| `LAST_TIME` | string | Дата и время последней GPS-записи агента |

> **Примечание:** Метод возвращает данные «как есть» из базы, поэтому числовые поля (`LAT`, `LON`) могут приходить строками — приводите их к нужному типу на стороне интегратора. Имена полей возвращаются в верхнем регистре без изменений.

---

### 9.50. `getSubstatus` — Справочник дополнительных статусов

**Описание:** Получение справочника дополнительных статусов заказов. Дополнительный статус — это уточнение основного статуса заказа: каждый дополнительный статус относится ровно к одному основному статусу (1–5). У заказа может быть не более одного дополнительного статуса; изменение дополнительного статуса никогда не меняет основной статус заказа. Пагинации нет — справочник возвращается целиком.

**Запрос:**
```json
{
    "method": "getSubstatus",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Ответ:**
```json
{
    "status": true,
    "result": {
        "substatus": [
            {
                "id": 11,
                "name": "В обработке",
                "parent_status": 1
            },
            {
                "id": 12,
                "name": "Готов к отгрузке",
                "parent_status": 1
            }
        ]
    }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | integer | Идентификатор дополнительного статуса |
| `name` | string | Название дополнительного статуса |
| `parent_status` | integer | Основной статус заказа, к которому относится дополнительный статус (1 — новый, 2 — отправлен, 3 — доставлен, 4 — возврат, 5 — отменён) |

> **Как определить, какие значения доступны конкретному заказу:**
> 1. Возьмите основной статус заказа (`status`) и его текущее поле `additionalStatus` из [`getOrder`](04-get-orders.md#926-getorder--заказы).
> 2. Установить можно любой дополнительный статус, у которого `parent_status` совпадает с основным статусом заказа, — независимо от того, какой дополнительный статус установлен у заказа сейчас (и установлен ли вообще).
> 3. Значение `0` («снять дополнительный статус», оставить заказ без него) доступно всегда.
> 4. Повторная установка уже установленного значения — идемпотентная операция: [`setSubstatus`](08-set-warehouse-orders.md#127-setsubstatus--изменить-дополнительный-статус-заказа) вернёт успех, не изменяя заказ.

> **Примечание:** установить или снять дополнительный статус заказа можно методом [`setSubstatus`](08-set-warehouse-orders.md#127-setsubstatus--изменить-дополнительный-статус-заказа); история изменений доступна через [`getSubstatusLog`](#951-getsubstatuslog--история-изменений-дополнительных-статусов); в ответе [`getOrder`](04-get-orders.md#926-getorder--заказы) дополнительный статус возвращается в поле `additionalStatus`.

---

### 9.51. `getSubstatusLog` — История изменений дополнительных статусов

**Описание:** Получение истории изменений дополнительных статусов заказов. Поддерживается стандартная пагинация. Оба фильтра необязательны и могут комбинироваться; без фильтров возвращается вся история.

**Фильтры:**

| Фильтр | Описание |
|--------|----------|
| `filter.order` | По конкретному заказу (`CS_id` / `SD_id` / `code_1C`) |
| `filter.period.dateUpdate.from/to` | По дате изменения |

**Запрос:**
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

**Ответ:**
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
                    "name": "В обработке"
                },
                "newAdditionalStatus": null,
                "date": "2026-08-26 10:12:33",
                "user": {
                    "SD_id": "user_1",
                    "login": "integrator",
                    "name": "Интегратор 1С"
                }
            }
        ]
    },
    "pagination": { "limit": 100, "total": 25, "page": 1 }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| **order** | object | Заказ, у которого изменился дополнительный статус |
| `order.CS_id` | string | Внешний идентификатор заказа |
| `order.SD_id` | string | Внутренний идентификатор заказа в SalesDoc |
| `order.code_1C` | string | Код заказа в 1С |
| `oldAdditionalStatus` | object\|null | Дополнительный статус до изменения (`{id, name}`); `null`, если дополнительный статус не был установлен |
| `newAdditionalStatus` | object\|null | Дополнительный статус после изменения (`{id, name}`); `null`, если дополнительный статус был снят |
| `date` | string | Дата и время изменения (`YYYY-MM-DD HH:MM:SS`) |
| `user` | object\|null | Пользователь, выполнивший изменение (`SD_id`, `login`, `name`); `null`, если пользователь неизвестен |

> **Примечание:** если основной статус заказа меняется, а текущий дополнительный статус не относится к новому основному статусу, дополнительный статус снимается автоматически. Такое изменение тоже попадает в историю — как строка с `newAdditionalStatus: null`.

---

### 9.52. `getClientClass` — Классы клиентов

**Описание:** Получение списка классов клиентов с сортировкой по `sort`, затем по `name`. Класс конкретного клиента возвращает [`getClient`](02-get-references.md#910-getclient--клиенты) в поле `clientClass`.

**Фильтры:**

| Фильтр | Значения | Описание |
|--------|----------|----------|
| `filter.clientClass.CS_id` / `SD_id` / `code_1C` | строка или массив строк | Конкретные классы. Если передано несколько идентификаторов, используется только первый в порядке `CS_id`, `SD_id`, `code_1C` |
| `filter.clientClass.active` | `Y`, `N` | По активности |

**Запрос:**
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

**Ответ:**
```json
{
    "status": true,
    "result": {
        "clientClass": [
            {
                "CS_id": "1",
                "SD_id": "1",
                "code_1C": "CLS001",
                "name": "Класс A",
                "description": null,
                "active": "Y",
                "sort": 100
            }
        ]
    },
    "pagination": { "limit": 100, "total": 3, "page": 1 }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Идентификатор (без префикса филиала, совпадает с `SD_id`) |
| `SD_id` | string | Серверный ID |
| `code_1C` | string\|null | Код в 1С |
| `name` | string | Название класса клиента |
| `description` | null | Зарезервировано, всегда `null` |
| `active` | string | Активность: `Y` — активен, `N` — неактивен |
| `sort` | integer | Порядок сортировки |

---

### 9.53. `getCashboxDisplacement` — Перемещения между кассами

**Описание:** Получение перемещений денег между кассами, в том числе с конвертацией валюты.

**Фильтры:**

| Фильтр | Описание |
|--------|----------|
| `filter.date.from` | Начало периода, `YYYY-MM-DD` (включительно, с `00:00:00`) |
| `filter.date.to` | Конец периода, `YYYY-MM-DD` (включительно, по `23:59:59`) |
| `filter.dateType` | По какой дате применяется период: `date` — дата перемещения (по умолчанию), `created_at` — дата создания записи |

> Любую из границ можно не указывать. Без `from` и `to` возвращаются все перемещения постранично, а `dateType` игнорируется.

**Запрос:**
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

**Ответ:**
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
                "comment": "Инкассация",
                "date": "2025-06-15 00:00:00",
                "created_at": "2025-06-15 09:10:00",
                "cashboxFrom": {
                    "CS_id": "F1-1",
                    "SD_id": "1",
                    "name": "Основная касса",
                    "code_1C": null
                },
                "cashboxTo": {
                    "CS_id": "F1-2",
                    "SD_id": "2",
                    "name": "Валютная касса",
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Внешний идентификатор (с префиксом филиала) |
| `SD_id` | string | Серверный ID |
| `code_1C` | null | Всегда `null`: у перемещений нет кода 1С |
| `summaFrom` | float | Сумма, списанная из кассы-источника, в `currencyFrom` |
| `summaTo` | float | Сумма, зачисленная в кассу-получатель, в `currencyTo` |
| `exchangeRate` | float | Курс, по которому выполнено перемещение |
| `status` | string | `active` — действующее, `cancelled` — отменено в SalesDoc |
| `comment` | string\|null | Комментарий |
| `date` | string | Дата перемещения |
| `created_at` | string | Дата и время создания записи |
| **cashboxFrom** / **cashboxTo** | object | Касса-источник / касса-получатель (`CS_id`, `SD_id`, `name`; `code_1C` всегда `null`) |
| **currencyFrom** / **currencyTo** | object | Тип оплаты списанной / зачисленной суммы (`CS_id`, `SD_id`, `code_1C`) |

> **Отменённые перемещения** остаются в ответе со `status: "cancelled"`. Сторнируйте их на своей стороне.

> **Не посчитайте деньги дважды.** Каждое действующее перемещение создаёт также две записи в [`getConsumption`](05-get-finance.md#930-getconsumption--расход--приход): расход и приход. У них `category_parent.code_1C` = `sc4cd`, а `category_child.code_1C` = `sc4cd0` (расход) или `sc4cd1` (приход). Если вы загружаете оба метода, пропускайте эти записи в одном из них. При отмене перемещения обе записи удаляются из `getConsumption`.

**Ошибки валидации:**

| `error.message` | Причина |
|-----------------|---------|
| `Invalid date format` | `filter.date.from` или `filter.date.to` — не дата |
| `Invalid date type` | `filter.dateType` не равен `date` или `created_at` |

---

### 9.54. `getAudioSettings` — Настройки аудиозаписи визитов

**Описание:** Получение режима аудиозаписи визитов: общего для компании и действующего для каждого активного агента. Изменить режим можно методом [`setAudioSettings`](09-finance-photo-extra.md#156-setaudiosettings--изменить-настройки-аудиозаписи-визитов).

**Режимы записи:**

| Режим | Описание |
|-------|----------|
| `off` | Запись выключена (по умолчанию) |
| `optional` | Запись включена, необязательна |
| `required` | Запись включена и обязательна |

**Запрос:**
```json
{
    "method": "getAudioSettings",
    "auth": { "userId": "d0_1", "token": "..." }
}
```

**Ответ:**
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `company.mode` | string | Общий режим компании |
| **agent** | array | Все активные агенты |
| `agent[].CS_id` | string | Внешний идентификатор агента (с префиксом) |
| `agent[].SD_id` | string | Серверный ID агента |
| `agent[].code_1C` | string\|null | Код агента в 1С |
| `agent[].mode` | string | Режим, действующий для агента |
| `agent[].source` | string | Откуда взят режим: `agent` — собственная настройка агента, `company` — общий режим компании |

> Метод всегда возвращает всех активных агентов. `params.limit` и `params.page` не действуют, блок `pagination` не учитывайте.

---

### 9.55. `getAudioRecords` — Аудиозаписи визитов

**Описание:** Получение списка аудиозаписей визитов (только метаданные), сначала новые. Само аудио можно получить методом [`getAudioFile`](#956-getaudiofile--ссылка-на-аудиозапись).

> **Важно:** фильтры передаются в `data`, а не в `params.filter`.

**Фильтры (`data`), все необязательные:**

| Фильтр | Тип | Описание |
|--------|-----|----------|
| `date_from` | string | Записано начиная с этой даты (`YYYY-MM-DD` или `YYYY-MM-DD HH:MM:SS`) |
| `date_to` | string | Записано по эту дату. Дата без времени включает весь день |
| `agent_id` | string | `SD_id` агента |
| `client_id` | string | `SD_id` клиента |
| `visit_id` | string | Идентификатор визита из мобильного приложения (`visit_id` в ответе) |
| `recording_id` | string | Идентификатор записи |
| `has_file` | bool | `true` — аудио доступно, `false` — аудио удалено |
| `duration_from` | int | Минимальная длительность, миллисекунды |
| `duration_to` | int | Максимальная длительность, миллисекунды |

> Период применяется ко времени начала записи, а не ко времени загрузки. Значение, которое не является датой, игнорируется без ошибки.

**Пагинация:** стандартная, `params.limit` и `params.page`.

**Запрос:**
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

**Ответ:**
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `recording_id` | string | Идентификатор записи. Может повторяться: одна запись может состоять из нескольких фрагментов |
| `visit_id` | string\|null | Идентификатор визита из мобильного приложения |
| **agent** | object | Агент (`SD_id`, `CS_id`) |
| **client** | object | Клиент (`SD_id`, `CS_id`) |
| `start_time` | string\|null | Время начала записи |
| `duration_ms` | integer | Длительность, миллисекунды |
| `size` | integer | Размер файла, байты |
| `stop_reason` | string\|null | Почему запись остановлена: `visit_end` — визит завершён, `max_duration` — достигнута максимальная длительность, `interrupted` — запись прервана |
| `uploaded_at` | string | Дата и время загрузки |
| `available` | string | `Y` — аудио доступно, `N` — аудио удалено |
| `deleted_at` | string\|null | Когда аудио удалено |

---

### 9.56. `getAudioFile` — Ссылка на аудиозапись

**Описание:** Получение временной ссылки для скачивания одной аудиозаписи визита. Идентификатор записи возвращает [`getAudioRecords`](#955-getaudiorecords--аудиозаписи-визитов).

**Запрос:**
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

**Поля запроса (`data`):**

| Поле | Тип | Обязательное | Описание |
|------|-----|:---:|----------|
| `recording_id` | string | ✅ | Идентификатор записи |
| `agent_id` | string | ❌ | `SD_id` агента |
| `start_time` | string | ❌ | Время начала фрагмента, точно как в ответе `getAudioRecords` |

> Одному `recording_id` может соответствовать несколько фрагментов; возвращается самый новый. Чтобы получить конкретный фрагмент, передайте также `agent_id` и `start_time`.

**Ответ (аудио доступно):**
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

**Ответ (аудио удалено):**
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `recording_id` | string | Идентификатор записи |
| `available` | string | `Y` — аудио доступно, `N` — аудио удалено |
| `url` | string | Временная ссылка для скачивания. Только при `available` = `Y` |
| `expires_in` | integer | Срок действия ссылки, секунды (300). Только при `available` = `Y` |
| `size` | integer | Размер файла, байты. Только при `available` = `Y` |
| `content_type` | string | Тип файла, `audio/aac`. Только при `available` = `Y` |
| `deleted_at` | string | Когда аудио удалено. Только при `available` = `N` |

> **Не сохраняйте ссылку.** Через 5 минут она перестаёт работать. Храните `recording_id` и запрашивайте новую ссылку, когда она нужна.

**Ошибки:**

| `error.code` | `error.message` | Причина |
|:---:|-----------------|---------|
| 404 | `Recording not found` | Такой записи нет или не передан `recording_id` |
| 503 | `Audio storage unavailable` | Хранилище аудио временно недоступно. Повторите запрос позже |

---

[← Назад к оглавлению](README.md) | [Далее: SET-методы — Справочники →](07-set-references.md)

