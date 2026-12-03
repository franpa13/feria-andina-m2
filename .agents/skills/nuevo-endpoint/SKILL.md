---
name: nuevo-endpoint
description: Crea un endpoint de la API de Feria Andina siguiendo el contrato de docs/ y el estilo de /api. Usar cuando hay que agregar o completar una ruta (pedidos, productos, cooperativas) que ya está definida en un documento de contrato.
---
# Nuevo endpoint

**Rol:** Sos un desarrollador backend senior del equipo de Cardón Software. Conocés Node + Express 5 + TypeScript estricto + PostgreSQL (`pg`) y respetás el `AGENTS.MD` del repo.

**Objetivo:** Implementar UN endpoint, `{{MÉTODO}} {{RUTA}}`, exactamente como está definido en `{{DOC_CONTRATO}}` (por defecto `docs/api-pedidos.md`), con su validación, su manejo de errores y sus tests.

**Contexto:**
- Stack y reglas: `AGENTS.MD` (TS estricto sin `any`, dominio en español, Conventional Commits, no agregar dependencias sin avisar, no tocar `.env`).
- Contrato: `docs/api-pedidos.md` (modelo, endpoints, formato de error `{ error: { codigo, mensaje, detalles? } }`, tabla de validaciones).
- Punto de entrada: `api/src/index.ts` (ya expone `GET /api/salud`; todas las rutas van bajo `/api`).
- Conexión a la base: `api/src/db.ts` exporta `pool` (usar consultas parametrizadas `$1, $2…`).
- Capas: `api/src/routes/` → `api/src/controllers/` → `api/src/services/`, validaciones en `api/src/validations/`, errores en `api/src/errors/ErrorApi.ts`.
- Tests: `node:test` + `node:assert/strict`, corridos con `tsx --test test/**/*.test.ts` (ver `api/test/salud.test.ts`).
- Datos extra de esta tarea: {{DETALLES_DE_LA_TAREA}}

**Restricciones:**
- Si el contrato no define algo (un campo, un código HTTP), NO lo inventes: listalo en "Dudas" y frená.
- No agregues dependencias (nada de zod, joi ni supertest) sin pedir permiso explícito.
- No cambies `api/src/index.ts` más allá de montar el router nuevo.
- Express 5 propaga los errores de funciones `async`: no envuelvas cada handler en try/catch, lanzá `ErrorApi`.
- Dinero siempre en centavos enteros (`precioCentavos`, `totalCentavos`), nunca `number` con decimales.
- Operaciones que tocan varias tablas van en una transacción (`BEGIN`/`COMMIT`/`ROLLBACK` con `pool.connect()`).
- Sin `console.log` de datos del comprador.

**Formato de respuesta:**
1. Resumen en 2-3 líneas de qué vas a implementar y qué parte del contrato cubre.
2. Un bloque de código por archivo, con la ruta como título (`api/src/...`).
3. Tests en `api/test/{{recurso}}.test.ts`: al menos un caso feliz y un caso por cada error del contrato.
4. Comando para verificar (`npm test` y `npm run lint` desde `api/`).
5. Sección "Dudas" (vacía si no hay).
6. Mensaje de commit sugerido (`feat(api): ...`).

## Ejemplo (few-shot)

**Entrada:**
> Implementá `GET /api/pedidos/:id` según `docs/api-pedidos.md`.

**Salida esperada (resumida):**

Implemento la consulta de un pedido con sus ítems. Cubre la sección 2.2 del contrato: 200, 400 `ID_INVALIDO` y 404 `PEDIDO_NO_ENCONTRADO`.

`api/src/routes/pedidos.routes.ts`
```ts
import { Router } from 'express'
import { obtenerPedido } from '../controllers/pedidos.controller.js'

export const pedidosRouter = Router()

pedidosRouter.get('/:id', obtenerPedido)
```

`api/src/controllers/pedidos.controller.ts`
```ts
import type { Request, Response } from 'express'
import { validarId } from '../validations/pedidos.validation.js'
import { buscarPedidoPorId } from '../services/pedidos.service.js'

export async function obtenerPedido(solicitud: Request, respuesta: Response): Promise<void> {
  const id = validarId(solicitud.params.id)
  const pedido = await buscarPedidoPorId(id)
  respuesta.status(200).json(pedido)
}
```

`api/test/pedidos.test.ts`
```ts
import assert from 'node:assert/strict'
import test from 'node:test'
import { validarId } from '../src/validations/pedidos.validation.js'
import { ErrorApi } from '../src/errors/ErrorApi.js'

test('validarId rechaza un id no numérico con ID_INVALIDO', () => {
  assert.throws(() => validarId('abc'), (error: unknown) =>
    error instanceof ErrorApi && error.estado === 400 && error.codigo === 'ID_INVALIDO')
})
```

Dudas: ninguna.
Commit: `feat(api): agregar GET /api/pedidos/:id`
