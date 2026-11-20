# Preguntas frecuentes sobre empresas

Respuestas en forma de adquisiciones para un comprador comercial. Cada respuesta es breve y apunta al
documento que contiene los detalles, por lo que se puede completar un cuestionario sin una llamada de ventas y
sin acuerdo de confidencialidad.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 a 2.3.0 (enviado); artículos planificados marcados |
| **Usar con** | [cryptography](cryptography.md), [threat model](threat-model.md), [data protection](data-protection.md), [assurance](assurance.md) |

---

## 1. Empiece aquí: qué tipo de producto es este

La mayoría de los cuestionarios de proveedores asumen un servicio. Ésta es una aplicación local, lo que supone un gran
bloque de preguntas estándar inaplicables en lugar de respondidas.

| Pregunta | Respuesta |
|----------|--------|
| ¿Dónde se alojan los datos de los clientes? | En el propio dispositivo del cliente. No operamos ningún servicio que lo almacene — `DAT-01` |
| ¿Qué regiones procesan los datos de los clientes? | Ninguno. No hay ningún procesamiento del lado del servidor para localizar |
| ¿Quiénes son los subprocesadores? | Ninguno para el contenido del almacén. Las tiendas de plataforma se encargan de las compras; un reportero de fallas opcional recibe solo datos de fallas — `DAT-08` |
| ¿Cuál es el plazo de conservación de los datos? | Lo que el cliente conserve localmente. No existe ninguna copia del lado del servidor — `DAT-09` |
| ¿Puedes acceder a nuestra bóveda? | No. La clave de la bóveda nunca sale del dispositivo — `CRY-01` |
| ¿Se pueden producir datos bajo una solicitud legal? | No tenemos datos de bóveda para producir. Esto se afirma como un hecho estructural, no como una promesa política — `DAT-01` |
| ¿Cuál es el RTO/RPO para una interrupción del servicio? | No aplicable: sin servicio. La disponibilidad está limitada por el dispositivo y la tienda de la plataforma |

**Si una fila del cuestionario no puede responderse como "no aplicable", dígalo por escrito en lugar de
adivinar.** Una respuesta incorrecta en un formulario de proveedor es peor que un espacio en blanco.

---

## 2. Despliegue y plataformas

| Pregunta | Respuesta |
|----------|--------|
| ¿Qué plataformas? | Windows, macOS, iOS y Android, desde una interfaz compartida. Se planea Linux; web no es compatible |
| ¿Existe un agente, una extensión del navegador o un servicio en segundo plano? | No. La aplicación es el cliente; no hay ningún componente de servidor ni extensión requerida |
| ¿Cómo se implementa en una empresa? | Instalación por dispositivo a través de la distribución normal de aplicaciones de la plataforma. No existe una compilación específica de MDM; se aplica la gestión de plataforma estándar |
| ¿Requiere una cuenta? | No. El uso de invitados es una ruta de primera clase: `DAT-07` |
| ¿Funciona sin conexión? | Completamente, incluido el desbloqueo pago una vez que la tienda haya verificado el derecho |
| ¿Existe una consola de administración? | No, y no hay ninguno previsto. No existe un lugar central donde existan datos de la bóveda o listas de usuarios |
| ¿Cómo se entregan las actualizaciones? | A través de las tiendas de la plataforma, que las firman — `ASR-05` |
| ¿Podemos fijar una versión? | Según la capacidad de administración de aplicaciones de su plataforma; una línea reemplazada sólo recibe correcciones críticas |

---

## 3. Criptografía

| Pregunta | Respuesta |
|----------|--------|
| ¿Qué protege los secretos en reposo? | AES-256-GCM, por secreto, nuevo nonce cada vez — `CRY-04` |
| ¿Dónde vive la clave de la bóveda? | Nunca en reposo desenvuelto; envuelto por una clave no exportable en el chip de seguridad del dispositivo o en el almacén de claves del sistema operativo: `CRY-01`, `CRY-13` |
| ¿Se libera la clave sin que el usuario intervenga? | No, en niveles respaldados por chips. Se requiere presencia una vez por inicio de la aplicación: `CRY-13` |
| ¿Es poscuántico? | El protocolo de enlace de transferencia utiliza ML-KEM-768, efímero por sesión: "CRY-06". El cifrado de bóveda simétrico no se ve afectado por esa clase de ataque |
| ¿Qué KDF protege un archivo de copia de seguridad? | Argon2id, con memoria dura, parámetros transportados en el contenedor y límites verificados antes de su uso — `CRY-05` |
| ¿Está validado por FIPS? | No. Se siguen los estándares nombrados; no se reclama ninguna validación — [assurance §3](assurance.md#3-lo-que-no-está-verificado) |
| ¿Puedes cambiar la clave de nuestra bóveda? | No. La clave de la bóveda es de larga duración por diseño y no existe ningún depósito en garantía — `CRY-02` |
| ¿Qué pasa si dejamos caer un dispositivo a un lago? | Los datos se han ido. No existe un camino de recuperación, por diseño |

---

## 4. Control de acceso y autenticación

| Pregunta | Respuesta |
|----------|--------|
| ¿Cómo se autentican los usuarios en la bóveda? | Datos biométricos del sistema operativo, credenciales del dispositivo o PIN de la aplicación, según el nivel que admita el dispositivo |
| ¿Está disponible SSO o SAML? | No. No hay ningún servidor con el que federarse ni una identidad central que afirmar |
| ¿Está disponible MFA? | La bóveda no tiene un inicio de sesión remoto basado en contraseña para proteger. La puerta de presencia es el control; los códigos basados ​​en tiempo existen para las cuentas del usuario, no para nuestro producto |
| ¿Cómo se maneja la separación de privilegios? | La aplicación se ejecuta como el usuario; la separación es entre el usuario y el límite del chip de seguridad, no entre los roles de la aplicación — [threat model §2](threat-model.md#2-límites-de-confianza) || ¿Qué sucede después de repetidos intentos fallidos de PIN? | Una cantidad limitada de fallas desencadena un tiempo de reutilización y un nivel respaldado por chip también alcanza el límite de reintentos de hardware. Se retienen los umbrales exactos: consulte [disclosure model](documentation-set.md#modelo-de-divulgación) |

---

## 5. Protección de datos y privacidad

| Pregunta | Respuesta |
|----------|--------|
| ¿Qué datos personales recopila? | Ninguno a través del producto. Sin telemetría, sin análisis, sin identificadores de publicidad — `DAT-03` |
| ¿Hay telemetría que debemos desactivar? | No hay análisis de productos. Los informes de fallos están activados de forma predeterminada y se pueden desactivar en Configuración; excluye los datos de la bóveda — `DAT-04` |
| ¿Cómo se cifran los datos en tránsito? | Las cargas útiles de transferencia están selladas bajo una sesión post-cuántica autenticada - `CRY-07` |
| ¿Cómo se cifran los datos en reposo? | Cifrado autenticado por secreto, más un almacén relacional cifrado: `CRY-04`, `CRY-11` |
| ¿Admite los requisitos de residencia de datos? | No hay datos del lado del servidor para colocar en una región |
| ¿Cómo eliminamos nuestros datos? | Localmente: elimine registros, ejecute el reinicio explícito o elimine datos de la aplicación. Una desinstalación puede dejar datos de la aplicación en algunas plataformas, así que reiníciela primero — `DAT-09` |
| ¿Cumple con el RGPD? | No hacemos declaraciones de cumplimiento en público. La arquitectura minimiza los datos personales a casi cero; evalúe eso frente a su propio régimen — [data protection §7](data-protection.md#7-postura-de-cumplimiento-expresada-claramente) |

---

## 6. Gestión y aseguramiento de vulnerabilidades

| Pregunta | Respuesta |
|----------|--------|
| ¿Tiene una política de divulgación? | Sí — [SECURITY.md](SECURITY.md), alineado con ISO/IEC 29147 e ISO/IEC 30111 |
| ¿Qué tan rápido se reconoce un informe? | Objetivo de 5 días hábiles; evaluación 10; solución de alta gravedad 30. Objetivos, no compromisos — [assurance §5](SECURITY.md) |
| ¿Está auditado? | Aún no. Sin SOC 2, sin ISO/IEC 27001, sin informe de prueba de penetración: «ASR-04» |
| ¿Tienes una recompensa por errores? | No, y ninguno está implícito |
| ¿Podemos ver tu SBOM? | Aún no publicado; disponible previa solicitud, publicación prevista — [assurance §3](assurance.md#3-lo-que-no-está-verificado) |
| ¿Tiene un ciclo de vida de desarrollo seguro? | El desarrollo sigue el vocabulario NIST SP 800-218; no se reclama ninguna certificación y no se publica ningún proceso de excepción |
| ¿Qué sucede cuando un hallazgo contradice una afirmación publicada? | La documentación se corrige junto con el código: `ASR-08` |

---

## 7. Qué responderemos y qué no responderemos públicamente

**Responderé públicamente, en estos documentos**: primitivas y parámetros a nivel de clase, clave
niveles de custodia, cobertura de amenazas, rutas de salida, terceros, riesgo residual, estado de liberación.

**Responderá bajo un acuerdo escrito** — ver
[assurance §6](assurance.md#6-evidencia-bajo-nda): detalle de custodia por plataforma, evidencia de prueba,
esquemas y formatos de cables para un integrador, recorrido por la arquitectura y lista actual de problemas conocidos.

**No responderé en absoluto**: cualquier cosa que permita al lector apuntar a una compilación específica y cualquier
declaración de cumplimiento con la que no hemos sido evaluados.

---

## 8. Comercial y ciclo de vida

| Pregunta | Respuesta |
|----------|--------|
| Modelo de licencia | Compra única por tienda de plataforma, restaurada tras reinstalar. Sin suscripción, sin servidor de licencias |
| ¿Se aplica la licencia en el lado del servidor? | No existe ningún servidor. El derecho se verifica con la tienda de la plataforma |
| ¿Cuál es el canal de soporte? | El rastreador de problemas públicos de este repositorio para preguntas sobre documentación; el canal privado en [SECURITY.md](SECURITY.md) para vulnerabilidades |
| ¿Cuál es la hoja de ruta? | 2.4.0 tarjetas bancarias tipo billetera, 2.5.0 registros de respaldo de criptomonedas, 2.6.0 claves de acceso. Todos son de diseño, no enviados — ver [milestones](SECURITY.md) |
| ¿Qué pasa si el vendedor desaparece? | La bóveda es local y el formato está documentado a nivel de diseño; Los contenedores de respaldo son autónomos. La legibilidad a largo plazo depende de la disponibilidad de la tienda de la plataforma y de que el formato del texto cifrado permanezca estable — `CRY-02` |

---

## 9. Provenance

Las respuestas se consolidan [cryptography](cryptography.md), [threat model](threat-model.md),
[data protection](cryptography.md), [assurance](threat-model.md) y los documentos de hitos.
No se reproduce ningún material de ventas, contrato o respuesta a cuestionarios internos.
