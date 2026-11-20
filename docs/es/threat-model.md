# Modelo de amenaza

Contra quién defiende Zafonyx Local, qué activos protege, dónde caen los límites del fideicomiso,
y aquello contra lo que deliberadamente no se defiende.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 a 2.3.0 (enviado); artículos planificados marcados |
| **Identificadores de reclamo** | `THR-nn` |
| **Método** | Modelo basado en activos con categorías STRIDE por límite de fideicomiso |

Este es un resumen escrito para su revisión, no un sustituto de su propia evaluación. donde esta
documento y [preguntas abiertas](open-questions.md) no están de acuerdo, gana la limitación.

---

## 1. Activos

| Activo | Por qué es importante | Donde vive |
|-------|----------------|----------------|
| Secretos de la bóveda | Contraseñas, semillas de códigos de un solo uso, secretos de tarjetas, material de recuperación criptográfica | Texto cifrado en disco; texto sin formato sólo en un búfer que se puede borrar mientras se revela |
| Metadatos de la bóveda | Nombres de categorías, títulos de entradas, notas, recuentos | Confidencial, almacenado como metadatos; sellado dentro de un contenedor de respaldo |
| Clave de bóveda | Una clave de 32 bytes abre todo | Nunca en reposo desenvuelto; lanzado sólo después de la presencia del usuario |
| Credencial del dispositivo | Desbloquea la aplicación; puede sellar una copia del PIN | Nunca transmitido, nunca utilizado como credencial de transferencia |
| Frase de contraseña de respaldo | La única clave de un contenedor del que ha salido el dispositivo | Conocido sólo por el usuario; sin depósito en garantía, no hay recuperación |
| Ficha de emparejamiento | Lleva la entropía para una sesión de transferencia | Mostrado localmente, nunca transmitido |
| Claves privadas de clave de acceso (planificadas) | Autenticación para partes que confían | Texto cifrado en reposo; texto plano sólo al firmar |
| Estado del derecho | Si las superficies pagas están desbloqueadas | Tienda de plataforma; sin licencia del lado del servidor |

**`THR-01`** La confidencialidad de un secreto cubre sus metadatos. Un nombre de categoría o una entrada
El título se trata tan confidencial como la contraseña que aparece al lado.

---

## 2. Límites de confianza```
┌──────────────────────────────────────────────────────────┐
│ Device                                                   │
│  ┌──────────────────────────┐   ┌─────────────────────┐  │
│  │ App process              │   │ Security boundary   │  │
│  │  vault key (in memory)   │──►│  non-exportable     │  │
│  │  wipeable secret buffers │   │  wrapping key       │  │
│  └──────────────────────────┘   └─────────────────────┘  │
│  ┌──────────────────────────┐                            │
│  │ Local storage            │                            │
│  │  ciphertext · wrap record│                            │
│  └──────────────────────────┘                            │
└──────────────────────────────────────────────────────────┘
            │                                   │
            │ untrusted network                 │ platform store
            ▼                                   ▼
   pairing peer / LAN observer          purchase entitlement
```| Límite | Cruzarlo requiere | Qué fracaso expone |
|----------|----------------------|-----------------------|
| Usuario → aplicación | Datos biométricos del sistema operativo, credenciales del dispositivo o PIN de aplicación | Bóveda desbloqueada para esa sesión |
| Aplicación → límite de seguridad | Una operación clave que realiza el límite, nunca una exportación clave | Nada: la clave de envoltorio no se puede leer |
| Aplicación → almacenamiento local | Nada; cualquier cosa que se ejecute ya que el usuario puede leer archivos | Texto cifrado y registro ajustado únicamente |
| Aplicación → red | Una transferencia explícita que inició el usuario | Una carga útil sellada de un solo disparo |
| Aplicación → tienda de plataforma | Una compra o restauración | Estado de derecho; sin datos de bóveda |

---

## 3. Adversarios y cobertura

| # | Adversario | Capacidad | ¿Cubierto? | Cómo |
|---|-----------|-----------|----------|-----|
| **`THR-02`** | Ladrón oportunista | Tiene el dispositivo o una copia de la carpeta de datos de la aplicación; sin credenciales | Sí, en los niveles A–C | El registro ajustado no se puede desenvolver sin presencia |
| **`THR-03`** | Malware como usuario que inició sesión | Lee cualquier archivo que el usuario pueda leer; nunca abre la interfaz de usuario | Sí, en los niveles A–C | Liberar la clave requiere un gesto que el malware no puede falsificar |
| **`THR-04`** | Atacante sin conexión con el nivel PIN de la aplicación | Copia el perfil y aplica fuerza bruta al PIN | **Parcialmente** | Sólo envoltura de memoria dura; un PIN corto es débil. Indicado en la configuración |
| **`THR-05`** | Observador de LAN durante el emparejamiento o la transferencia | Ve cada paquete | Sí | Apretón de manos poscuántico; todo cuerpo sellado; token nunca transmitido |
| **`THR-06`** | Receptor malicioso de una acción | Tiene un código de emparejamiento y PIN válidos | Sí | Unidireccional aplicado por el remitente; ruta de escritura rechazada para la sesión |
| **`THR-07`** | Titular de un archivo de copia de seguridad robado | Tiene el contenedor, no la frase de contraseña | Sí, sujeto a la entropía de la frase de contraseña | Documento completo sellado; no hay metadatos claros; KDF limitado |
| **`THR-08`** | Peer obligando a un intercambio más débil | Versión antigua del protocolo, mensajes reproducidos | Sí | Puerta de versión explícita, sin respaldo; repetición rechazada |
| **`THR-09`** | Proceso del mismo usuario durante una operación criptográfica | Inyecta o engancha mientras la bóveda está abierta | **No** | Riesgo residual declarado; ver §5 |
| **`THR-10`** | Surfista de hombro | Fotografías de la pantalla | En parte | Visualización enmascarada, revelación a pedido, captura de pantalla bloqueada cuando el sistema operativo lo permite |
| **`THR-11`** | Portapapeles y observador de historia | Lee los administradores del portapapeles y el historial del sistema operativo | En parte | Ruta de copia única, borrado automático, historial de plataforma eliminado cuando esté permitido |
| **`THR-12`** | SO o hipervisor comprometido | Control total de la memoria y E/S | **No** | Fuera del alcance de cualquier diseño a nivel de aplicación |

---

## 4. Resumen de zancada

| Categoría | Ejemplo contra este producto | Controlar |
|----------|------------------------------|---------|
| Suplantación de identidad | Un compañero falso respondiendo a una solicitud de emparejamiento | Token de emparejamiento más PIN de sesión; cada rechazo parece idéntico al de su compañero |
| Manipulación | Modificar un encabezado de respaldo o un cuerpo de transferencia | Encabezado completamente autenticado; cada dirección codificada; cualquier cambio rechazado |
| Repudio | — | No aplicable: no hay acción del lado del servidor para repudiar |
| Divulgación de información | Metadatos en una copia de seguridad; secretos en registros o volcados de memoria | Metadatos sellados con contenido; buffers de sólo bytes; el registro excluye contenidos |
| Denegación de servicio | Memoria agotadora con un encabezado KDF diseñado; en cuclillas una ventana de emparejamiento | Límites de parámetros verificados antes de su uso; okupación aceptada como molestia para la disponibilidad |
| Elevación de privilegios | Leer el registro de ajuste para obtener la clave; firma silenciosa de contraseñas | Clave de envoltorio no exportable; puerta de presencia; sin camino de afirmación silenciosa |

---

## 5. Riesgo residual

Aceptados, documentados y no tratados como defectos. Cada uno está indicado en el producto donde un usuario
De lo contrario, asumiría lo contrario.

| Riesgo | Alcance | Por qué aceptado |
|------|-------|--------------|
| Un proceso activo comprometido puede interferir durante una operación criptográfica | Cada plataforma | El ajuste de hardware fortalece las copias fuera de línea y la memoria en reposo, sin que se observe un tiempo de ejecución desde adentro |
| El nivel E (solo PIN) resiste ataques fuera de línea solo por el costo de KDF | Dispositivos sin hardware de seguridad | La pantalla de configuración lo dice y recomienda un gesto del sistema operativo |
| Sin nivel respaldado por chip en Linux (planeado) | Linux | Brecha conocida para la plataforma planificada; el reclamo sellado por hardware tiene el alcance correspondiente |
| La entropía de la frase de contraseña de respaldo es responsabilidad del usuario | Copias de seguridad de archivos | Sólo se aplica una longitud mínima; no hay medidor de fuerza || La contraseña de respaldo perdida es irrecuperable | Copias de seguridad de archivos | Por diseño: sin depósito en garantía, sin servidor, sin puerta trasera |
| Un host de la misma red puede ocupar una ventana de emparejamiento | Transferencia LAN | Molestias de disponibilidad; sin impacto en la confidencialidad |
| Los metadatos son texto sin formato en reposo en el dispositivo | Almacenamiento local | Mismo modelo que los títulos de entrada; los secretos son lo que se cifra y el límite del dispositivo es el límite |
| Un sistema operativo comprometido vence todo lo anterior | Cada plataforma | Ningún control a nivel de aplicación sobrevive |

**`THR-13`** Cada reclamo en este documento cubre datos en reposo y transporte de red. Sin reclamo
aquí sobrevive un sistema operativo comprometido o un proceso inyectado en vivo.

---

## 6. Cobertura por hito

| Hito | Amenaza cerrada o reducida |
|-----------|----------------------|
| M0 | Línea de base: bóveda local, cifrado por secreto, bloqueo de PIN |
| M1 | Duraciones de vida secretas en la memoria, exposición al portapapeles, exposición al volcado de memoria |
| M2 | Robo de claves a nivel de archivos y malware del mismo usuario sin presencia (`THR-02`, `THR-03`) |
| M3 | Corrupción de todo el documento y escrituras parciales; integridad transaccional |
| M4 | Confidencialidad de copia de seguridad, confidencialidad de transferencia, degradación y reproducción (`THR-05`–`THR-08`) |
| M5–M7 (planificado) | Aislamiento de tipo registro; secretos de billetera y clave de acceso; afirmación silenciosa |

---

## 7. Leer un reclamo

- Un reclamo nombra la propiedad, no el mecanismo. Si necesita el mecanismo para llegar a una decisión,
  esa es una pregunta para un acuerdo escrito; consulte [assurance](assurance.md#6-evidencia-bajo-nda).
- Si una plataforma no se menciona en un reclamo, el reclamo no la cubre.
- "Hardware sellado" siempre significa el alcance de cuatro plataformas en
  [criptografía §3](cryptography.md#3-niveles-de-custodia-clave).
- La documentación que parezca reclamar más de lo que permite esta sección debe reportarse, no
  Se supone que es la lectura más fuerte.

---

## 8. Provenance

Consolida el material sobre amenazas publicado por hito: [M2 §2](milestones/m2-hardware-root-of-trust.md#2-problema),
[M4 §1](milestones/m4-zero-trust-transfer.md#1-objetivo), [preguntas abiertas §4](open-questions.md#4-cómo-leer-una-afirmación-de-seguridad-aquí)
- y los invariantes transversales en [00-overview §3](milestones/00-overview.md#3-invariantes-transversales).
No se cita ni reproduce ningún artefacto del modelo de amenaza interna.
