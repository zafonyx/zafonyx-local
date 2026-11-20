# M3: almacén de datos cifrados

| | |
|---|---|
| **Lanzamiento** | 2.2.8 |
| **Status** | Shipped |
| **Depende de** | M0, M1 |
| **Desbloquea** | M4 (objetivo de fusión transaccional), M5/M6 (almacenamiento por registro) |
| **Tema** | Reemplazar una bóveda de documentos completos con un almacén relacional cifrado y una migración verificada |

---

## 1. Objetivo

Mueva la bóveda de dos documentos cifrados a un almacén cifrado con escrituras por registro y una migración única verificada. Después de la migración, la tienda es la única fuente de verdad y los documentos antiguos se eliminan.

El formato del secreto no cambia: las contraseñas y los secretos del autenticador siguen siendo texto cifrado autenticado bajo la clave del almacén. Sólo cambia el contenedor.

---

## 2. Problema

Las cuentas y los elementos de autenticación se mantuvieron como un único documento almacenado.

| Problema | Consecuencia |
|---------|-------------|
| Cada guardado reescribió toda la bóveda | Cualquier escritura parcial ponía en riesgo toda la bóveda |
| Sin transacciones | Una edición fallida podría dejar entradas y enlaces inconsistentes |
| Dos documentos independientes | Los enlaces de cuenta, entrada y autenticador podrían divergir |
| Sin consulta por registro | Cargar y buscar materializó todo |
| Sin restricciones | Los títulos duplicados y los enlaces huérfanos se aplicaron sólo en el código de la aplicación |

El almacén también necesita su propia clave, derivada únicamente para este propósito, por lo que la clave de la base de datos no es la clave del almacén.

---

## 3. Diseño

### 3.1 Base de datos y claves

- Un único archivo de base de datos cifrado por dispositivo.
- Una compilación que no puede confirmar que la capa de cifrado esté activa se niega a abrir la tienda en lugar de
  escribiendo una bóveda sin cifrar.
- La clave de la base de datos **no** es la clave del almacén. Se deriva de la clave del almacén únicamente para este propósito, por lo que una clave derivada no expone la otra.
- La derivación ocurre dentro de la capa de clave de plataforma siempre que haya un chip de seguridad disponible, por lo que la clave de la bóveda no ingresa al tiempo de ejecución de la aplicación para este propósito. En Linux, una vez que se envía, ocurre en proceso.

### 3.2 Modelo de datos

Un conjunto de registros por tipo de registro, más metadatos de la versión del esquema que también registran si el
la migración ha finalizado.

Propiedades clave:

- Las categorías, entradas y elementos de autenticación se almacenan como registros separados en lugar de un solo documento, por lo que una escritura toca solo lo que cambió.
- Una categoría tiene un identificador estable, por lo que reordenar o cambiar el nombre del árbol no vuelve a señalar las entradas debajo de él.
- Los títulos de las entradas son únicos dentro de una categoría y los aplica la tienda en lugar del código de la aplicación.
- Un registro de autenticador se refiere como máximo a una entrada, por lo que cambiar el nombre de una categoría o mover una entrada no necesita escritura de seguimiento.
- Al eliminar una entrada, se separa su registro de autenticación en lugar de eliminarlo.
- La tienda aplica la integridad referencial: no hay registros huérfanos ni títulos duplicados de ninguna ruta de código.

Las definiciones de columnas, definiciones de índices y codificación de identificadores se retienen según el modelo de divulgación.

### 3.3 Capa de acceso

- Todas las lecturas y escrituras pasan por una capa de acceso; ninguna pantalla o ruta de importación toca directamente el motor de almacenamiento.
- La capa expone las operaciones de categoría, entrada y autenticador y mantiene las invariantes de registro anteriores.
- Después de la migración, no hay respaldo de lectura o escritura al formato anterior a 2.2.8.

### 3.4 Migración

La migración desde el formato anterior a 2.2.8 es una operación **verificada, reversible y única**. Se ejecuta cuando se abre la tienda y sigue tres reglas:

1. **Importar en una sola transacción.** Una importación parcial es imposible.
2. **Verifique antes de confiar.** El contenido importado se vuelve a leer y se compara con la fuente. Sólo una partida completa cuenta como éxito.
3. **Conserve la fuente hasta que tenga éxito.** Si la verificación falla, la importación se descarta y el formato anterior se mantiene como fuente de verdad, de modo que la próxima apertura se reintente en lugar de perder datos.

El formato anterior se elimina sólo después de una verificación exitosa. Una migración que no se puede completar deja la aplicación en el formato anterior e informa la condición en lugar de degradarse silenciosamente.

Los pasos de verificación, identificadores y garantías de pedido son detalles de implementación y se retienen.

### 3.5 Fallo y reinicio

- Si no se puede abrir la tienda o su clave, la pantalla de bloqueo explica el motivo y ofrece un reinicio explícito y confirmado en lugar de dejar la aplicación inutilizable.
- El reinicio lo inicia el usuario. No hay un borrado silencioso y nunca se ejecuta automáticamente.
- Una tienda corrupta nunca hace que la aplicación cree una clave de reemplazo sobre los datos existentes.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué ||----------|-----|
| Registros normalizados, ni un solo documento almacenado | Escrituras por registro, restricciones impuestas por la tienda, actualizaciones de enlaces transaccionales |
| Identificadores de categorías estables | Los cambios de nombre y el reordenamiento no vuelven a señalar las entradas |
| Unicidad del título impuesta por la tienda | La regla del producto se vuelve imposible de violar desde cualquier ruta de código |
| Enlace de autenticación uno a uno | Los cambios de nombre y los movimientos no necesitan escritura de seguimiento |
| Derivación de claves por propósito | La clave de la base de datos no es la clave del almacén |
| Derivación dentro de la capa clave donde existe un chip | Mantiene la clave del almacén fuera del tiempo de ejecución de la aplicación |
| Importación verificada, luego purga | El antiguo formato sigue teniendo autoridad hasta que se demuestre que la nueva tienda es correcta |
| Diálogo de reinicio explícito | Una tienda corrupta no debe bloquear la aplicación en silencio |

Rechazado: mantener los documentos antiguos como respaldo de lectura después de la migración (dos fuentes de verdad) y migrar los campos de autenticación en línea heredados (la tienda separada ya los posee).

---

## 5. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Servicio de tienda | Abierto, manejo de claves, control de versiones de esquema, estado de migración, señalización de reinicio |
| Derivación de claves | Derivación específica de la clave del almacén |
| Capa de acceso | Operaciones de categoría, entrada y autenticador con invariantes de registro |
| Restablecer cuadro de diálogo | Explica una bóveda que no se puede abrir y confirma un reinicio |
| Interfaz de usuario de la cuenta | Lee y escribe a través de la capa de acceso |

---

## 6. Security properties

- [x] Un primer lanzamiento en el formato anterior a 2.2.8 lleva todas las categorías, entradas y registros de autenticación al almacén cifrado.
- [x] El contenido de la nueva tienda coincide con la fuente en número de registros, títulos, texto cifrado, enlaces y orden.
- [x] El formato anterior se elimina solo después de una verificación exitosa.
- [x] Una verificación fallida deja el formato anterior autorizado y no se pierde ningún dato.
- [x] No se puede abrir un almacén de discos que no esté cifrado; la aplicación nunca escribe una bóveda no cifrada.
- [x] La clave de la base de datos difiere de la clave del almacén.
- [x] Los títulos duplicados dentro de una categoría se rechazan independientemente de qué ruta de código los intente.
- [x] Cambiar el nombre o moverlo no rompe un enlace de autenticación.
- [x] Un almacenamiento ilegible produce una explicación y un reinicio explícito, nunca un borrado silencioso.

---

## 7. Riesgos y partidas abiertas

| Riesgo | Mitigación |
|------|------------|
| Un error de migración pierde datos de la bóveda | Una transacción, verificación completa, reversión, fuente retenida en caso de falla |
| Títulos duplicados en el formato antiguo dentro de una categoría | Las victorias más recientes; la colisión sale a la luz en lugar de resolverse silenciosamente |
| Falta la capa de cifrado o se reemplaza en una compilación | La tienda se niega a abrir en lugar de escribir texto plano |
| Un cambio de clave de base de datos dejaría huérfana la bóveda | La clave deriva de la clave del almacén, por lo que cambia solo cuando cambia la clave del almacén |
| Linux (planificado) deriva la clave de la base de datos en proceso | Aceptado para la plataforma planificada; misma salida, clave de bóveda brevemente en la memoria |
| Evolución futura del esquema | Tienda versionada; las actualizaciones deben ser aditivas y transaccionales |

---

## 8. Provenance

Derivado del comportamiento enviado de la versión 2.2.8 y del historial de versiones públicas. Las definiciones de esquemas, las claves de almacenamiento y el código de migración se retienen según el modelo de divulgación en el [índice](../documentation-set.md).
