# Архитектура: влияние CR-1

## Схема затронутых компонентов (отмена заказа)

```text
                    ┌─────────────┐
                    │  Пользователь│
                    └──────┬──────┘
                           │ HTTPS + X-User-Id
                    ┌──────▼──────┐
                    │ API Gateway │  ← новый route cancel (будущее)
                    └──────┬──────┘
                           │
              ┌────────────▼────────────┐
              │     Order Service        │
              │  • createOrder           │
              │  • getOrders / getStatus │
              │  • cancelOrder [NEW]     │  ← изменение
              │  • processPayment*       │  ← усилить идемпотентность
              └─────┬─────────────┬──────┘
                    │             │
              ┌─────▼─────┐ ┌─────▼─────┐
              │ Orders DB │ │   Kafka   │
              │ status    │ │ payment-* │
              └───────────┘ └─────┬─────┘
                                  │
                          ┌───────▼────────┐
                          │ Payments Service│
                          └───────┬────────┘
                                  │
                          ┌───────▼────────┐
                          │  Payments DB   │
                          └────────────────┘
```

## Файлы / зоны (ориентир)

| Зона | Роль сейчас | При реализации CR-1 |
|------|-------------|---------------------|
| `api-gateway` routes | Прокси orders/payments | + маршрут cancel |
| `order-service` controller | CRUD/статус заказов | + endpoint cancel |
| `OrderService` | create, payment callbacks | + `cancelOrder`, guard в payment callbacks |
| `OrderStatus` | PENDING / PAID / FAILED | + `CANCELLED` |
| `OrderServiceTest` | create + payment | + тесты отмены |

Диаграммы последовательности создания/оплаты из ЛР2 (`04-sequence-success`, `05-sequence-error`) остаются; для cancel позже добавляется отдельная sequence.

