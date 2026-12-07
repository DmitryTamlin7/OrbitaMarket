# Валидация и запросы на изменение

## CR-1. Отмена заказа до оплаты

**Статус:** предложено (вариант 1Б, без реализации в lab-5)  
**Требование:** FR-8  
**Сценарий:** UC-8  
**Issue:** https://github.com/DmitryTamlin7/OrbitaMarket/issues/20

---

### 1. Что затронуто

| Артефакт | Влияние |
|----------|---------|
| FR-8 | Новое поведение: отмена до оплаты |
| FR-1, FR-6 | Жизненный цикл заказа: новый переход `PENDING_PAYMENT` → `CANCELLED` |
| UC-8 | Появляется полный пользовательский сценарий отмены |
| Контракт ЛР3 (`POST /api/v1/orders`) | **Не меняется** — это другая операция. Потребуется **новый** контракт: например `POST /api/v1/orders/{id}/cancel` или `DELETE /api/v1/orders/{id}` |
| State-диаграмма Order | Добавить состояние `CANCELLED` и переход из `PENDING_PAYMENT` |
| NFR-3 (идемпотентность) | Нужно правило: повтор / опоздавшее `payment-completed` не переводит `CANCELLED` в `PAID` |

**Контракт create order** из `docs/interface-contract.md` описывает только создание. Для CR-1 он не обновляется; добавляется отдельная операция отмены.

---

### 2. Путь по коду (текущая архитектура)

```
Клиент → API Gateway → Order Service → Orders DB
↓
Outbox / Kafka → Payments Service → Payments DB
↓
payment-completed / payment-failed → Order Service (статус PAID / FAILED)
```

**Задействованные места (потребуют изменений при реализации):**

| Компонент | Файлы / зона ответственности | Изменение при реализации CR |
|-----------|------------------------------|-----------------------------|
| API Gateway | маршруты `/api/v1/orders/**` | Новый route на cancel |
| Order Service | контроллер заказов | Новый endpoint cancel |
| Order Service | `OrderService` | Метод отмены: проверка владельца, статуса, `status = CANCELLED` |
| Order entity / enum | `OrderStatus` | Значение `CANCELLED` (если ещё нет) |
| Kafka listeners | `processPaymentCompletion` / `processPaymentFailure` | Не менять статус, если уже `CANCELLED` |
| Тесты | `OrderServiceTest` | Кейсы: успех отмены, отмена чужого заказа, отмена уже PAID |

Схема: см. `docs/03-architecture.md` (CR-1).

---

### 3. Два способа реализации

**Способ A — мягкая отмена (флаг/статус в той же таблице orders)**  
- Добавить статус `CANCELLED`.  
- Endpoint проверяет: `userId` совпадает, статус `PENDING_PAYMENT` → `CANCELLED`.  
- Слушатели оплаты игнорируют события для `CANCELLED`.  

*Плюсы:* просто, номер/`orderId` сохраняется, история на месте.  
*Минусы:* гонка с Kafka (событие оплаты может прийти почти одновременно с отменой).

**Способ B — отдельная «корзина отмен» / запрет публикации**  
- При отмене писать в Outbox событие «cancel payment» или удалять/помечать outbox-событие.  
- Payments не списывает, если пришло cancel.  

*Плюсы:* меньше гонок на стороне биллинга.  
*Минусы:* сложнее, нужна синхронизация Outbox/Kafka, больше точек отказа.

**Выбор для будущей реализации: способ A**  
Причины: в проекте уже статусная машина и идемпотентность по `orderId` / статусу; минимальный diff; соответствует формулировке FR-8 («статус CANCELLED, средства не списываются»). Гонку закрываем проверкой статуса в `processPaymentCompletion` / `processPaymentFailure`.

---

### 4. Критерий приёмки (для реализации в следующей версии)

**Успех**  
- Исходное: у пользователя есть заказ в `PENDING_PAYMENT`, созданный им.  
- Действие: `POST /api/v1/orders/{orderId}/cancel` с заголовком `X-User-Id` владельца.  
- Результат: `200` (или `204`), у заказа статус `CANCELLED`, баланс не уменьшился, повторная оплата по этому `orderId` не переводит заказ в `PAID`.

**Ошибка**  
- Исходное: заказ уже `PAID` (или чужой `userId`).  
- Действие: тот же cancel.  
- Результат: `409` / `403` / `404` (зафиксировать в контракте), статус не меняется.

**Тесты**  
- Повторить: `createOrder_Success`, `processPaymentCompletion_Success`.  
- Добавить: `cancelOrder_Pending_Success`, `cancelOrder_AlreadyPaid_Rejected`, `processPaymentCompletion_WhenCancelled_DoesNothing`.

---

### 5. Что проверяем

Свойство, которое CR затронет: **жизненный цикл заказа до появления CANCELLED** — после создания статус `PENDING_PAYMENT`, оплата переводит только в `PAID` или `FAILED`, «отмены» в API нет.

Протокол: `docs/04-testing.md`.
