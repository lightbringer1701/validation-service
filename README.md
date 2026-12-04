# validation-service

Stage-сервис, который проверяет входные данные по версии validation-модели из
Model Registry. Он не выбирает pipeline и не меняет порядок stages — это
ответственность pipeline-router.

## Kafka-контракт

| Поток | Топик | Key |
|---|---|---|
| Вход | `stage.validation` | `stageExecutionId` |
| Успех | `pipeline.outcoming` | исходный `stageExecutionId` |
| Ошибка | `pipeline.failed` | исходный `stageExecutionId` |

На входе и выходе используется `OutcomingPayload`. Сервис обязан сохранять
`traceId`, `meta`, `data` и Kafka key. При исключении отправляется
`FailedPayload`; router по его key завершает pipeline и, если запрошен reply,
передаёт ошибку facade.

## Модель валидации

Router указывает `schemaId` и `schemaVersion`. Сервис запрашивает:

```text
GET /api/v1/validations/{schemaId}/versions/{schemaVersion}
```

Validation-модель — JSON Schema/набор правил, применяемых к `data`. Она должна
быть неизменяемой для своей revision. Новое правило создаётся как новая
документная версия и подключается новым pipeline revision.

## Конфигурация

Сервис использует Spring Cloud Stream function `processing`.

- local: Kafka `localhost:9093`, Model Registry `http://localhost:3001`,
  порт `22010`;
- docker: Kafka `kafka:9092`, Model Registry `http://model-registry:8080`,
  порт `8080`.

Bindings `processing-in-0`, `processing-out-0`, `failed-out-0` соответственно
привязаны к входному, успешному и ошибочному топикам.

## Сборка

Требуются JDK 25 и Maven credentials для GitHub Packages.

```bash
./mvnw clean verify
./mvnw spring-boot:run
```

В Docker используется профиль `docker`.
