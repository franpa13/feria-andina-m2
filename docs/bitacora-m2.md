# Bitácora M2 · Diseño de la API de pedidos

## Herramienta usada

Claude (chat con acceso al repo `feria-andina`). Como contexto le pasé `AGENTS.MD`, `api/package.json`, `api/src/index.ts`, `api/src/db.ts`, `api/test/salud.test.ts` y `docs/comparativa-m1.md` del módulo 1.

Método: cada prompt se armó con las 5 partes (rol, objetivo, contexto, restricciones, formato). Antes de pasar al siguiente paso revisé la respuesta, corregí lo necesario y **pegué la versión aprobada** como contexto del prompt siguiente.

## Cadena de prompts

### Paso 1 · Modelo de datos

- **Prompt:**
  > **Rol:** sos un arquitecto backend con experiencia en PostgreSQL.
  > **Objetivo:** proponé el modelo de datos del MVP de pedidos de Feria Andina: cooperativas, productos y pedidos, con sus relaciones.
  > **Contexto:** marketplace donde cooperativas andinas venden productos y un comprador hace pedidos. Stack: Node + Express 5 + `pg` (adjunto `AGENTS.MD` y `api/src/db.ts`). Dominio en español.
  > **Restricciones:** solo el MVP (sin login ni pagos); TS estricto; nombres en español.
  > **Formato:** SQL `CREATE TABLE`, diagrama de relaciones en texto, tipos TypeScript y lista de reglas de negocio.
- **Qué revisé:** tipos de las columnas de dinero, cómo se relacionan pedido y productos, qué pasa si cambia un precio, si un pedido puede mezclar cooperativas, los estados posibles.
- **Qué corregí y por qué:**
  - La primera versión usaba `precio NUMERIC(10,2)` en la base y `precio: number` en TS. Lo pasé a **centavos enteros** (`precio_centavos INTEGER`): en el módulo 1 tuvimos el bug de `1.005` con `Math.round`, y no queremos repetirlo con plata real.
  - El pedido tenía una relación directa `productos ↔ pedidos` sin guardar el precio. Agregué `pedido_items.precio_unitario_centavos` como **snapshot**: si la cooperativa sube el precio, los pedidos viejos no deben cambiar.
  - Permitía pedidos con productos de varias cooperativas. Lo limitamos a **una cooperativa por pedido** (ver decisión del equipo).
  - Los estados estaban como `TEXT` libre. Los cambié a un `ENUM` y le pedí que agregara la tabla de transiciones permitidas.
  - Faltaban `CHECK`s (`cantidad > 0`, `stock >= 0`) y el `UNIQUE (pedido_id, producto_id)`.

### Paso 2 · Contrato de endpoints

- **Prompt:**
  > **Rol:** sos un diseñador de APIs REST.
  > **Objetivo:** definí el contrato para crear un pedido, consultarlo y cambiar su estado: método, ruta, body, respuestas y errores.
  > **Contexto:** este es el modelo aprobado: *(pegué el resultado final del paso 1)*. La API ya tiene `GET /api/salud` en `api/src/index.ts`.
  > **Restricciones:** usar exactamente los nombres del modelo aprobado; JSON en camelCase; montos en centavos; un único formato de error para todos los endpoints; no agregar endpoints fuera del MVP.
  > **Formato:** por endpoint: método + ruta, body de ejemplo, respuesta de éxito de ejemplo y tabla de errores (HTTP, código, cuándo).
- **Qué revisé:** que los campos coincidan con el modelo del paso 1, el prefijo de las rutas, los códigos HTTP, que el cliente no pueda mandar precios.
- **Qué corregí y por qué:**
  - Propuso `PUT /pedidos/:id` mandando el pedido entero para cambiar el estado. Lo cambié a **`PATCH /api/pedidos/:id/estado`** con `{ "estado": ... }`: es una operación puntual y así la validación es más simple.
  - Las rutas no tenían `/api`. Las alineé con `GET /api/salud`, que ya existe.
  - Respondía **400** para stock insuficiente. Lo pasé a **409**: el body es válido, el conflicto es con el estado actual del recurso. Separé también **422 `PRODUCTO_INVALIDO`** (producto de otra cooperativa o inactivo) de 404.
  - El body de ejemplo incluía `total` y `precio` mandados por el cliente. Los saqué: los calcula el servidor con los precios de la base.
  - Unifiqué los errores en `{ error: { codigo, mensaje, detalles? } }` porque cada endpoint devolvía una forma distinta.

### Paso 3 · Estructura en Express

- **Prompt:**
  > **Rol:** sos un desarrollador senior de Node + Express 5 + TypeScript.
  > **Objetivo:** proponé la estructura de carpetas (rutas, controladores, servicios, validaciones) para implementar el contrato.
  > **Contexto:** contrato aprobado: *(pegué el resultado final del paso 2)*. Estructura actual: `api/src/index.ts`, `api/src/db.ts`, `api/test/salud.test.ts`; tests con `node:test` vía `tsx --test`. Reglas de `AGENTS.MD`.
  > **Restricciones:** no mover ni renombrar archivos existentes; no agregar dependencias sin justificarlas; TS estricto.
  > **Formato:** árbol de carpetas, tabla de responsabilidades por capa y lista de tests.
- **Qué revisé:** que no rompa la estructura actual, que no meta dependencias, que las capas no se pisen y que los tests usen lo que ya tenemos.
- **Qué corregí y por qué:**
  - Propuso renombrar `index.ts` a `server.ts` y crear `app.ts`. **Rechazado**: `AGENTS.MD` dice "no cambiar la estructura de carpetas". Solo se agregan carpetas nuevas dentro de `api/src/`.
  - Sugirió `zod` para validar y `supertest` para testear. **Rechazado** (ver decisión del equipo): validaciones a mano y tests de funciones puras con `node:test`.
  - Envolvía cada handler en un `asyncHandler`. Lo saqué: Express 5 ya manda las promesas rechazadas al middleware de errores.
  - Le pedí separar la máquina de estados en `services/transiciones.ts` como función pura, para poder testearla sin base de datos.

### Paso 4 · Validaciones y errores

- **Prompt:**
  > **Rol:** sos un desarrollador backend que se ocupa de la calidad de la API.
  > **Objetivo:** detallá qué se valida en cada endpoint y con qué código HTTP responde cada falla.
  > **Contexto:** contrato aprobado *(paso 2)* y estructura aprobada *(paso 3)*. La validación de forma va en `validations/` y las reglas que consultan la base van en `services/`.
  > **Restricciones:** usar solo los códigos de error del contrato; no inventar campos; si algo no está definido, preguntarlo.
  > **Formato:** una tabla por endpoint (campo, regla, si falla) y un resumen de códigos HTTP.
- **Qué revisé:** que cada código ya estuviera en el contrato, que las reglas fueran concretas (límites numéricos) y que se distinga qué se valida sin base y qué con base.
- **Qué corregí y por qué:**
  - Validaba `cantidad > 0` pero aceptaba `1.5`. Agregué **entero** y un tope de 999.
  - No contemplaba `productoId` repetido en el mismo pedido, que chocaría con el `UNIQUE` de la tabla y daría un 500. Ahora es **400 `VALIDACION`**.
  - Inventó un código `PEDIDO_CERRADO` que no estaba en el contrato. Lo reemplacé por `TRANSICION_INVALIDA` con `estadoActual` y `permitidos` en `detalles`.
  - Agregué el caso de error no previsto: **500 `ERROR_INTERNO`** sin filtrar el detalle al cliente.
  - Definí que el 400 devuelva **todos** los campos inválidos juntos, para que el front pueda marcar el formulario de una vez.

Resultado final consolidado: `docs/api-pedidos.md`. Revisé al final que el modelo, los endpoints y los errores usen los mismos nombres (`precioUnitarioCentavos`, `totalCentavos`, `estado`) y que no haya nada fuera del MVP.

## Una decisión que tomó el equipo (y no la IA)

**No agregar `zod` ni `supertest` en esta etapa.** La IA los recomendó en el paso 3 y técnicamente tienen sentido. Pero `AGENTS.MD` dice "no agregar dependencias nuevas sin avisar", y las validaciones del MVP son pocas y simples (ver sección 4 del diseño). Decidimos escribirlas a mano en `validations/pedidos.validation.ts` y testear funciones puras con `node:test`, que ya usamos. Si en la clase en vivo 2 las validaciones crecen, lo volvemos a discutir como equipo antes de sumar la dependencia.

También fue decisión nuestra **limitar un pedido a una sola cooperativa**. La IA había propuesto pedidos mixtos, pero eso implica separar envíos y estados por cooperativa, y no entra en el MVP.

## Qué skill usaría más y por qué

**`nuevo-endpoint`**. En la clase en vivo 2 hay que convertir `docs/api-pedidos.md` en código, endpoint por endpoint. Esa skill ya obliga a respetar el contrato, los centavos, el formato de error y a frenar con "Dudas" si falta algo, en lugar de inventar. Es justo el tipo de error que tuvimos que corregir a mano en esta cadena. `debug-error` le sigue de cerca porque obliga a escribir primero el test que falla, como hicimos con el caso `1.005`.
