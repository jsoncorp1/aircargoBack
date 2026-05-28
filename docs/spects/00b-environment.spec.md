# Environment & Configuration — Spec
> Aircargo SDD — Module 00b

---

## Environment Files

```yaml
.env:
  - contiene los valores reales de configuración
  - NUNCA se sube al repositorio
  - debe estar en .gitignore

.env.example:
  - contiene los nombres de las variables sin valores
  - SÍ se sube al repositorio
  - sirve como referencia para otros desarrolladores

.env.test:
  - configuración exclusiva para el entorno de testing
  - apunta a una base de datos separada de desarrollo
  - NUNCA se sube al repositorio
```

---

## Variables de Entorno (.env)

```bash
# ─── App ───────────────────────────────────────────
PORT=3000
NODE_ENV=development        # development | production | test

# ─── Database ──────────────────────────────────────
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=
DB_NAME=aircargo_db
DB_NAME_TEST=aircargo_test_db

# ─── JWT ───────────────────────────────────────────
JWT_SECRET=
JWT_EXPIRATION=8h

# ─── Seeder ────────────────────────────────────────
SEED_SUPER_ADMIN_USERNAME=haroldcorp
SEED_SUPER_ADMIN_EMAIL=superadmin@aircargo.com
SEED_SUPER_ADMIN_PASSWORD=21700Harold
```

---

## .env.example

```bash
# ─── App ───────────────────────────────────────────
PORT=
NODE_ENV=

# ─── Database ──────────────────────────────────────
DB_HOST=
DB_PORT=
DB_USERNAME=
DB_PASSWORD=
DB_NAME=
DB_NAME_TEST=

# ─── JWT ───────────────────────────────────────────
JWT_SECRET=
JWT_EXPIRATION=

# ─── Seeder ────────────────────────────────────────
SEED_SUPER_ADMIN_USERNAME=
SEED_SUPER_ADMIN_EMAIL=
SEED_SUPER_ADMIN_PASSWORD=
```

---

## TypeORM Configuration

```typescript
TypeOrmModule.forRootAsync({
  imports: [ConfigModule],
  useFactory: (configService: ConfigService) => ({
    type: 'mysql',
    host: configService.get<string>('DB_HOST'),
    port: configService.get<number>('DB_PORT'),
    username: configService.get<string>('DB_USERNAME'),
    password: configService.get<string>('DB_PASSWORD'),
    database: configService.get<string>('DB_NAME'),
    entities: [__dirname + '/**/*.entity{.ts,.js}'],
    synchronize: configService.get<string>('NODE_ENV') !== 'production',
    logging: configService.get<string>('NODE_ENV') === 'development',
  }),
  inject: [ConfigService],
})
```

---

## Rules

```yaml
synchronize:
  - true en development — TypeORM sincroniza el schema automáticamente
  - false en production — se usan migraciones para controlar cambios

logging:
  - true en development — muestra las queries SQL en consola
  - false en production y test

JWT_SECRET:
  - debe ser un string largo y aleatorio
  - mínimo 32 caracteres
  - nunca debe ser un valor predecible

DB_NAME_TEST:
  - base de datos separada exclusiva para tests
  - nunca apunta a la misma DB que development o production

SEED_SUPER_ADMIN_PASSWORD:
  - debe cumplir la misma regla que cualquier password del sistema
  - mínimo 8 caracteres
  - se hashea antes de insertarse en la base de datos

.gitignore must include:
  - .env
  - .env.test
```

---

## NestJS ConfigModule Setup

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  envFilePath: process.env.NODE_ENV === 'test' ? '.env.test' : '.env',
})
```

---

## Required npm packages

```bash
npm install @nestjs/config
npm install @nestjs/typeorm typeorm mysql2
npm install @nestjs/jwt @nestjs/passport passport passport-jwt
npm install bcrypt
npm install class-validator class-transformer
npm install --save-dev @types/bcrypt
npm install --save-dev @types/passport-jwt
```
