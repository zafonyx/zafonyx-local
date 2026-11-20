# Protección de datos

Qué almacena Zafonyx Local, dónde lo almacena, qué puede dejar el dispositivo y qué terceros
partes están involucradas. Escrito para un funcionario de privacidad o un revisor legal que evalúa una prioridad local
producto, no un servicio en la nube.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 a 2.3.0 (enviado); artículos planificados marcados |
| **Identificadores de reclamo** | `DAT-nn` |
| **Punto clave** | No existe ningún servicio que almacene datos de clientes, por lo que la mayoría de las preguntas sobre privacidad de los proveedores se resuelven como "no aplicable" |

Este documento describe cómo está diseñado el producto para manejar datos. No es una opinión legal,
y la ausencia de una certificación se indica en lugar de glosarse; consulte [assurance](assurance.md).

---

## 1. La posición estructural

**`DAT-01`** El producto no opera ningún servidor que almacene datos de bóveda, secretos o datos de cuentas.
No hay sincronización en la nube, clave del lado del servidor, depósito en garantía ni copia de seguridad remota. la organizacion
que hace que Zafonyx Local, por lo tanto, no retenga, procese ni tenga acceso a la bóveda de un cliente,
y no podemos producirlo a pedido, incluida una solicitud nuestra a un cliente, o de un
cliente para nosotros.

Siguen tres consecuencias, y son la respuesta a una gran parte de un proveedor estándar.
cuestionario:

1. No hay ningún procesador de datos que actúe sobre el contenido de la bóveda, porque no se transmite ningún contenido de la bóveda.
2. No hay transferencia transfronteriza de datos de la bóveda, porque no hay transferencia.
3. No hay un período de retención del lado del servidor porque no hay una copia del lado del servidor. La retención es
   lo que el usuario guarde en su propio dispositivo.

**`DAT-02`** La organización no es controladora ni procesadora del contenido de la bóveda. el usuario
posee sus propios datos; la clave de la bóveda nunca sale de su dispositivo.

---

## 2. Inventario de datos

| Datos | Almacenado en el dispositivo | Cifrado | Puede dejar el dispositivo |
|------|------------------|-----------|-------------|
| Contraseñas, semillas de códigos de un solo uso, secretos de tarjetas, material de recuperación criptográfica | Sí | Sí, por registro | Sólo dentro de un contenedor sellado el usuario crea o envía |
| Nombres de categorías, títulos de entradas, notas | Sí | Metadatos confidenciales, no cifrados individualmente en reposo | Sólo dentro de un contenedor sellado |
| Clave de bóveda | No: memoria sólo después de la presencia | n/a | Nunca |
| Envolver registro | Sí | Contiene solo la clave envuelta | Nunca |
| PIN de solicitud | No hay copia legible | Sellado por hardware donde esté disponible | Nunca |
| Frase de contraseña de respaldo | No | Nunca almacenado | Nunca |
| Ficha de emparejamiento | Mostrado, no almacenado | n/a | Nunca transmitido |
| Derecho de compra | Celebrado por la tienda de plataforma | n/a | Sólo a la tienda que lo emitió |
| Datos de accidente y diagnóstico | Activado de forma predeterminada; El usuario puede optar por no participar en Configuración | No contiene datos de bóveda | Sí, al proveedor de informes de fallos cuando esté habilitado |
| Análisis de uso | **Ninguno recogido** | n/a | n/a |

**`DAT-03`** No se recopilan análisis de productos. No hay ningún SDK de análisis de productos, no
seguimiento del comportamiento y ningún uso de identificadores publicitarios.

**`DAT-04`** El informe de fallos es opcional, está activado de forma predeterminada y se puede desactivar en Configuración.
Excluye el contenido de la bóveda, las contraseñas, el contenido del portapapeles, los PIN, las semillas y los metadatos. su
La carga útil se limita a lo que se necesita para reproducir un fallo.

---

## 3. Caminos de salida

Existen cuatro caminos: acciones iniciadas por el usuario, informes de fallos habilitados de forma predeterminada (exclusión voluntaria de Configuración),
o flujos de compra en tienda exigidos por la plataforma. Nada más sale del dispositivo.

| Camino | Gatillo | Contenido | Protección |
|------|---------|---------|------------|
| Exportación de archivos de respaldo | Acción del usuario | Contenedor sellado entero | Sellado bajo una clave derivada de una frase de contraseña; no hay metadatos claros; el usuario elige adónde va |
| Transferencia LAN o uso compartido unidireccional | Acción del usuario, por sesión | Categorías seleccionadas y sus secretos | Sesión post-cuántica autenticada; entrega única; unidireccional aplicado por el remitente |
| Compra de plataforma | Acción del usuario | Transacción de la tienda, como para cualquier aplicación paga | Gestionado íntegramente por la tienda de la plataforma bajo sus propios términos |
| Informe de fallo | Activado por defecto; el usuario puede optar por no participar | Datos de pila y entorno, sin datos de bóveda | El proveedor es el único tercero que recibe algo |

**`DAT-05`** El PIN de bloqueo del dispositivo nunca se transmite, nunca se utiliza como credencial de transferencia y
nunca se almacena en forma legible. Compartir utiliza un PIN por sesión que se muestra en el dispositivo emisor.

**`DAT-06`** Un archivo de respaldo está bajo el control del usuario en el momento en que se escribe. donde esta
almacenado, quién puede leerlo y durante cuánto tiempo se conserva son decisiones del usuario, no nuestras. un débilLa frase de contraseña debilita el contenedor independientemente del KDF.

---

## 4. Terceros

| Fiesta | Rol | Datos recibidos |
|-------|------|---------------|
| Tienda de aplicaciones de Apple, Google Play, Tienda Microsoft | Procesar la compra única y restaurar | Datos de transacciones y derechos, como para cualquier aplicación paga |
| Proveedor opcional de informes de fallos | Recibe cargas útiles de fallas mientras los informes están habilitados (predeterminado activado; configuración de exclusión voluntaria) | Datos técnicos de fallos, nunca datos de saltos |
| Proveedores de inicio de sesión social opcionales (Google, Apple) | Solo si el usuario elige ese inicio de sesión para la superficie del perfil | El hecho de iniciar sesión y el perfil básico que comparte el proveedor |

**`DAT-07`** El inicio de sesión social es opcional y solo afecta la superficie de la cuenta y el perfil. el
La bóveda funciona completamente en modo invitado y ninguna función de la bóveda depende de una cuenta iniciada. Un usuario que
nunca inicia sesión no envía nada a un proveedor de identidad.

**`DAT-08`** Ningún otro tercero está involucrado. No hay proveedor de análisis ni publicidad.
red, sin intermediario de datos y sin subprocesador que maneje el contenido de la bóveda.

---

## 5. Retención y eliminación

| Situación | ¿Qué pasa?
|-----------|--------------|
| Uso normal | Los datos permanecen en el dispositivo hasta que el usuario los elimina |
| Eliminar una entrada o registro | Ese registro se elimina de la tienda |
| Restablecimiento explícito | Se solicita al usuario que confirme y luego se eliminan la bóveda y su registro ajustado |
| Desinstalar la aplicación | La eliminación de los datos de la aplicación también depende de la plataforma; trátelo como no garantizado y reinícielo antes de desinstalarlo |
| Informes de fallos | Retenido por el proveedor bajo su propia política; no recibimos datos de la bóveda para conservar |
| Datos del lado del servidor | Ninguno existe |

**`DAT-09`** No hay borrado silencioso ni eliminación automática de una bóveda. Un corrupto o
La bóveda que no se puede abrir produce una explicación y un reinicio explícito y confirmado, nunca un reinicio automático.
uno. Consulte [M3 §3.5](milestones/m3-encrypted-data-store.md#35-fallo-y-reinicio).

---

## 6. Derechos y solicitudes

Debido a que la organización no posee datos de la bóveda de clientes, el flujo de trabajo habitual de acceso a los sujetos no
aplicar al contenido de la bóveda:

- **Acceso**: el usuario ya tiene los datos en su propio dispositivo.
- **Borrado**: se realiza localmente: elimina registros, restablece la bóveda o elimina datos de la aplicación.
- **Portabilidad**: el contenedor de respaldo es la exportación. Es un documento sellado, no un texto plano.
  volcado, por diseño.
- **Rectificación** — el usuario edita sus propios registros.
- **Objeción al procesamiento**: no hay ningún procesamiento del contenido de la bóveda al que objetar.

**`DAT-10`** Una solicitud que no podemos cumplir es una solicitud sobre datos que no poseemos. donde una solicitud
se refiere a los datos limitados que manejamos: un registro de compra en una tienda de plataforma o un informe de fallas
enviado mientras los informes estaban habilitados: la ruta más rápida es la tienda de la plataforma o la
propio proceso de solicitud del proveedor de informes de fallos.

---

## 7. Postura de cumplimiento, expresada claramente

- **No se reclama ninguna certificación.** Sin informe SOC 2, sin certificado ISO/IEC 27001, sin FIPS 140-3
  validación. Consulte [garantía](assurance.md).
- **El diseño minimiza los datos por arquitectura**, no por política: no hay ningún servidor para
  mal configurado, sin base de datos que violar y sin clave para citar.
- **Obligaciones propias del cliente**: registros de procesamiento, evaluaciones de impacto de transferencias, proveedores
  registros: generalmente se satisfacen con "ningún dato sale del dispositivo excepto por el usuario explícito
  "acción", pero deberías confirmarlo contra tu propio régimen en lugar de confiar en esta página.
- **No describimos que el producto cumpla con una regulación específica.** Cualquier declaración de este tipo
  pertenece a un acuerdo firmado, no a un documento público.

---

## 8. Provenance

Consolida los datos del flujo de datos publicados por hito, en particular
[M0 §3.4](milestones/m0-foundation.md#34-conjunto-de-funciones) para la superficie de cuenta opcional,
[M1 §3.3](milestones/m0-foundation.md#34-conjunto-de-funciones) para el manejo del portapapeles,
[M2](milestones/m1-secret-safe-vault.md#33-higiene-del-portapapeles) para el PIN, y
[M4](milestones/m2-hardware-root-of-trust.md) para las dos rutas de salida, más la local-first
invariante en [00-overview §3](milestones/m4-zero-trust-transfer.md). Sin interno
Se reproduce el diagrama de flujo de datos o el contrato del proveedor.
