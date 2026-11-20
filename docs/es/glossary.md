# Glosario

Cada término utilizado en estos documentos, definido una vez, con el lugar donde se explica en su totalidad.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | Todos los documentos en este repositorio |

---

## Claves y criptografía

**Clave de bóveda**: la única clave simétrica de 32 bytes que protege el contenido de la bóveda. Nunca sale del
dispositivo y nunca se almacena sin envolver. [Criptografía §1](cryptography.md#1-jerarquía-de-claves)

**Clave envolvente**: una clave que se encuentra dentro de un chip de seguridad del dispositivo o un almacén de claves del sistema operativo que no se puede
exportado. Cifra (envuelve) la clave de la bóveda para que no sea necesario que permanezca en un formato legible.
[M2](milestones/m2-hardware-root-of-trust.md)

**Registro empaquetado**: la única copia duradera de la clave de la bóveda: la clave empaquetada, más el nivel de custodia
lo produjo. Inútil sin la llave de embalaje.

**Sellado por hardware**: envuelto por una clave que no puede salir de un chip de seguridad y que se libera solo después de que el usuario
presencia. Se aplica únicamente a Windows, macOS, iOS y Android. Se planea Linux; La web no es compatible.
[Criptografía §3](cryptography.md#3-niveles-de-custodia-clave)

**Sellado**: autenticado y cifrado con una clave que solo la parte prevista puede obtener. Utilizado para
secretos y contenedores, no para describir un dispositivo.

**Clave de contenido**: una clave aleatoria, utilizada una vez por contenedor de respaldo, que envuelve la información de cada registro.
texto cifrado dentro del documento. Se limpia después de su uso.

**Clave de base de datos**: una clave derivada de la clave del almacén únicamente para abrir el almacén relacional cifrado.
No es la clave de la bóveda. [M3 §3.1](milestones/m3-encrypted-data-store.md#31-base-de-datos-y-claves)

**Clave derivada de propósito**: cualquier clave derivada de la clave del almacén para exactamente un uso, de modo que su
la exposición no expone la clave de la bóveda.

**Sesión protegida**: la sesión nativa, disponible en plataformas respaldadas por chip, que contiene la
libera la clave de la bóveda y realiza operaciones, por lo que no hay ninguna clave de texto sin formato de larga duración en la aplicación.

**KDF (función de derivación de clave)**: una función deliberadamente lenta que convierte una frase de contraseña en una clave.
Este producto utiliza uno con memoria dura para las copias de seguridad. [Criptografía §2](cryptography.md#2-primitivos)

**Nonce**: un valor aleatorio utilizado una vez por cifrado. Reutilizar bajo la misma clave es catastrófico para
cifrado autenticado, por lo que cada cifrado obtiene uno nuevo.

**Cifrado autenticado**: cifrado que también detecta manipulación, por lo que un texto cifrado modificado es
rechazado en lugar de descifrado a la basura.

**CSPRNG**: el generador aleatorio criptográficamente seguro del sistema operativo; la única fuente de
material clave, nonces, tokens y PIN de sesión aquí.

---

## Custodia y acceso

**Nivel de custodia**: el nivel de capacidad clasificado que alcanza un dispositivo para mantener la clave de la bóveda, desde un
puerta de presencia respaldada por chip hasta una envoltura de PIN de aplicación. Un dispositivo utiliza el nivel más alto que puede
satisfacer. [Criptografía §3](cryptography.md#3-niveles-de-custodia-clave)

**Presencia del usuario**: prueba de que hay un ser humano en el dispositivo: un biométrico, una credencial del dispositivo o una
PIN verificado dentro de un chip. Requerido para liberar la clave de la bóveda; un proceso en segundo plano no puede proporcionar
eso. [Criptografía §1](cryptography.md#1-jerarquía-de-claves)

**PIN de la aplicación**: una credencial del dispositivo utilizada para desbloquear la aplicación. Nunca transmitido, nunca utilizado como
una credencial de transferencia, nunca almacenada en forma legible.

**Credencial del dispositivo**: una credencial biométrica o de bloqueo propiedad del sistema operativo, distinta
desde el PIN de la aplicación.

---

## Registros y almacenamiento

**Tipo de registro**: una clase de elemento almacenado con su propio almacén y su propia clave de respaldo: cuentas,
artículos de autenticación, tarjetas bancarias, registros criptográficos, claves de acceso. Los tipos nunca comparten una lista.
[M5 §3.1](milestones/m5-wallet-bank-cards.md#31-navegación-y-arquitectura-de-la-información)

**Tienda de cuentas**: el modelo original de categoría a entradas que contiene inicios de sesión. No contiene nada más.

**Almacén relacional cifrado**: la única base de datos cifrada que reemplazó al documento completo
almacenamiento, lo que permite escrituras por registro y restricciones impuestas por el almacén.
[M3](milestones/m3-encrypted-data-store.md)

**Metadatos**: nombres de categorías, títulos, notas y recuentos. Confidencial; sellado dentro de una copia de seguridad o un
transferir la carga útil como si fuera un secreto. [Modelo de amenaza §1](threat-model.md#1-activos)

**Búfer que se puede borrar**: un búfer de bytes que se puede poner a cero y se utiliza para cada secreto descifrado en lugar de
una cadena inmutable y la razón por la que un secreto no necesita sobrevivir a la recolección de basura o a una falla
volcado. [M1 §3.2](milestones/m1-secret-safe-vault.md#32-manejo-de-secretos-de-solo-bytes)

---

## Copia de seguridad y transferencia**Contenedor**: el formato de copia de seguridad único: un encabezado versionado más un texto cifrado autenticado
sobre todo el documento. Se utiliza tanto para copias de seguridad de archivos como para transferencias LAN.
[M4 §3.1](milestones/m4-zero-trust-transfer.md#31-contenedor-de-respaldo-sellado)

**Token de emparejamiento**: datos de alta entropía intercambiados fuera de banda para autorizar una transferencia. nunca
se transmite a través de la red, por lo que no se puede capturar en vuelo.

**PIN de sesión**: un PIN de baja entropía generado por recurso compartido y que se muestra en el dispositivo emisor. eso
demuestra que el receptor puede ver la pantalla de envío; nunca contribuye a las claves de sesión.

**Compartir unidireccional**: un recurso compartido donde el receptor solo puede buscar. Aplicado por el remitente que se niega
la ruta de escritura para toda la sesión, no por el comportamiento del receptor.

**Sin degradación silenciosa**: rechazar un par antiguo en lugar de ofrecerle un protocolo más débil. hay
no hay camino alternativo.

**Entrega única**: una carga útil de transferencia se entrega una vez y luego ya no se anuncia.

**Fusionar**: combinación de registros recibidos en una bóveda local: el mismo identificador mantiene la actualización más reciente,
se agrega un identificador desconocido y un tipo de registro desconocido no se modifica.

---

## Garantía

**Identificador de reclamo**: una etiqueta estable como "CRY-04" o "THR-09", definida una vez y citable desde
un cuestionario o una nota de revisión. [Garantía §7](assurance.md#7-trazabilidad)

**Propiedad de seguridad**: declaración sobre el comportamiento que se puede comprobar desde fuera del
implementación, incluidos sus casos negativos.

**Riesgo residual**: exposición que permanece después del diseño, aceptada en el registro en lugar de
quedó implícito. [Modelo de amenaza §5](threat-model.md#5-riesgo-residual)

**Modelo de divulgación**: la regla establecida para lo que estos documentos publican y lo que retienen, y
por qué. [conjunto-de-documentación.md](documentation-set.md#modelo-de-divulgación)
