# Shipments Module — API Spec
> Aircargo SDD — Module 07

---

## POST /shipments

```yaml
description: Creates a new shipment
access: private
roles: PROVEEDOR

request:
  headers:
    Authorization: Bearer <token>
  body:
    type: ShipmentType              — required (DIRECT | FROM_STOCK)

    # remitente
    originDepartment: Department    — required
    senderName: string              — required
    senderSignature: string         — required, URL or path

    # contenido
    quantity: number                — required, min 1
    description: string             — required if type = DIRECT
    weight: number                  — required, min 0.1 (kg)
    volume: number                  — required, min 0.1 (m³)

    # tipo de servicio
    modality: ShipmentModality      — required (EXPRESS | NORMAL)

    # destinatario
    destinationCity: string         — required
    recipientName: string           — required
    recipientPhone: string          — required
    observations: string            — optional

    # entrega
    deliveryDate: Date              — required
    deliveryTime: string            — required, format HH:mm
    seal: string                    — optional

    # detalle — solo para FROM_STOCK
    details:
      - productId: string           — required if type = FROM_STOCK
        quantity: number            — required if type = FROM_STOCK, min 1

responses:
  201:
    id: string
    type: ShipmentType
    modality: ShipmentModality
    status: ShipmentStatus          # CREATED by default
    originDepartment: Department
    senderName: string
    senderSignature: string
    quantity: number
    description: string
    weight: number
    volume: number
    destinationCity: string
    recipientName: string
    recipientPhone: string
    observations: string
    deliveryDate: Date
    deliveryTime: string
    seal: string
    supplier:
      id: string
      businessName: string
    details:                        # only for FROM_STOCK
      - product:
          id: string
          name: string
        quantity: number
    batch: null
    conductor: null
    createdAt: Date
    createdBy: string

  400:
    error: "validation error"
    message: string[]

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "product not found"

  409:
    error: "insufficient stock for product: {productName}"

  422:
    error: "product does not belong to your supplier"

business rules:
  - solo PROVEEDOR puede crear shipments
  - el supplier se obtiene automáticamente del token JWT
  - status es CREATED por defecto al crear
  - si type = DIRECT:
      - description es obligatorio
      - details no se envía ni se procesa
  - si type = FROM_STOCK:
      - details es obligatorio y debe tener al menos 1 item
      - description se puede omitir, se genera automáticamente
        a partir de los nombres de los productos seleccionados
      - cada productId debe pertenecer al supplier del usuario autenticado
      - cada productId debe existir y estar activo
      - la quantity de cada detail no puede superar el stock disponible
      - al crear el shipment se descuenta el stock de cada producto
        stock = stock - quantity por cada detail
  - batch es null al crear
  - conductor es null al crear
  - createdBy se registra con el username del usuario autenticado
```

---

## GET /shipments

```yaml
description: Returns paginated list of shipments
access: private
roles: PROVEEDOR, SUPER_ADMIN, ADMIN, JEFE_OP, SECRETARIA, CONDUCTOR

request:
  headers:
    Authorization: Bearer <token>
  query:
    page: number                  — optional, default 1
    limit: number                 — optional, default 10
    status: ShipmentStatus        — optional, filter by status
    type: ShipmentType            — optional, filter by type
    modality: ShipmentModality    — optional, filter by modality
    search: string                — optional, search by senderName, recipientName
    supplierId: string            — optional, only SUPER_ADMIN, ADMIN
    originDepartment: Department  — optional
    destinationCity: string       — optional

responses:
  200:
    data:
      - id: string
        type: ShipmentType
        modality: ShipmentModality
        status: ShipmentStatus
        originDepartment: Department
        senderName: string
        weight: number
        destinationCity: string
        recipientName: string
        recipientPhone: string
        deliveryDate: Date
        supplier:
          id: string
          businessName: string
        batch:                    # nullable
          id: string
          batchNumber: number
        conductor:                # nullable
          id: string
          firstName: string
          lastName: string
        createdAt: Date
    meta:
      page: number
      limit: number
      total: number
      totalPages: number

  403:
    error: "forbidden — insufficient permissions"

business rules:
  - excluye registros con createdBy = 'system'
  - PROVEEDOR solo ve sus propios shipments
    filtrados automáticamente por su supplierId del token
  - SUPER_ADMIN y ADMIN ven todos los shipments
  - JEFE_OP y SECRETARIA ven solo shipments de su branch
    es decir shipments en status AT_CENTRAL_BRANCH,
    IN_PARCEL, AT_DESTINATION_BRANCH o ASSIGNED_TO_DRIVER
    que correspondan a su branch
  - CONDUCTOR solo ve shipments con status ASSIGNED_TO_DRIVER
    asignados a él
  - si PROVEEDOR intenta filtrar por supplierId retorna 403
  - la búsqueda por search es case insensitive
```

---

## GET /shipments/:id

```yaml
description: Returns a single shipment with full detail
access: private
roles: PROVEEDOR, SUPER_ADMIN, ADMIN, JEFE_OP, SECRETARIA, CONDUCTOR

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    id: string
    type: ShipmentType
    modality: ShipmentModality
    status: ShipmentStatus
    originDepartment: Department
    senderName: string
    senderSignature: string
    quantity: number
    description: string
    weight: number
    volume: number
    destinationCity: string
    recipientName: string
    recipientPhone: string
    observations: string
    deliveryDate: Date
    deliveryTime: string
    seal: string
    supplier:
      id: string
      businessName: string
    details:
      - product:
          id: string
          name: string
          description: string
        quantity: number
    batch:                        # nullable
      id: string
      batchNumber: number
      originCity: string
      destinationCity: string
      transportType: TransportType
    conductor:                    # nullable
      id: string
      firstName: string
      lastName: string
      phone: string
    createdAt: Date
    createdBy: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "shipment not found"

business rules:
  - PROVEEDOR solo puede ver sus propios shipments
  - CONDUCTOR solo puede ver shipments asignados a él
  - JEFE_OP y SECRETARIA solo pueden ver shipments de su branch
  - SUPER_ADMIN y ADMIN pueden ver cualquier shipment
```

---

## PATCH /shipments/:id/receive

```yaml
description: Marks a shipment as received at central branch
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
    status: ShipmentStatus        # AT_CENTRAL_BRANCH
    updatedAt: Date
    updatedBy: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "shipment not found"

  409:
    error: "shipment cannot be received — current status: {status}"

business rules:
  - solo JEFE_OP y SECRETARIA pueden recibir shipments
  - el shipment debe estar en status CREATED para poder recibirlo
  - al recibir el status cambia a AT_CENTRAL_BRANCH
  - updatedBy se registra con el username del usuario autenticado
```

---

## PATCH /shipments/:id/assign-driver

```yaml
description: Assigns a driver to a shipment for final delivery
access: private
roles: JEFE_OP, SECRETARIA

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID
  body:
    driverId: string              — required, UUID

responses:
  200:
    id: string
    status: ShipmentStatus        # ASSIGNED_TO_DRIVER
    conductor:
      id: string
      firstName: string
      lastName: string
    updatedAt: Date
    updatedBy: string

  400:
    error: "validation error"
    message: string[]

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "shipment not found"

  404:
    error: "driver not found"

  409:
    error: "shipment cannot be assigned — current status: {status}"

  422:
    error: "driver does not belong to this branch"

business rules:
  - solo JEFE_OP y SECRETARIA pueden asignar conductor
  - el shipment debe estar en status AT_CENTRAL_BRANCH
    o AT_DESTINATION_BRANCH para poder asignarse
  - el driverId debe existir, estar activo y tener rol CONDUCTOR
  - el conductor debe pertenecer a la misma branch del usuario autenticado
  - al asignar el status cambia a ASSIGNED_TO_DRIVER
  - updatedBy se registra con el username del usuario autenticado
```

---

## PATCH /shipments/:id/deliver

```yaml
description: Marks a shipment as delivered by the driver
access: private
roles: CONDUCTOR

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    id: string
    status: ShipmentStatus        # DELIVERED
    updatedAt: Date
    updatedBy: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "shipment not found"

  409:
    error: "shipment cannot be delivered — current status: {status}"

  422:
    error: "shipment is not assigned to you"

business rules:
  - solo CONDUCTOR puede marcar como entregado
  - el shipment debe estar en status ASSIGNED_TO_DRIVER
  - el shipment debe estar asignado al conductor autenticado
  - al entregar el status cambia a DELIVERED
  - updatedBy se registra con el username del usuario autenticado
```

---

## Status Transition Rules

```yaml
CREATED:
  allowed transitions: AT_CENTRAL_BRANCH
  triggered by: PATCH /shipments/:id/receive
  who: JEFE_OP, SECRETARIA

AT_CENTRAL_BRANCH:
  allowed transitions: IN_PARCEL, ASSIGNED_TO_DRIVER
  IN_PARCEL: triggered by adding shipment to a batch
  ASSIGNED_TO_DRIVER: solo si origen y destino son mismo departamento
  who: JEFE_OP, SECRETARIA

IN_PARCEL:
  allowed transitions: IN_TRANSIT
  triggered by: PATCH /batches/:id/dispatch
  who: JEFE_OP, SECRETARIA

IN_TRANSIT:
  allowed transitions: AT_DESTINATION_BRANCH
  triggered by: PATCH /batches/:id/receive
  who: JEFE_OP, SECRETARIA de la branch destino

AT_DESTINATION_BRANCH:
  allowed transitions: ASSIGNED_TO_DRIVER
  triggered by: PATCH /shipments/:id/assign-driver
  who: JEFE_OP, SECRETARIA

ASSIGNED_TO_DRIVER:
  allowed transitions: DELIVERED
  triggered by: PATCH /shipments/:id/deliver
  who: CONDUCTOR

DELIVERED:
  allowed transitions: none
  terminal state
```
