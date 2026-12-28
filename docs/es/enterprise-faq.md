# Preguntas frecuentes sobre empresas

Respuestas en forma de adquisiciones para un comprador comercial. Cada respuesta es breve y apunta al
documento que contiene los detalles, de modo que se pueda completar un cuestionario sin una llamada de ventas y
sin acuerdo de confidencialidad.

| | |
|---|---|
| **Document status** | Public |
| **Se aplica a** | 2.0 a 2.4.1 (shipped); elementos planned marcados |
| **Úsese con** | [cryptography](cryptography.md), [threat model](threat-model.md), [data protection](data-protection.md), [assurance](assurance.md) |

---

## 1. Empiece aquí: qué tipo de producto es este

La mayoría de los cuestionarios de proveedores asumen un servicio. Esta es una aplicación local, lo que hace que un gran
bloque de preguntas estándar sea inaplicable en lugar de responderse.

| Pregunta | Respuesta |
|----------|--------|
| ¿Dónde se alojan los datos de los clientes? | En el propio dispositivo del cliente. Ningún servicio almacena datos de la bóveda — `DAT-01` |
| ¿Qué regiones procesan los datos de los clientes? | Ninguna región procesa datos de la bóveda; no salen del dispositivo. La compilación de máquina única registra un pedido y una titularidad con el servicio de pagos del vendedor |
| ¿Quiénes son los subencargados? | Ninguno para el contenido de la bóveda. Las tiendas de plataforma gestionan las compras o, para la compilación de máquina única, lo hace el servicio de pagos del vendedor; un proveedor opcional de informes de fallos recibe solo datos de fallos — `DAT-08`, `DAT-11` |
| ¿Cuál es el periodo de retención de los datos? | Lo que el cliente conserve localmente. No existe ninguna copia del lado del servidor de los datos de la bóveda — `DAT-09` |
| ¿Puede acceder a nuestra bóveda? | No. La clave de bóveda nunca sale del dispositivo — `CRY-01` |
| ¿Se pueden producir datos bajo una solicitud legal? | No tenemos datos de bóveda que producir. Esto se afirma como un hecho estructural, no como una promesa política — `DAT-01` |
| ¿Cuál es el RTO/RPO para una interrupción del servicio? | No aplicable: no hay ningún servicio cuya interrupción afecte a la bóveda. La disponibilidad está limitada por el dispositivo |

**Si una fila del cuestionario no puede responderse como «no aplicable», dígalo por escrito en lugar de
adivinar.** Una respuesta incorrecta en un formulario de proveedor es peor que un espacio en blanco.

---

## 2. Despliegue y plataformas

| Pregunta | Respuesta |
|----------|--------|
| ¿Qué plataformas? | Windows, macOS, iOS/iPadOS y Android, desde una interfaz compartida. Linux está planned; no hay bóveda web, y no está planned a corto plazo |
| ¿Existe un agente, una extensión del navegador o un servicio en segundo plano? | Sin componente de servidor que usted opere y sin extensión del navegador requerida. En macOS y Windows la app incluye un agente SSH que firma a través de la bóveda tras aprobación por solicitud. El Autollenado de contraseñas usa el proveedor del SO en Apple y Android; en Windows, los campos de entrada están preparados para una extensión del navegador que aún no se ha enviado, y la autoescritura integrada en la app está disponible hoy |
| ¿Cómo se despliega en una empresa? | Instalación por dispositivo a través de la distribución normal de apps de la plataforma. No existe una compilación específica de MDM; se aplica la gestión de plataforma estándar |
| ¿Requiere una cuenta? | No. No hay sistema de cuentas; la bóveda se abre directamente y Perfil es información de uso local más Restaurar compras — `DAT-07` |
| ¿Funciona sin conexión? | Completamente, incluido el desbloqueo de pago una vez verificada la titularidad — por la tienda de plataforma o, para la compilación de máquina única, por una comprobación previa contra el endpoint de titularidad del vendedor |
| ¿Existe una consola de administración? | No, y no hay ninguna prevista. No existe un lugar central donde existan datos de bóveda o listas de usuarios |
| ¿Cómo se entregan las actualizaciones? | A través de las tiendas de la plataforma, que las firman — `ASR-05`. La compilación de máquina única lee además una definición de actualización del endpoint de actualizaciones del vendedor |
| ¿Podemos fijar una versión? | Según la capacidad de gestión de apps de su plataforma; una línea sustituida solo recibe correcciones críticas |

---

## 3. Criptografía

| Pregunta | Respuesta |
|----------|--------|
| ¿Qué protege los secretos en reposo? | AES-256-GCM, por secreto, nonce nuevo cada vez — incluidas las claves privadas SSH, los secretos de claves de API y las claves privadas de pares de claves — `CRY-04` |
| ¿Dónde vive la clave de bóveda? | Nunca en reposo desenvuelta; envuelta por una clave no exportable en el chip de seguridad del dispositivo o el llavero del SO — `CRY-01`, `CRY-13` |
| ¿Se libera la clave sin que intervenga el usuario? | No, en niveles respaldados por chip. Se requiere presencia una vez por inicio de la app — `CRY-13` |
| ¿Es post-cuántico? | El handshake de transferencia usa ML-KEM-768, efímero por sesión — `CRY-06`. El cifrado simétrico de la bóveda no se ve afectado por esa clase de ataque |
| ¿Qué KDF protege un archivo de copia de seguridad? | Argon2id, con memoria dura, parámetros transportados en el contenedor y límites verificados antes de su uso — `CRY-05` |
| ¿Está validado por FIPS? | No. Se siguen los estándares nombrados; no se afirma ninguna validación — [assurance §3](assurance.md#3-lo-que-no-está-verificado) |
| ¿Puede cambiar la clave de nuestra bóveda? | No. La clave de bóveda es de larga duración por diseño y no existe ningún escrow — `CRY-02` |
| ¿Qué pasa si dejamos caer un dispositivo a un lago? | Los datos se han ido. No existe una ruta de recuperación, por diseño |

---

## 4. Control de acceso y autenticación

| Pregunta | Respuesta |
|----------|--------|
| ¿Cómo se autentican los usuarios ante la bóveda? | Datos biométricos del SO, credencial del dispositivo o PIN de aplicación, según el nivel que admita el dispositivo |
| ¿Está disponible SSO o SAML? | No. No operamos ningún servicio de identidad, y no hay ninguna identidad central que afirmar |
| ¿Está disponible MFA? | La bóveda no tiene un inicio de sesión remoto basado en contraseña que proteger. La puerta de presencia es el control; los códigos basados en tiempo existen para las cuentas del usuario, no para nuestro producto |
| ¿Cómo se maneja la separación de privilegios? | La app se ejecuta como el usuario; la separación es entre el usuario y el límite del chip de seguridad, no entre roles de la app — [threat model §2](threat-model.md#2-límites-de-confianza) |
| ¿Cómo se usan las claves SSH? | Se almacenan como entradas de clave SSH de la bóveda. En macOS y Windows, el agente SSH opcional firma con ellas tras aprobación por solicitud y borra la clave de la memoria de trabajo; los hosts de una entrada limitan qué servidores reciben esa clave. iOS y Android almacenan entradas de clave SSH pero no ejecutan el agente |
| ¿Qué sucede tras repetidos intentos fallidos de PIN? | Un número acotado de fallos activa un tiempo de reutilización y un nivel respaldado por chip alcanza además el límite de reintentos de hardware. Los umbrales exactos se retienen: consulte el [modelo de divulgación](documentation-set.md#modelo-de-divulgación) |

---

## 5. Protección de datos y privacidad

| Pregunta | Respuesta |
|----------|--------|
| ¿Qué datos personales recopila? | Ninguno a través del producto. Sin telemetría, sin analítica, sin identificadores publicitarios — `DAT-03` |
| ¿Hay telemetría que debamos desactivar? | No hay analítica de producto. Los informes de fallos están activados por defecto y se pueden desactivar en Ajustes; excluyen los datos de la bóveda — `DAT-04` |
| ¿Cómo se cifran los datos en tránsito? | Las cargas útiles de transferencia están selladas bajo una sesión post-cuántica autenticada — `CRY-07` |
| ¿Cómo se cifran los datos en reposo? | Cifrado autenticado por secreto, más un almacén relacional cifrado — `CRY-04`, `CRY-11` |
| ¿Admite requisitos de residencia de datos? | No hay datos de la bóveda en un servidor que ubicar en una región. Los registros de pedidos y titularidad de la compilación de máquina única residen con el servicio de pagos |
| ¿Cómo eliminamos nuestros datos? | Localmente: elimine registros, ejecute el restablecimiento explícito o elimine los datos de la app. Una desinstalación puede dejar datos de la app en algunas plataformas, así que restablézcalo primero — `DAT-09` |
| ¿Cumple el RGPD? | No hacemos declaraciones de cumplimiento en público. La arquitectura minimiza los datos personales a casi cero; evalúe eso frente a su propio régimen — [data protection §7](data-protection.md#7-postura-de-cumplimiento-expresada-claramente) |

---

## 6. Gestión y aseguramiento de vulnerabilidades

| Pregunta | Respuesta |
|----------|--------|
| ¿Tiene una política de divulgación? | Sí — [SECURITY.md](SECURITY.md), alineada con ISO/IEC 29147 e ISO/IEC 30111 |
| ¿Qué tan rápido se acusa un informe? | Objetivo de 5 días hábiles; evaluación 10; corrección de alta gravedad 30. Objetivos, no compromisos — [assurance §5](assurance.md#5-gestión-de-vulnerabilidades) |
| ¿Está auditado? | Aún no. Sin SOC 2, sin ISO/IEC 27001, sin informe de prueba de penetración — `ASR-04` |
| ¿Tiene un bug bounty? | No, y ninguno está implícito |
| ¿Podemos ver su SBOM? | Aún no publicado; disponible bajo solicitud, publicación planned — [assurance §3](assurance.md#3-lo-que-no-está-verificado) |
| ¿Tiene un ciclo de vida de desarrollo seguro? | El desarrollo sigue el vocabulario NIST SP 800-218; no se afirma ninguna certificación y no se publica ningún proceso de excepción |
| ¿Qué sucede cuando un hallazgo contradice una afirmación publicada? | La documentación se corrige junto con el código — `ASR-08` |

---

## 7. Qué responderemos y qué no responderemos públicamente

**Responderemos públicamente, en estos documentos**: primitivas y parámetros a nivel de clase, niveles
de custodia de clave, cobertura de amenazas, rutas de salida, terceros, riesgo residual, estado de versiones.

**Responderemos bajo un acuerdo escrito** — véase
[assurance §6](assurance.md#6-evidencia-bajo-nda): detalle de custodia por plataforma, evidencia de prueba,
esquemas y formatos de cable para un integrador, recorrido por la arquitectura y lista actual de problemas conocidos.

**No responderemos en absoluto**: cualquier cosa que permita al lector apuntar a una compilación específica, y cualquier
declaración de cumplimiento con la que no hayamos sido evaluados.

---

## 8. Comercial y ciclo de vida

| Pregunta | Respuesta |
|----------|--------|
| Modelo de licencia | Plan gratuito con límites de elementos y transferencias; una compra única a través de las tiendas de plataforma o directamente para la compilación de máquina única desbloquea recuentos y transferencias ilimitados y se restaura tras reinstalar. Sin suscripción |
| ¿Se aplica la licencia del lado del servidor? | No. La titularidad se verifica con la tienda de plataforma o, para la compilación de máquina única, contra el endpoint de titularidad del vendedor; la bóveda en sí nunca depende de que esa comprobación tenga éxito |
| ¿Cuál es el canal de soporte? | El rastreador de issues público de este repositorio para preguntas sobre documentación; el canal privado en [SECURITY.md](SECURITY.md) para vulnerabilidades |
| ¿Cuál es la hoja de ruta? | 2.3.4 Autollenado de contraseñas, 2.3.8 tipos de entrada de la bóveda y agente SSH, y 2.4.0 claves de acceso (todas shipped); 2.5.0 tarjetas bancarias de cartera y registros de respaldo de criptomonedas (planned) — véase [milestones](milestones/00-overview.md) |
| ¿Qué pasa si el vendedor desaparece? | La bóveda es local y el formato está documentado a nivel de diseño; los contenedores de respaldo son autónomos. La legibilidad a largo plazo depende de que el formato del texto cifrado permanezca estable y, para un desbloqueo de pago, de la disponibilidad de la tienda o de una titularidad ya verificada — `CRY-02` |

---

## 9. Provenance

Las respuestas consolidan [cryptography](cryptography.md), [threat model](threat-model.md),
[data protection](data-protection.md), [assurance](assurance.md) y los documentos de hitos.
No se reproduce ningún material de ventas, contrato ni respuesta a cuestionarios internos.
