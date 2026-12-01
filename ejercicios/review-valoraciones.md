# Revisión de código — Endpoint de valoraciones

**Archivo revisado:** `app/api/valoraciones/route.ts`

**Resultado de la revisión:** REQUIERE CAMBIOS antes de aprobar el PR.

Se han identificado varios problemas de seguridad y lógica que deben corregirse antes de llevar el código a producción. También existen aspectos mejorables relacionados con la validación de datos, la gestión de errores y la integridad de la base de datos.

## Hallazgos principales

### 1. Inyección SQL en POST

**Dónde está:**

```typescript
await db.run(
  sql.raw(
    `DELETE FROM valoraciones WHERE usuario_id = '${usuarioId}' AND cafe_id = '${cafeId}'`
  )
);
```

**Qué puede pasar en producción:**

Los valores recibidos del usuario se introducen directamente en una consulta SQL mediante `sql.raw()`.

Un atacante podría manipular `usuarioId` o `cafeId` para modificar la consulta y provocar operaciones sobre valoraciones que no le corresponden. Esto supone una vulnerabilidad de inyección SQL.

**Cómo lo corregiría:**

Utilizaría consultas parametrizadas de Drizzle en lugar de construir la consulta mediante `sql.raw()`.

```typescript
import { and, eq } from "drizzle-orm";

await db.delete(valoraciones).where(
  and(
    eq(valoraciones.usuarioId, usuarioId),
    eq(valoraciones.cafeId, cafeId)
  )
);
```

Así, los valores se tratan como parámetros y no como instrucciones SQL.

### 2. Identidad del usuario controlada por el cliente

**Dónde está:**

```typescript
const { usuarioId, cafeId, puntuacion, comentario } = body;
```

**Qué puede pasar en producción:**

El servidor acepta el `usuarioId` enviado por el cliente sin comprobar quién es realmente el usuario conectado.

Un atacante podría enviar una petición indicando el identificador de otra persona y crear valoraciones haciéndose pasar por ella.

También podría provocar que se elimine la valoración anterior de otro usuario.

**Cómo lo corregiría:**

Obtendría siempre la identidad del usuario desde la sesión autenticada en el servidor, utilizando el sistema de autenticación que ya tiene el proyecto.

En este caso, el proyecto utiliza Better Auth y dispone del helper `getSession()`. Por tanto, no utilizaría `auth()` como ejemplo de implementación, sino el mecanismo existente para recuperar la sesión del usuario.

La API de Better Auth permite obtener la sesión mediante `auth.api.getSession()`, pasando las cabeceras de la petición. El helper del proyecto debe encargarse de aplicar correctamente este mecanismo.

Si no existe una sesión válida, el endpoint debe devolver un error HTTP 401.

El campo `usuarioId` debe eliminarse de los datos que acepta el endpoint y obtenerse exclusivamente de la sesión autenticada.

También hay que comprobar que el usuario tiene permiso para modificar la valoración correspondiente.

### 3. Token de administración escrito directamente en el código

**Dónde está:**

```typescript
const ADMIN_TOKEN = "tn-admin-2026-cafetera";
```

**Qué puede pasar en producción:**

El token de administración está guardado directamente en el código fuente.

Cualquier persona con acceso al repositorio podría obtenerlo. También podría quedar expuesto en el historial de Git.

Si un atacante consigue el token, puede utilizarlo para superar la comprobación de autorización y borrar valoraciones mediante `DELETE`.

**Cómo lo corregiría:**

Guardaría el token en una variable de entorno, evitando escribir secretos directamente en el código.

```typescript
const ADMIN_TOKEN = process.env.ADMIN_TOKEN;
```

Además, comprobaría que existe antes de utilizarlo y que la petición presenta el valor esperado.

Como mejora adicional, sería preferible utilizar el sistema de autenticación y roles del proyecto para comprobar que el usuario tiene permisos de administrador.

Si el token ya se ha publicado en Git, debe considerarse comprometido y cambiarse.

### 4. Inyección SQL en DELETE

**Dónde está:**

```typescript
const { id } = await request.json();

await db.run(
  sql.raw(`DELETE FROM valoraciones WHERE id = '${id}'`)
);
```

**Qué puede pasar en producción:**

El identificador recibido desde el cliente se introduce directamente en una consulta SQL mediante `sql.raw()`.

Un atacante podría manipular el valor de `id` para intentar modificar la consulta y borrar valoraciones diferentes de la que se pretendía eliminar.

Además, no se valida el formato del identificador ni se comprueba que la valoración exista.

**Cómo lo corregiría:**

Utilizaría una consulta parametrizada de Drizzle:

```typescript
import { eq } from "drizzle-orm";

await db.delete(valoraciones).where(
  eq(valoraciones.id, id)
);
```

También validaría el identificador antes de ejecutar la consulta.

Es importante mantener la comprobación de permisos de administrador y verificar que el usuario autenticado tiene realmente ese rol.

Los apartados 1 y 4 representan el mismo tipo de vulnerabilidad —inyección SQL—, aunque aparezcan en dos operaciones diferentes del endpoint.

## Otras mejoras recomendables

### 5. Falta de validación de los datos de entrada

**Dónde está:**

```typescript
const body = await request.json();
const { usuarioId, cafeId, puntuacion, comentario } = body;
```

**Qué puede pasar en producción:**

Se acepta el contenido enviado por el cliente sin validar sus tipos, rangos ni formatos.

Por ejemplo, podrían recibirse:

- Una puntuación de `500` o `-20`.
- Un comentario excesivamente largo.
- Un identificador de café inexistente.
- Una puntuación enviada como texto.
- Un cuerpo vacío o un JSON mal formado.

Esto puede provocar errores y datos inconsistentes en la base de datos.

**Cómo lo corregiría:**

Utilizaría una librería como Zod para validar los datos en el servidor.

```typescript
import { z } from "zod";

const valoracionSchema = z.object({
  cafeId: z.string().min(1),
  puntuacion: z.number().int().min(1).max(5),
  comentario: z.string().max(500).optional(),
});
```

El esquema debe adaptarse al tipo real de los identificadores y a las reglas del proyecto.

Después de leer el cuerpo de la petición, utilizaría `safeParse()` para comprobar que los datos cumplen las condiciones establecidas.

Si los datos no son válidos, devolvería un HTTP 400.

Es importante distinguir entre dos situaciones:

- **JSON mal formado:** puede producirse un error al ejecutar `request.json()`, por lo que también hay que controlar esa operación.
- **Datos que no cumplen el esquema:** `safeParse()` permite detectar estos errores y devolver una respuesta HTTP 400.

El campo `usuarioId` no debe incluirse en el esquema de datos recibidos, ya que se obtiene de la sesión autenticada.

### 6. Falta de atomicidad al sustituir una valoración

**Dónde está:**

```typescript
await db.run(/* DELETE */);

await db.insert(valoraciones).values({
  usuarioId,
  cafeId,
  puntuacion,
  comentario,
  creadaEn: new Date().toISOString(),
});
```

**Qué puede pasar en producción:**

Primero se elimina la valoración anterior y después se inserta la nueva, pero las dos operaciones no están agrupadas en una operación atómica.

Si el borrado funciona y la inserción falla, el usuario pierde su valoración anterior y se queda sin ninguna.

**Cómo lo corregiría:**

Utilizaría el mecanismo `batch()` de Cloudflare D1 para ejecutar las operaciones de eliminación e inserción de forma atómica.

No utilizaría como solución directamente `db.transaction(async (tx) => ...)`, porque Cloudflare D1 no permite controlar transacciones interactivas mediante `BEGIN` y `COMMIT`.

La implementación debe adaptarse a la configuración concreta del cliente de Drizzle y D1 utilizado por el proyecto.

También añadiría una restricción `UNIQUE` sobre la combinación de `usuarioId` y `cafeId` para impedir valoraciones duplicadas, incluso si llegan varias peticiones simultáneas.

Mantendría el formato de `creadaEn` utilizado actualmente:

```typescript
creadaEn: new Date().toISOString()
```

No cambiaría este formato por `new Date()` sin comprobar previamente qué tipo de dato espera el esquema de la base de datos.

### 7. Falta de gestión de errores

**Dónde está:**

En las funciones `POST` y `DELETE`.

**Qué puede pasar en producción:**

No existe ningún control de errores para situaciones como:

- Un JSON mal formado.
- Un fallo de conexión con la base de datos.
- Un identificador inválido.
- Un error al insertar o borrar una valoración.

Esto puede provocar respuestas de error poco controladas y dificultar la identificación del origen de los problemas.

**Cómo lo corregiría:**

Añadiría bloques `try/catch` para controlar los errores y devolver códigos HTTP apropiados.

Distinguiría entre los errores de entrada, autenticación, permisos y errores internos del servidor:

- **HTTP 400:** cuando el JSON está mal formado o los datos no superan las validaciones.
- **HTTP 401:** cuando faltan credenciales válidas o la sesión no es válida.
- **HTTP 403:** cuando el usuario está autenticado, pero carece de los permisos necesarios para realizar la operación.
- **HTTP 500:** cuando se produce un error inesperado del servidor, por ejemplo, un fallo al operar con la base de datos.

Por ejemplo, para un error interno:

```typescript
try {
  // Operaciones con la base de datos
} catch (error) {
  console.error("Error al guardar la valoración:", error);

  return NextResponse.json(
    { error: "Error interno del servidor" },
    { status: 500 }
  );
}
```

No devolvería detalles internos de la base de datos al cliente.

### 8. Falta de comprobación de existencia del café

**Dónde está:**

En el método `POST`, antes de insertar:

```typescript
await db.insert(valoraciones).values({
  usuarioId,
  cafeId,
  puntuacion,
  comentario,
  creadaEn: new Date().toISOString(),
});
```

**Qué puede pasar en producción:**

No se comprueba que el café indicado exista.

Si la base de datos no tiene una clave foránea que controle esta relación, podrían guardarse valoraciones asociadas a cafés inexistentes.

**Cómo lo corregiría:**

Comprobaría que el café indicado existe antes de guardar la valoración y establecería una clave foránea en el esquema de Drizzle para mantener la integridad de los datos.

También comprobaría que el tipo de `cafeId` utilizado en la validación coincide con el definido en el esquema.

## Conclusión de la revisión

No aprobaría este PR hasta corregir los principales problemas de seguridad identificados:

1. Inyección SQL en `POST`.
2. Identidad del usuario controlada por el cliente y falta de autenticación adecuada.
3. Token de administración expuesto directamente en el código.
4. Inyección SQL en `DELETE`.

Los dos casos de inyección SQL pertenecen a la misma categoría de vulnerabilidad, aunque afecten a operaciones diferentes.

Además, recomiendo implementar validación de entradas, atomicidad mediante el mecanismo compatible con Cloudflare D1, gestión de errores y restricciones de integridad en la base de datos.

**Decisión final del PR:** REQUEST CHANGES — solicitar cambios.

El código puede funcionar correctamente en una demo, pero eso no significa que sea seguro para producción.

La prioridad debe ser proteger la identidad de los usuarios, controlar los permisos y evitar que los datos externos puedan modificar las consultas SQL.