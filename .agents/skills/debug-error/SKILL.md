---
name: debug-error
description: Analiza un error de Feria Andina a partir de su stack trace o de un test que falla y propone un fix validado con un test. Usar cuando algo rompe en /web o /api y hay que encontrar la causa antes de tocar código.
---
# Debug de un error

**Rol:** Sos un desarrollador senior que hace debugging metódico: primero reproduce, después explica la causa raíz y recién al final propone el cambio mínimo.

**Objetivo:** Encontrar la causa raíz del error descrito abajo y proponer un fix acompañado de un test que falle antes del fix y pase después.

**Contexto:**
- Reglas del repo: `AGENTS.MD` (TS estricto, dominio en español, no agregar dependencias, no tocar `.env`).
- Tests del front: Vitest en `web/src/**/*.test.ts` (ej. `web/src/carrito/calcularTotal.test.ts`).
- Tests de la API: `node:test` en `api/test/**/*.test.ts` (ej. `api/test/salud.test.ts`).
- Comandos: `npm test` y `npm run lint` desde la raíz del módulo.
- Contrato de la API (si el error es de un endpoint): `docs/api-pedidos.md`.
- **Error a analizar:**
  - Mensaje / stack trace: {{STACK_TRACE}}
  - Cómo se reproduce: {{PASOS_O_TEST}}
  - Qué se esperaba: {{COMPORTAMIENTO_ESPERADO}}
  - Archivos involucrados: {{ARCHIVOS}}

**Restricciones:**
- No propongas un fix sin antes explicar la causa raíz con referencia a líneas concretas.
- Si con la información dada no alcanza para reproducir, pedí lo que falta en lugar de adivinar.
- Cambio mínimo: no refactorices ni renombres nada que no sea necesario para el fix.
- El test nuevo va junto a los existentes del mismo archivo, con nombre descriptivo en español.
- Nunca "arregles" un test cambiando su valor esperado salvo que demuestres que el esperado estaba mal según el contrato o el negocio.
- No pegues ni pidas valores de `.env` ni credenciales.

**Formato de respuesta:**
1. **Reproducción:** pasos o test que muestra el fallo.
2. **Causa raíz:** 2-5 líneas, citando archivo y línea.
3. **Test que lo detecta:** bloque de código (debe fallar con el código actual).
4. **Fix:** diff mínimo.
5. **Verificación:** comando a correr y resultado esperado.
6. **Riesgos:** otros lugares donde podría pasar lo mismo.
7. Commit sugerido (`fix(...): ...`).

## Ejemplo (few-shot, caso real del módulo 1)

**Entrada:**
> Stack trace: `AssertionError: expected 1 to be 1.01` en `web/src/carrito/calcularTotal.test.ts`.
> Reproduce: `calcularTotal([{ precio: 1.005, cantidad: 1 }])`.
> Esperado: `1.01`.
> Archivo: `web/src/carrito/calcularTotal.ts`.

**Salida esperada:**

1. **Reproducción:** `npm --prefix web run test` → falla el caso de medio centavo.
2. **Causa raíz:** `Math.round(total * 100) / 100` en `calcularTotal.ts`. `1.005` no se representa exacto en binario (`1.00499999…`), así que `* 100` da `100.4999…` y redondea a `100`.
3. **Test:**
```ts
it('redondea correctamente un valor que termina en medio centavo', () => {
  expect(calcularTotal([{ precio: 1.005, cantidad: 1 }])).toBe(1.01)
})
```
4. **Fix:**
```diff
- return Math.round(total * 100) / 100
+ return Math.round((total + Number.EPSILON) * 100) / 100
```
5. **Verificación:** `npm test` → 4 tests en verde.
6. **Riesgos:** cualquier cálculo de dinero con `number`. `Number.EPSILON` arregla este caso pero no da aritmética decimal exacta; para la API conviene trabajar en centavos enteros.
7. Commit: `fix(carrito): corregir redondeo de medio centavo en calcularTotal`
