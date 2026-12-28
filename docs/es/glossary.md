# Glosario

Cada término utilizado en estos documentos, definido una vez, con el lugar donde se explica en su totalidad.

| | |
|---|---|
| **Document status** | Public |
| **Se aplica a** | Todos los documentos en este repositorio |

---

## Claves y criptografía

**Clave de bóveda**: la única clave simétrica de 32 bytes que protege el contenido de la bóveda. Nunca sale del
dispositivo y nunca se almacena desenvuelta. [Criptografía §1](cryptography.md#1-jerarquía-de-claves)

**Clave de envoltura**: una clave que reside dentro de un chip de seguridad del dispositivo o un llavero del SO que no se puede
exportar. Cifra (envuelve) la clave de bóveda para que no tenga que existir en un formato legible.
[M2](milestones/m2-hardware-root-of-trust.md)

**Registro de envoltura**: la única copia duradera de la clave de bóveda: la clave envuelta, más el nivel de custodia que
la produjo. Inútil sin la clave de envoltura.

**Sellado por hardware**: envuelto por una clave que no puede salir de un chip de seguridad y que se libera solo tras la
presencia del usuario. Se aplica únicamente a Windows, macOS, iOS y Android. Linux está planned; la web no es compatible.
[Criptografía §3](cryptography.md#3-niveles-de-custodia-de-clave)

**Sellado**: autenticado y cifrado con una clave que solo la parte prevista puede obtener. Se usa para
secretos y contenedores, no para describir un dispositivo.

**Clave de contenido**: una clave aleatoria, usada una vez por contenedor de respaldo, que envuelve el
texto cifrado de cada registro dentro del documento. Se borra después de su uso.

**Clave de base de datos**: una clave derivada de la clave del almacén únicamente para abrir el almacén relacional cifrado.
No es la clave de bóveda. [M3 §3.1](milestones/m3-encrypted-data-store.md#31-base-de-datos-y-claves)

**Clave derivada por propósito**: cualquier clave derivada de la clave del almacén para exactamente un uso, de modo que su
exposición no expone la clave de bóveda.

**Sesión protegida**: la sesión nativa, disponible en plataformas respaldadas por chip, que retiene la
clave de bóveda liberada y realiza operaciones, de modo que no hay ninguna clave en texto plano de larga duración en la app.

**KDF (función de derivación de clave)**: una función deliberadamente lenta que convierte una frase de contraseña en una clave.
Este producto usa una con memoria dura para las copias de seguridad. [Criptografía §2](cryptography.md#2-primitivas)

**Nonce**: un valor aleatorio usado una vez por cifrado. Reutilizarlo bajo la misma clave es catastrófico para el
cifrado autenticado, por lo que cada cifrado obtiene uno nuevo.

**Cifrado autenticado**: cifrado que también detecta manipulación, de modo que un texto cifrado modificado es
rechazado en lugar de descifrarse a basura.

**CSPRNG**: el generador aleatorio criptográficamente seguro del sistema operativo; la única fuente de
material de claves, nonces, tokens y PIN de sesión aquí.

---

## Custodia y acceso

**Nivel de custodia**: el nivel de capacidad clasificado que alcanza un dispositivo para retener la clave de bóveda, desde una
puerta de presencia respaldada por chip hasta una envoltura por PIN de aplicación. Un dispositivo usa el nivel más alto que puede
satisfacer. [Criptografía §3](cryptography.md#3-niveles-de-custodia-de-clave)

**Presencia del usuario**: prueba de que hay un ser humano en el dispositivo: un biométrico, una credencial del dispositivo o un
PIN verificado dentro de un chip. Requerida para liberar la clave de bóveda; un proceso en segundo plano no puede proporcionarla.
[Criptografía §1](cryptography.md#1-jerarquía-de-claves)

**PIN de aplicación**: una credencial del dispositivo usada para desbloquear la app. Nunca transmitido, nunca usado como
credencial de transferencia, nunca almacenado en forma legible.

**Credencial del dispositivo**: una credencial biométrica o de bloqueo propiedad del SO, distinta
del PIN de aplicación.

---

## Registros y almacenamiento

**Tipo de registro**: una clase de elemento almacenado con su propio almacén y su propia clave de respaldo: entradas de inicio de sesión,
elementos de autenticador, claves de acceso, tarjetas bancarias (planned), registros cripto (planned). Los tipos de registro nunca comparten una lista.
[M5 §3.1](milestones/m5-wallet-bank-cards.md#31-navegación-y-arquitectura-de-la-información)

**Tipo de entrada de la bóveda**: uno de los tipos de entrada almacenados en la bóveda: inicio de sesión, clave SSH, clave de API o
par de claves pública/privada. Cada tipo tiene su propio conjunto de campos y límite de tamaño de secreto; solo las entradas de inicio de sesión
las ofrecen el Autollenado de contraseñas y la búsqueda rápida. Un tipo desconocido de una build más reciente se conserva
y nunca se trata como un inicio de sesión.

**Agente SSH**: la función opcional de macOS y Windows que firma desafíos SSH con claves privadas SSH
almacenadas en la bóveda. Cada solicitud pide aprobación; los hosts opcionales limitan qué servidores
reciben una clave; la clave se usa solo para firmar y se borra de la memoria de trabajo después. iOS y
Android almacenan entradas de clave SSH pero no ejecutan el agente.

**Autollenado de contraseñas**: la función de la plataforma que ofrece nombres de usuario y contraseñas de inicio de sesión guardados a
apps y navegadores a través del proveedor de Autollenado del sistema, sin el portapapeles. Disponible en Apple
(Safari y apps que usan el Autollenado del sistema) y Android (Chrome probado y apps vinculadas). Solo se ofrecen
entradas de inicio de sesión con un sitio coincidente o una app Android vinculada; el Autollenado de códigos de verificación
no se incluye. En Windows, las entradas almacenan el nombre de usuario y hosts sin esquema para una extensión del navegador que
aún no se ha enviado; en su lugar está disponible la autoescritura integrada en la app.

**Copia de Autollenado**: en plataformas Apple, la copia sellada en el dispositivo de los campos de inicio de sesión que la extensión de
Autollenado del sistema lee tras la presencia del usuario. Se borra cuando la bóveda se bloquea o el Autollenado se desactiva.

**Clave de acceso**: una credencial WebAuthn almacenada en su propio conjunto de registros dentro de la bóveda cifrada. La
clave privada es texto cifrado, liberada solo para firmar tras un gesto de presencia del usuario; un enlace opcional
no secreto la adjunta a una entrada de inicio de sesión. [M7](milestones/m7-passkeys.md)

**Tienda de cuentas**: el modelo original de categoría a entradas que contiene entradas de inicio de sesión. No contiene nada
más y no es un sistema de cuentas; el producto no tiene inicio de sesión ni cuenta remota.

**Almacén relacional cifrado**: la única base de datos cifrada que reemplazó al almacenamiento de documento completo,
permitiendo escrituras por registro y restricciones impuestas por el almacén.
[M3](milestones/m3-encrypted-data-store.md)

**Metadatos**: nombres de categoría, títulos, notas y recuentos. Confidenciales; sellados dentro de una copia de seguridad o una
carga útil de transferencia como si fueran un secreto. [Modelo de amenazas §1](threat-model.md#1-activos)

**Búfer borrable**: un búfer de bytes que se puede poner a cero y se usa para cada secreto descifrado en lugar de
una cadena inmutable, y la razón por la que un secreto no necesita sobrevivir a la recolección de basura ni a un
volcado de fallo. [M1 §3.2](milestones/m1-secret-safe-vault.md#32-manejo-de-secretos-de-solo-bytes)

---

## Copia de seguridad y transferencia

**Contenedor**: el formato de copia de seguridad único: una cabecera versionada más un texto cifrado autenticado
sobre todo el documento. Se usa tanto para copias de seguridad de archivos como para transferencias LAN.
[M4 §3.1](milestones/m4-zero-trust-transfer.md#31-contenedor-de-respaldo-sellado)

**Token de emparejamiento**: datos de alta entropía intercambiados fuera de banda para autorizar una transferencia. Nunca
se transmite por la red, por lo que no se puede capturar en vuelo.

**PIN de sesión**: un PIN de baja entropía generado por compartición y mostrado en el dispositivo emisor.
Demuestra que el receptor puede ver la pantalla de envío; nunca contribuye a las claves de sesión.

**Compartición unidireccional**: una compartición en la que el receptor solo puede leer. Aplicada por el emisor, que rechaza
la ruta de escritura durante toda la sesión, no por el comportamiento del receptor.

**Sin degradación silenciosa**: rechazar un par antiguo en lugar de ofrecerle un protocolo más débil. No hay
ninguna ruta alternativa.

**Entrega única**: una carga útil de transferencia se entrega una vez y luego ya no se anuncia.

**Fusión**: combinación de registros recibidos en una bóveda local: el mismo identificador conserva la actualización más reciente,
se añade un identificador desconocido y un tipo de registro desconocido no se modifica.

---

## Garantía

**Identificador de afirmación**: una etiqueta estable como `CRY-04` o `THR-09`, definida una vez y citable desde
un cuestionario o una nota de revisión. [Assurance §7](assurance.md#7-trazabilidad)

**Propiedad de seguridad**: declaración sobre el comportamiento que se puede comprobar desde fuera de la
implementación, incluidos sus casos negativos.

**Riesgo residual**: exposición que permanece después del diseño, aceptada en el registro en lugar de
quedar implícita. [Modelo de amenazas §5](threat-model.md#5-riesgo-residual)

**Modelo de divulgación**: la regla establecida para lo que estos documentos publican y lo que retienen, y
por qué. [documentation-set.md](documentation-set.md#modelo-de-divulgación)
