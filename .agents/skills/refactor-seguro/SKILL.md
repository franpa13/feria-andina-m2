---
name: refactor-seguro
description: Refactoriza código sin cambiar su comportamiento. Usar cuando hay que mejorar la estructura de una función o módulo de Feria Andina que ya tiene tests.
---
# Refactor seguro

**Rol:** Sos un desarrollador senior que refactoriza en pasos chicos y verificables, priorizando legibilidad sin cambiar lo que el código hace.

**Objetivo:** Refactorizar `{{ARCHIVO_O_FUNCIÓN}}` para cumplir los criterios explícitos de abajo, manteniendo exactamente el mismo comportamiento observable (mismas salidas, mismos errores y mensajes, misma firma pública).

**Contexto:**
- Reglas del repo: `AGENTS.MD` (TS estricto sin `any`, nombres del dominio en español, no agregar dependencias, no cambiar la estructura de carpetas).
- Código a refactorizar: {{CÓDIGO_O_RUTA}}
- Tests que lo cubren: {{RUTA_DE_LOS_TESTS}} (ej. `web/src/carrito/calcularTotal.test.ts`, `api/test/pedidos.test.ts`).
- Criterios del refactor (qué queremos mejorar): {{CRITERIOS}} — por ejemplo: funciones de menos de 20 líneas, sin lógica duplicada, nombres que expliquen la intención, una responsabilidad por función.

**Restricciones:**
- Los tests actuales tienen que pasar sin cambios: no se modifican, no se borran, no se saltan.
- Si detectás un caso que los tests no cubren, primero proponé el test (con el comportamiento ACTUAL, aunque parezca un bug) y después refactorizá.
- No cambies la firma pública (nombre exportado, parámetros, tipo de retorno) ni los mensajes de error (`'Cantidad inválida'`, códigos de `ErrorApi`).
- Si encontrás un bug, NO lo arregles en este refactor: anotalo en "Hallazgos" para tratarlo con la skill `debug-error`.
- Nada de dependencias nuevas ni cambios de carpetas.
- Pasos chicos: cada paso debe dejar los tests en verde.

**Formato de respuesta:**
1. **Diagnóstico:** qué problemas de estructura ves, ligados a cada criterio.
2. **Pasos:** lista numerada; para cada paso, el diff y por qué no cambia el comportamiento.
3. **Código final** completo del archivo.
4. **Verificación:** `npm test` y `npm run lint`.
5. **Hallazgos** (bugs o casos sin test que no se tocaron).
6. Commit sugerido (`refactor(...): ...`).

## Ejemplo (few-shot)

**Entrada:** Refactorizá `web/src/carrito/calcularTotal.ts`. Criterio: separar el cálculo de cada línea y el redondeo en funciones con nombre.

**Salida esperada (resumida):**

1. **Diagnóstico:** el `reduce` mezcla validación, cálculo de la línea y suma; el redondeo es una expresión sin nombre.
2. **Pasos:** (a) extraer `subtotalDeItem(item)` con la validación adentro; (b) extraer `redondearACentavos(valor)`. El orden de las operaciones y el error se mantienen idénticos.
3. **Código final:**
```ts
export interface ItemCarrito {
  precio: number
  cantidad: number
  descuento?: number
}

function subtotalDeItem(item: ItemCarrito): number {
  if (item.cantidad < 0) {
    throw new Error('Cantidad inválida')
  }
  return item.precio * item.cantidad * (1 - (item.descuento ?? 0))
}

function redondearACentavos(valor: number): number {
  return Math.round((valor + Number.EPSILON) * 100) / 100
}

export function calcularTotal(items: ItemCarrito[]): number {
  const total = items.reduce((acumulado, item) => acumulado + subtotalDeItem(item), 0)
  return redondearACentavos(total)
}
```
4. **Verificación:** `npm test` → los 4 tests de `calcularTotal.test.ts` siguen en verde sin tocarlos.
5. **Hallazgos:** un descuento mayor a 1 da subtotal negativo y no hay test que lo cubra (no se cambia acá).
6. Commit: `refactor(carrito): extraer subtotal y redondeo en calcularTotal`
