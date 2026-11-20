# M3 — Almacén de datos cifrado

| | |
|---|---|
| **Lanzamiento** | 2.2.8 |
| **Status** | Shipped |
| **Depende de** | M0, M1 |
| **Desbloquea** | M4 (objetivo de fusión transaccional), M5/M6 (almacenamiento por registro) |
| **Tema** | Reemplazar una bóveda de documento completo por un almacén relacional cifrado y una migración verificada |

---

## 1. Objetivo

Mover la bóveda de dos documentos cifrados a un almacén cifrado con escrituras por registro y una migración única verificada. Después de la migración, el almacén es la única fuente de verdad y los documentos antiguos se eliminan.

El formato del secreto no cambia: las contraseñas y los secretos del autenticador siguen siendo texto cifrado autenticado bajo la clave del almacén. Solo cambia el contenedor.

---

## 2. Problema

Las cuentas y los elementos de autenticador se mantenían como un único documento almacenado.

| Problema | Consecuencia |
|---------|-------------|
| Cada guardado reescribía toda la bóveda | Cualquier escritura parcial ponía en riesgo toda la bóveda |
| Sin transacciones | Una edición fallida podía dejar entradas y enlaces inconsistentes |
| Dos documentos independientes | Los enlaces de cuenta, entrada y autenticador podían divergir |
| Sin consulta por registro | Cargar y buscar materializaba todo |
| Sin restricciones | Los títulos duplicados y los enlaces huérfanos se aplicaban solo en el código de la app |

El almacén también necesita su propia clave, derivada únicamente para este propósito, de modo que la clave de base de datos no sea la clave del almacén.

---

## 3. Diseño

### 3.1 Base de datos y claves

- Un único archivo de base de datos cifrado por dispositivo.
- Una compilación que no puede confirmar que la capa de cifrado esté activa se niega a abrir el almacén en lugar de
  escribir una bóveda sin cifrar.
- La clave de base de datos **no** es la clave del almacén. Se deriva de la clave del almacén únicamente para este propósito, de modo que una clave derivada no expone la otra.
- La derivación ocurre dentro de la capa de clave de plataforma siempre que haya un chip de seguridad disponible, de modo que la clave de bóveda no entra en el tiempo de ejecución de la app para este propósito. En Linux, una vez que se envíe, ocurre en proceso.

### 3.2 Modelo de datos

Un conjunto de registros por tipo de registro, más metadatos de la versión del esquema que también registran si la
migración ha finalizado.

Propiedades clave:

- Las categorías, entradas y elementos de autenticador se almacenan como registros separados en lugar de un solo documento, de modo que una escritura toca solo lo que cambió.
- Una categoría tiene un identificador estable, de modo que reordenar o renombrar el árbol no vuelve a señalar las entradas que contiene.
- Los títulos de las entradas son únicos dentro de una categoría y los aplica el almacén en lugar del código de la app.
- Un registro de autenticador se refiere como máximo a una entrada, de modo que renombrar una categoría o mover una entrada no necesita escritura de seguimiento.
- Al eliminar una entrada, se desvincula su registro de autenticador en lugar de eliminarlo.
- El almacén aplica la integridad referencial: no hay registros huérfanos ni títulos duplicados desde ninguna ruta de código.

Las definiciones de columnas, definiciones de índices y codificación de identificadores se retienen según el modelo de divulgación.

### 3.3 Capa de acceso

- Todas las lecturas y escrituras pasan por una capa de acceso; ninguna pantalla ni ruta de importación toca directamente el motor de almacenamiento.
- La capa expone las operaciones de categoría, entrada y autenticador y mantiene los invariantes de registro anteriores.
- Después de la migración, no hay respaldo de lectura o escritura al formato anterior a 2.2.8.

### 3.4 Migración

La migración desde el formato anterior a 2.2.8 es una operación **verificada, reversible y única**. Se ejecuta al abrir el almacén y sigue tres reglas:

1. **Importar en una sola transacción.** Una importación parcial es imposible.
2. **Verificar antes de confiar.** El contenido importado se vuelve a leer y se compara con la fuente. Solo una partida completa cuenta como éxito.
3. **Conservar la fuente hasta tener éxito.** Si la verificación falla, la importación se descarta y el formato anterior se mantiene como fuente de verdad, de modo que la siguiente apertura reintente en lugar de perder datos.

El formato anterior se elimina solo después de una verificación exitosa. Una migración que no se puede completar deja la app en el formato anterior e informa la condición en lugar de degradarse silenciosamente.

Los pasos de verificación, identificadores y garantías de orden son detalles de implementación y se retienen.

### 3.5 Fallo y reinicio

- Si no se puede abrir el almacén o su clave, la pantalla de bloqueo explica el motivo y ofrece un restablecimiento explícito y confirmado en lugar de dejar la app inutilizable.
- El restablecimiento lo inicia el usuario. No hay un borrado silencioso y nunca se ejecuta automáticamente.
- Un almacén corrupto nunca hace que la app cree una clave de reemplazo sobre los datos existentes.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|
| Registros normalizados, no un único documento almacenado | Escrituras por registro, restricciones impuestas por el almacén, actualizaciones de enlaces transaccionales |
| Identificadores de categoría estables | Los renombrados y reordenamientos no vuelven a señalar las entradas |
| Unicidad de título impuesta por el almacén | La regla del producto se vuelve imposible de violar desde cualquier ruta de código |
| Enlace de autenticador uno a uno | Los renombrados y movimientos no necesitan escritura de seguimiento |
| Derivación de clave por propósito | La clave de base de datos no es la clave del almacén |
| Derivación dentro de la capa de clave donde existe un chip | Mantiene la clave del almacén fuera del tiempo de ejecución de la app |
| Importación verificada, luego purga | El formato antiguo conserva la autoridad hasta que se demuestre que el nuevo almacén es correcto |
| Diálogo de restablecimiento explícito | Un almacén corrupto no debe bloquear la app en silencio |

Rechazado: mantener los documentos antiguos como respaldo de lectura después de la migración (dos fuentes de verdad) y migrar los campos de autenticador en línea heredados (la tienda separada ya los posee).

---

## 5. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Servicio de almacén | Apertura, manejo de claves, versionado de esquema, estado de migración, señalización de restablecimiento |
| Derivación de claves | Derivación específica de la clave del almacén |
| Capa de acceso | Operaciones de categoría, entrada y autenticador con invariantes de registro |
| Diálogo de restablecimiento | Explica una bóveda que no se puede abrir y confirma un restablecimiento |
| Interfaz de usuario de la cuenta | Lee y escribe a través de la capa de acceso |

---

## 6. Security properties

- [x] Un primer lanzamiento en el formato anterior a 2.2.8 lleva todas las categorías, entradas y registros de autenticador al almacén cifrado.
- [x] El contenido del nuevo almacén coincide con la fuente en número de registros, títulos, texto cifrado, enlaces y orden.
- [x] El formato anterior se elimina solo después de una verificación exitosa.
- [x] Una verificación fallida deja el formato anterior autorizado y no se pierde ningún dato.
- [x] No se puede abrir un almacén en disco que no esté cifrado; la app nunca escribe una bóveda sin cifrar.
- [x] La clave de base de datos difiere de la clave del almacén.
- [x] Los títulos duplicados dentro de una categoría se rechazan con independencia de qué ruta de código lo intente.
- [x] Renombrar o mover no rompe un enlace de autenticador.
- [x] Un almacén ilegible produce una explicación y un restablecimiento explícito, nunca un borrado silencioso.

---

## 7. Riesgos y partidas abiertas

| Riesgo | Mitigación |
|------|------------|
| Un error de migración pierde datos de la bóveda | Una transacción, verificación completa, rollback, fuente retenida en caso de fallo |
| Títulos duplicados en el formato antiguo dentro de una categoría | Gana el más reciente; la colisión sale a la luz en lugar de resolverse silenciosamente |
| Falta la capa de cifrado o se reemplaza en una compilación | El almacén se niega a abrir en lugar de escribir texto plano |
| Un cambio de clave de base de datos dejaría huérfana la bóveda | La clave deriva de la clave del almacén, por lo que cambia solo cuando cambia la clave del almacén |
| Linux (planned) deriva la clave de base de datos en proceso | Aceptado para la plataforma planned; misma salida, clave de bóveda brevemente en memoria |
| Evolución futura del esquema | Almacén versionado; las actualizaciones deben ser aditivas y transaccionales |

---

## 8. Provenance

Derivado del comportamiento shipped de la versión 2.2.8 y del historial de versiones públicas. Las definiciones de esquema, las claves de almacenamiento y el código de migración se retienen según el modelo de divulgación del [índice](../documentation-set.md).
