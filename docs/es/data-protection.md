# Protección de datos

Qué almacena Zafonyx Local, dónde lo almacena, qué puede salir del dispositivo y qué terceros
están involucrados. Escrito para un responsable de privacidad o un revisor legal que evalúa un producto
local-first, no un servicio en la nube.

| | |
|---|---|
| **Document status** | Public |
| **Se aplica a** | 2.0 a 2.3.5 (shipped); elementos planned marcados |
| **Identificadores de afirmación** | `DAT-nn` |
| **Punto clave** | No existe ningún servicio que almacene datos de clientes, por lo que la mayoría de las preguntas de privacidad de proveedores se resuelven como «no aplicable» |

Este documento describe cómo está diseñado el producto para manejar datos. No es una opinión legal,
y la ausencia de una certificación se indica en lugar de disimularse; consulte [assurance](assurance.md).

---

## 1. La posición estructural

**`DAT-01`** El producto no opera ningún servidor que almacene datos de bóveda, secretos o datos de cuenta.
No hay sincronización en la nube, clave del lado del servidor, escrow ni copia de seguridad remota. La organización
que fabrica Zafonyx Local, por lo tanto, no retiene, procesa ni tiene acceso a la bóveda de un cliente,
y no puede producirla a petición, incluida una solicitud nuestra a un cliente, o de un
cliente hacia nosotros.

Siguen tres consecuencias, y son la respuesta a gran parte de un cuestionario de proveedor
estándar:

1. No hay ningún procesador de datos que actúe sobre el contenido de la bóveda, porque no se transmite ningún contenido de bóveda.
2. No hay transferencia transfronteriza de datos de bóveda, porque no hay transferencia.
3. No hay un periodo de retención del lado del servidor porque no hay copia del lado del servidor. La retención es
   lo que el usuario guarde en su propio dispositivo.

**`DAT-02`** La organización no es responsable ni encargada del contenido de la bóveda. El usuario
posee sus propios datos; la clave de bóveda nunca sale de su dispositivo.

---

## 2. Inventario de datos

| Datos | Almacenado en el dispositivo | Cifrado | Puede salir del dispositivo |
|------|------------------|-----------|-------------|
| Contraseñas, semillas de códigos de un solo uso, secretos de tarjetas, material de recuperación criptográfica | Sí | Sí, por registro | Solo dentro de un contenedor sellado que el usuario crea o envía |
| Nombres de categoría, títulos de entrada, notas | Sí | Metadatos confidenciales, no cifrados individualmente en reposo | Solo dentro de un contenedor sellado |
| Clave de bóveda | No: en memoria solo tras presencia | n/a | Nunca |
| Registro de envoltura | Sí | Contiene solo la clave envuelta | Nunca |
| PIN de aplicación | No hay copia legible | Sellado por hardware donde esté disponible | Nunca |
| Frase de contraseña de respaldo | No | Nunca almacenada | Nunca |
| Token de emparejamiento | Mostrado, no almacenado | n/a | Nunca transmitido |
| Titularidad de compra | Retenida por la tienda de plataforma | n/a | Solo a la tienda que la emitió |
| Datos de fallo y diagnóstico | Activado por defecto; el usuario puede optar por no participar en Ajustes | No contiene datos de bóveda | Sí, al proveedor de informes de fallos cuando está habilitado |
| Analítica de uso | **Ninguna recogida** | n/a | n/a |

**`DAT-03`** No se recoge analítica del producto. No hay ningún SDK de analítica de producto, ningún
seguimiento del comportamiento y ningún uso de identificadores publicitarios.

**`DAT-04`** El informe de fallos es opcional, está activado por defecto y se puede desactivar en Ajustes.
Excluye el contenido de la bóveda, las contraseñas, el contenido del portapapeles, los PIN, las semillas y los metadatos. Su
carga útil se limita a lo necesario para reproducir un fallo.

---

## 3. Rutas de salida

Existen cuatro rutas: acciones iniciadas por el usuario, informes de fallos activados por defecto (exclusión voluntaria en Ajustes),
o flujos de compra en tienda exigidos por la plataforma. Nada más sale del dispositivo.

| Ruta | Disparador | Contenido | Protección |
|------|---------|---------|------------|
| Exportación de archivo de respaldo | Acción del usuario | Contenedor sellado completo | Sellado bajo una clave derivada de una frase de contraseña; sin metadatos claros; el usuario elige adónde va |
| Transferencia LAN o compartición unidireccional | Acción del usuario, por sesión | Categorías seleccionadas y sus secretos | Sesión post-cuántica autenticada; entrega única; unidireccionalidad aplicada por el emisor |
| Compra de plataforma | Acción del usuario | Transacción de la tienda, como para cualquier app de pago | Gestionada íntegramente por la tienda de la plataforma bajo sus propios términos |
| Informe de fallo | Activado por defecto; el usuario puede optar por no participar | Datos de pila y entorno, sin datos de bóveda | El proveedor es el único tercero que recibe algo |

**`DAT-05`** El PIN de bloqueo del dispositivo nunca se transmite, nunca se usa como credencial de transferencia y
nunca se almacena en forma legible. La compartición usa un PIN por sesión que se muestra en el dispositivo emisor.

**`DAT-06`** Un archivo de respaldo está bajo el control del usuario en el momento en que se escribe. Dónde se
almacena, quién puede leerlo y cuánto tiempo se conserva son decisiones del usuario, no nuestras. Una
frase de contraseña débil debilita el contenedor con independencia del KDF.

---

## 4. Terceros

| Parte | Rol | Datos recibidos |
|-------|------|---------------|
| Apple App Store, Google Play, Microsoft Store | Procesar la compra única y la restauración | Datos de transacción y titularidad, como para cualquier app de pago |
| Proveedor opcional de informes de fallos | Recibe cargas útiles de fallos mientras los informes están habilitados (activado por defecto; exclusión voluntaria en Ajustes) | Datos técnicos de fallos, nunca datos de bóveda |
| Proveedores opcionales de inicio de sesión social (Google, Apple) | Solo si el usuario elige ese inicio de sesión para la superficie del perfil | El hecho de iniciar sesión y el perfil básico que comparte el proveedor |

**`DAT-07`** El inicio de sesión social es opcional y solo afecta a la superficie de cuenta y perfil. La
bóveda funciona completamente en modo invitado y ninguna función de la bóveda depende de una cuenta iniciada. Un usuario que
nunca inicia sesión no envía nada a un proveedor de identidad.

**`DAT-08`** Ningún otro tercero está involucrado. No hay proveedor de analítica, red
publicitaria, intermediario de datos ni subencargado que maneje el contenido de la bóveda.

---

## 5. Retención y eliminación

| Situación | Qué ocurre |
|-----------|--------------|
| Uso normal | Los datos permanecen en el dispositivo hasta que el usuario los elimina |
| Eliminar una entrada o registro | Ese registro se elimina del almacén |
| Restablecimiento explícito | Se pide al usuario que confirme y luego se eliminan la bóveda y su registro de envoltura |
| Desinstalar la app | La eliminación de los datos de la app depende de la plataforma; trátelo como no garantizado y restablézcalo antes de desinstalar |
| Informes de fallos | Retenidos por el proveedor bajo su propia política; no recibimos datos de bóveda que conservar |
| Datos del lado del servidor | No existen |

**`DAT-09`** No hay borrado silencioso ni eliminación automática de una bóveda. Una bóveda
corrupta o que no se puede abrir produce una explicación y un restablecimiento explícito y confirmado, nunca uno
automático. Consulte [M3 §3.5](milestones/m3-encrypted-data-store.md#35-fallo-y-reinicio).

---

## 6. Derechos y solicitudes

Dado que la organización no posee datos de bóveda de clientes, el flujo habitual de acceso de los interesados no se
aplica al contenido de la bóveda:

- **Acceso**: el usuario ya tiene los datos en su propio dispositivo.
- **Borrado**: se realiza localmente: elimina registros, restablece la bóveda o elimina datos de la app.
- **Portabilidad**: el contenedor de respaldo es la exportación. Es un documento sellado, no un volcado
  en texto plano, por diseño.
- **Rectificación**: el usuario edita sus propios registros.
- **Oposición al procesamiento**: no hay ningún procesamiento del contenido de la bóveda al que oponerse.

**`DAT-10`** Una solicitud que no podemos cumplir es una solicitud sobre datos que no poseemos. Cuando una solicitud
se refiere a los datos limitados que manejamos —un registro de compra en una tienda de plataforma o un informe de fallo
enviado mientras los informes estaban habilitados— la ruta más rápida es la tienda de la plataforma o el
propio proceso de solicitud del proveedor de informes de fallos.

---

## 7. Postura de cumplimiento, expresada claramente

- **No se afirma ninguna certificación.** Sin informe SOC 2, sin certificado ISO/IEC 27001, sin validación
  FIPS 140-3. Consulte [assurance](assurance.md).
- **El diseño minimiza los datos por arquitectura**, no por política: no hay ningún servidor que
  configurar mal, ninguna base de datos que vulnerar y ninguna clave que citar.
- **Obligaciones propias del cliente**: registros de procesamiento, evaluaciones de impacto de transferencias, registros
  de proveedores: generalmente se satisfacen con «ningún dato sale del dispositivo salvo por acción
  explícita del usuario», pero debería confirmarlo contra su propio régimen en lugar de confiar en esta página.
- **No describimos que el producto cumpla una regulación específica.** Cualquier declaración de ese tipo
  pertenece a un acuerdo firmado, no a un documento público.

---

## 8. Provenance

Consolida los datos del flujo de datos publicados por hito, en particular
[M0 §3.4](milestones/m0-foundation.md#34-conjunto-de-funciones) para la superficie de cuenta opcional,
[M1 §3.3](milestones/m1-secret-safe-vault.md#33-higiene-del-portapapeles) para el manejo del portapapeles,
[M2](milestones/m2-hardware-root-of-trust.md) para el PIN, y
[M4](milestones/m4-zero-trust-transfer.md) para las dos rutas de salida, más el invariante
local-first en [00-overview §3](milestones/00-overview.md#3-invariantes-transversales). No se
reproduce ningún diagrama de flujo de datos interno ni contrato de proveedor.
