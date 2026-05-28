# Auth Module — API Spec
> Aircargo SDD — Module 01

---

## POST /auth/login

```yaml
description: Authenticates a user and returns a JWT token
access: public
roles: none

request:
  body:
    username: string — required
    password: string — required

responses:
  200:
    token: string
    user:
      id: string
      username: string
      email: string
      firstName: string
      lastName: string
      role: Role
      isActive: boolean
      branch:
        id: string
        name: string
        city: string
      supplier:
        id: string
        businessName: string

  400:
    error: "validation error"
    message: string[]

  401:
    error: "invalid credentials"

  403:
    error: "user is inactive"

business rules:
  - username y password son requeridos
  - si el usuario no existe retorna 401
  - si la contraseña es incorrecta retorna 401
  - si el usuario tiene isActive en false retorna 403
  - usuarios con createdBy = 'system' SÍ pueden autenticarse
  - el token JWT debe contener: id, username, role, branchId, supplierId
  - el token expira en 8 horas
```

---

## POST /auth/change-password

```yaml
description: Allows an authenticated user to change their own password
access: private
roles: all

request:
  headers:
    Authorization: Bearer <token>
  body:
    currentPassword: string — required
    newPassword: string     — required, min 8 chars
    confirmPassword: string — required, must match newPassword

responses:
  200:
    message: "password updated successfully"

  400:
    error: "validation error"
    message: string[]

  401:
    error: "current password is incorrect"

  422:
    error: "new password must be different from current password"

business rules:
  - el usuario solo puede cambiar su propia contraseña
  - currentPassword debe coincidir con la contraseña actual
  - newPassword debe tener mínimo 8 caracteres
  - confirmPassword debe ser igual a newPassword
  - newPassword no puede ser igual a currentPassword
  - updatedBy se registra con el username del usuario autenticado
```

---

## JWT Payload Spec

```typescript
interface JwtPayload {
  sub: string         // user id
  username: string
  role: Role
  branchId: string    // nullable
  supplierId: string  // nullable
  iat: number
  exp: number
}
```

---

## Global Rules

```yaml
system records:
  - cualquier registro con createdBy = 'system' está excluido
    de todos los endpoints de tipo GET (listados y búsquedas)
  - esto aplica a todas las entidades del sistema
  - un registro system SÍ puede autenticarse (caso SuperAdmin)
  - un registro system NO puede ser editado ni eliminado
    desde ningún endpoint
```
