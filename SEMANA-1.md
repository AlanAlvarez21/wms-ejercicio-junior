# Ejercicio técnico — Fullstack AI Engineer · Semana 1

Bienvenido. Este ejercicio es una versión chica del sistema en el que vas a trabajar: un WMS (Warehouse Management System) multi-empresa, con una capa de IA encima.

Son **dos semanas**. Esta es la primera: la base fullstack y los datos. Al final de la semana hacemos un **checkpoint** (demo + revisión) y te entregamos la Semana 2, que es la parte de IA.

No buscamos que termines todo. Buscamos ver cómo piensas, cómo pruebas y cómo explicas tus decisiones. **Si algo no está claro, pregunta**: preguntar bien cuenta a tu favor.

---

## Punto de partida

Recibes un repo template con Rails 8.1, PostgreSQL, Tailwind, Importmap y Hotwire ya generados, y un `docker compose up` que levanta la app y la base de datos. Todo lo demás lo configuras tú.

## Reglas de trabajo

- Crea tu repo con **"Use this template"** y agréganos como colaboradores.
- **Un PR por nivel**, con descripción: qué hiciste, por qué, qué dejaste fuera. Lo mergeas tú.
- Commits chicos y con mensajes claros.
- Nada de secretos en el repo (`.env`, llaves, passwords).
- Puedes usar IA para programar, pero tienes que poder explicar cada línea en el checkpoint.

---

## Contexto del dominio

- Una **empresa** (Company) es el cliente. Cada empresa tiene sus almacenes, productos y stock. **Una empresa nunca debe ver datos de otra.**
- Un **almacén** (Warehouse) tiene **ubicaciones** (Location, ej. `A-01-02`).
- Un **producto** (Product) se identifica por `sku`. **Dos empresas distintas pueden tener el mismo SKU** (compran al mismo proveedor) y son productos distintos.
- Un **recibo** (Receipt) es la llegada esperada de mercancía de un proveedor. Tiene líneas (ReceiptItem): producto + cantidad esperada + cantidad recibida.
- **Stock** = cuánto hay de un producto en una ubicación (`amount`).

---

## Nivel 0 — Setup del proyecto

1. Instala y configura **RSpec** y **FactoryBot**. Un spec de ejemplo pasando.
2. Haz que **todas las tablas usen UUID** como llave primaria por defecto (pista: extensión `pgcrypto` y configuración de generadores).
3. `bin/rubocop` sin errores.
4. Actualiza el `README.md`: cómo levantar el proyecto y cómo correr los tests.

Documentación útil: [rspec-rails](https://github.com/rspec/rspec-rails), [factory_bot_rails](https://github.com/thoughtbot/factory_bot_rails), [Rails Guides — Active Record Migrations](https://guides.rubyonrails.org/active_record_migrations.html).

## Nivel 1 — Modelado, login y CRUD

1. Modelos: `Company`, `User`, `Warehouse`, `Location`, `Product`, `Stock`, `Receipt`, `ReceiptItem`.
2. Login con el generador de autenticación de Rails 8 (`bin/rails generate authentication`). Cada `User` pertenece a una `Company`.
3. CRUD de almacenes, ubicaciones y productos. Usa Turbo para que crear/editar no recargue toda la página.
4. Restricciones también en la base de datos, no solo validaciones Ruby:
   - `sku` único **por empresa**.
   - `stocks.amount >= 0`.
5. Un usuario solo ve y edita datos de su empresa. **Demuéstralo con un test** que intente abrir un producto de otra empresa.
6. Seed con 2 empresas, 1 usuario por empresa, almacenes, ubicaciones y productos.

## Nivel 2 — Recepción

1. Pantalla de recibo: lista de líneas con cantidad esperada / recibida.
2. Un input de escaneo: se escribe (o escanea) un SKU y una cantidad, se elige una ubicación, Enter → se suma a la línea y al stock.
3. Esta lógica vive en un **service object** (`ReceivingService`), no en el controlador.
4. Reglas:
   - No se puede recibir más de lo esperado → mensaje claro en pantalla, no un error 500.
   - SKU que no está en el recibo → mensaje claro.
   - Cuando todas las líneas están completas, el recibo pasa a `completed` automáticamente.
5. Tests del service para cada regla.

## Nivel 3 — Importar un packing list

El proveedor manda un CSV con lo que viene en el camión. Súbelo y crea el recibo con sus líneas.

1. Si el SKU no existe en la empresa, se crea el producto **en esa empresa**.
2. Filas inválidas no tumban el import: se importan las buenas y se muestra qué filas fallaron y por qué.
3. Normaliza códigos: los escáneres a veces mandan `’` o `'` en lugar de `-` (`PFF35’600` → `PFF35-600`); quita espacios y pasa a mayúsculas.
4. **Idempotente:** subir el mismo archivo dos veces no duplica el recibo.
5. Tests con este archivo de ejemplo:

```csv
sku,descripcion,cantidad,lote
PFF35-600,Película 35 micras 600mm,40,L-2401
PFF35’600,Película 35 micras 600mm,10,L-2401
pff25-500 ,Película 25 micras 500mm,25,L-2402
PFF25-500,Película 25 micras 500mm,-3,L-2402
,Sin SKU,5,L-2403
PFF40-750,Película 40 micras 750mm,abc,L-2404
PFF40-750,Película 40 micras 750mm,12,
```

Piensa: ¿qué filas son válidas? ¿Las dos primeras son el mismo producto? ¿Se suman en una línea o quedan separadas? Decide, documéntalo en el PR y pruébalo.

---

## Checkpoint (fin de semana 1)

Reunión de 45 minutos:

1. Demo del flujo: login → crear recibo por CSV → recibir mercancía.
2. Recorremos tus PRs y te hacemos preguntas sobre tu código.
3. Nos cuentas qué fue difícil y qué harías distinto.

Llega con:
- Link al repo y PRs.
- `README.md` actualizado, con una sección **"Decisiones"** (qué elegiste y por qué).
- Lista honesta de lo que no terminaste y cómo lo harías.
