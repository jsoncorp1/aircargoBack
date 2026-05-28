# Batches Module — API Spec
> Aircargo SDD — Module 08

---

## New Enums

```typescript
enum TransportType {
  AIR     = 'air',        // avión
  GROUND  = 'ground',     // flota terrestre
  TRAIN   = 'train'       // tren
}

enum BatchStatus {
  OPEN        = 'open',         // en preparación, agregando shipments
  DISPATCHED  = 'dispatched',   // despachado desde origen
  RECEIVED    = 'received',     // recibido completamente en destino
  PARTIAL     = 'partial'       // recibido con discrepancias
}

enum ShipmentReceptionStatus {
  PENDING             = 'pending',              // aún no revisado
  RECEIVED            = 'received',             // llegó completo
  PARTIALLY_RECEIVED  = 'partially_received',   // llegó incompleto
  LOST                = 'lost'                  // no llegó
}
```

---

## POST /batches

```yaml
description: Creates a new batch grouping shipments for dispatch
access: private
roles: JEFE_OP, SECRETARIA

request:
  headers:
    Authorization: Bearer <token>
  body:
    originCity: string            — required
    destinationCity: string       — required
    transportType: TransportType  — required
    weight: number                — required, min 0.1 (kg)
    shipmentIds: string[]         — required, min 1 UUID

responses:
  201:
    id: string
    batchNumber: number           # autoincremental
    originCity: string
    destinationCity: string
    transportType: TransportType
    weight: number
    status: BatchStatus           # OPEN by default
    shipments:
      - id: string
        senderName: string
        recipientName: string
        destinationCity: string
        weight: number
        quantity: number
        description: string
        receptionStatus: ShipmentReceptionStatus  # PENDING by default
    dispatchedAt: null
    dispatchedBy: null
    receivedAt: null
    receivedBy: null
    createdAt: Date
    createdBy: string

  400:
    error: "validation error"
    message: string[]

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "shipment not found: {id}"

  409:
    error: "shipment already in a batch: {id}"

  422:
    error: "shipment is not ready for batching — current status: {status}"

business rules:
  - solo JEFE_OP y SECRETARIA pueden crear batches
  - batchNumber es autoincremental, gestionado por el sistema
  - status es OPEN por defecto al crear
  - todos los shipmentIds deben existir
  - todos los shipmentIds deben estar en status AT_CENTRAL_BRANCH
  - ningún shipmentId puede estar ya asignado a otro batch
  - al agregar los shipments al batch su status cambia a IN_PARCEL
  - receptionStatus de cada shipment es PENDING al crear
  - dispatchedAt, dispatchedBy, receivedAt, receivedBy son null al crear
  - createdBy se registra con el username del usuario autenticado
```

---

## GET /batches

```yaml
description: Returns paginated list of batches
access: private
roles: SUPER_ADMIN, ADMIN, JEFE_OP, SECRETARIA

request:
  headers:
    Authorization: Bearer <token>
  query:
    page: number                  — optional, default 1
    limit: number                 — optional, default 10
    status: BatchStatus           — optional, filter by status
    transportType: TransportType  — optional, filter by transport type
    originCity: string            — optional, filter by origin city
    destinationCity: string       — optional, filter by destination city
    search: string                — optional, search by batchNumber

responses:
  200:
    data:
      - id: string
        batchNumber: number
        originCity: string
        destinationCity: string
        transportType: TransportType
        weight: number
        status: BatchStatus
        totalShipments: number
        dispatchedAt: Date        # nullable
        dispatchedBy: string      # nullable
        receivedAt: Date          # nullable
        receivedBy: string        # nullable
        createdAt: Date
        createdBy: string
    meta:
      page: number
      limit: number
      total: number
      totalPages: number

  403:
    error: "forbidden — insufficient permissions"

business rules:
  - excluye registros con createdBy = 'system'
  - SUPER_ADMIN y ADMIN ven todos los batches
  - JEFE_OP y SECRETARIA ven batches de su branch
    tanto los que despacharon como los que deben recibir
  - la búsqueda por batchNumber es exacta o parcial
```

---

## GET /batches/:id

```yaml
description: Returns a single batch with full shipment detail
access: private
roles: SUPER_ADMIN, ADMIN, JEFE_OP, SECRETARIA

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    id: string
    batchNumber: number
    originCity: string
    destinationCity: string
    transportType: TransportType
    weight: number
    status: BatchStatus
    dispatchedAt: Date            # nullable
    dispatchedBy: string          # nullable
    receivedAt: Date              # nullable
    receivedBy: string            # nullable
    shipments:
      - id: string
        senderName: string
        recipientName: string
        recipientPhone: string
        destinationCity: string
        weight: number
        quantity: number
        description: string
        modality: ShipmentModality
        receptionStatus: ShipmentReceptionStatus
        expectedQuantity: number
        receivedQuantity: number  # nullable
        observations: string      # nullable
    createdAt: Date
    createdBy: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "batch not found"

business rules:
  - SUPER_ADMIN y ADMIN pueden ver cualquier batch
  - JEFE_OP y SECRETARIA solo pueden ver batches de su branch
  - el detalle de shipments incluye el estado de recepción
    de cada uno al momento de consultar
```

---

## PATCH /batches/:id/dispatch

```yaml
description: Dispatches a batch from origin branch
access: private
roles: JEFE_OP, SECRETARIA

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    id: string
    batchNumber: number
    status: BatchStatus           # DISPATCHED
    dispatchedAt: Date
    dispatchedBy: string
    updatedAt: Date
    updatedBy: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "batch not found"

  409:
    error: "batch cannot be dispatched — current status: {status}"

business rules:
  - solo JEFE_OP y SECRETARIA pueden despachar batches
  - el batch debe estar en status OPEN para poder despacharse
  - al despachar el status cambia a DISPATCHED
  - dispatchedAt se registra con la fecha y hora actual
  - dispatchedBy se registra con el username del usuario autenticado
  - todos los shipments del batch cambian a status IN_TRANSIT
  - updatedBy se registra con el username del usuario autenticado
```

---

## PATCH /batches/:id/receive

```yaml
description: Receives a batch at destination branch registering
             what arrived and what did not
access: private
roles: JEFE_OP, SECRETARIA

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID
  body:
    receptions:
      - shipmentId: string                        — required
        receptionStatus: ShipmentReceptionStatus  — required
        receivedQuantity: number                  — required if receptionStatus
                                                    is PARTIALLY_RECEIVED
        observations: string                      — optional

responses:
  200:
    id: string
    batchNumber: number
    status: BatchStatus           # RECEIVED or PARTIAL
    receivedAt: Date
    receivedBy: string
    shipments:
      - id: string
        senderName: string
        recipientName: string
        receptionStatus: ShipmentReceptionStatus
        expectedQuantity: number
        receivedQuantity: number
        observations: string
    updatedAt: Date
    updatedBy: string

  400:
    error: "validation error"
    message: string[]

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "batch not found"

  404:
    error: "shipment not found in batch: {id}"

  409:
    error: "batch cannot be received — current status: {status}"

business rules:
  - solo JEFE_OP y SECRETARIA pueden recibir batches
  - el batch debe estar en status DISPATCHED para poder recibirse
  - receptions debe incluir todos los shipments del batch
  - si receptionStatus = RECEIVED:
      - receivedQuantity = expectedQuantity automáticamente
  - si receptionStatus = PARTIALLY_RECEIVED:
      - receivedQuantity es obligatorio
      - receivedQuantity debe ser mayor a 0 y menor a expectedQuantity
  - si receptionStatus = LOST:
      - receivedQuantity = 0 automáticamente
  - si todos los shipments llegan con receptionStatus = RECEIVED:
      - batch status = RECEIVED
  - si al menos un shipment llega con receptionStatus
    PARTIALLY_RECEIVED o LOST:
      - batch status = PARTIAL
  - receivedAt se registra con la fecha y hora actual
  - receivedBy se registra con el username del usuario autenticado
  - shipments con receptionStatus = RECEIVED o PARTIALLY_RECEIVED
    cambian a status AT_DESTINATION_BRANCH
  - shipments con receptionStatus = LOST permanecen registrados
    con su receptionStatus = LOST para seguimiento
  - updatedBy se registra con el username del usuario autenticado
```

---

## GET /batches/:id/reception-report

```yaml
description: Returns the full reception report of a batch
             showing expected vs received per shipment
access: private
roles: SUPER_ADMIN, ADMIN, JEFE_OP, SECRETARIA

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    batchNumber: number
    originCity: string
    destinationCity: string
    transportType: TransportType
    status: BatchStatus
    dispatchedAt: Date
    dispatchedBy: string
    receivedAt: Date
    receivedBy: string
    summary:
      totalShipments: number
      totalReceived: number
      totalPartial: number
      totalLost: number
    shipments:
      - id: string
        senderName: string
        recipientName: string
        recipientPhone: string
        description: string
        modality: ShipmentModality
        receptionStatus: ShipmentReceptionStatus
        expectedQuantity: number
        receivedQuantity: number
        difference: number        # expectedQuantity - receivedQuantity
        observations: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "batch not found"

  422:
    error: "batch has not been received yet"

business rules:
  - el batch debe estar en status RECEIVED o PARTIAL
  - SUPER_ADMIN y ADMIN pueden ver cualquier reporte
  - JEFE_OP y SECRETARIA solo pueden ver reportes de su branch
  - difference = expectedQuantity - receivedQuantity
  - difference > 0 indica pérdida o llegada incompleta
```

---

## Batch Status Flow

```
OPEN
  └─→ DISPATCHED  (PATCH /batches/:id/dispatch)
        ├─→ RECEIVED  (todos los shipments llegaron completos)
        └─→ PARTIAL   (al menos uno llegó incompleto o se perdió)
```

---

## Shipment Status Impact from Batch Operations

```yaml
POST /batches (create):
  shipments included → IN_PARCEL

PATCH /batches/:id/dispatch:
  all shipments in batch → IN_TRANSIT

PATCH /batches/:id/receive:
  receptionStatus = RECEIVED → AT_DESTINATION_BRANCH
  receptionStatus = PARTIALLY_RECEIVED → AT_DESTINATION_BRANCH
  receptionStatus = LOST → remains with receptionStatus LOST (no status change)
```
