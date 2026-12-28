# Modelo de amenazas

Contra quién defiende Zafonyx Local, qué activos protege, dónde caen los límites de confianza,
y aquello contra lo que deliberadamente no se defiende.

| | |
|---|---|
| **Document status** | Public |
| **Se aplica a** | 2.0 a 2.4.1 (shipped); elementos planned marcados |
| **Identificadores de afirmación** | `THR-nn` |
| **Método** | Modelo basado en activos con categorías STRIDE por límite de confianza |

Este es un resumen escrito para su revisión, no un sustituto de su propia evaluación. Donde este
documento y [preguntas abiertas](open-questions.md) no estén de acuerdo, gana la limitación.

---

## 1. Activos

| Activo | Por qué importa | Dónde vive |
|-------|----------------|----------------|
| Secretos de la bóveda | Contraseñas de inicio de sesión, semillas de autenticador, claves privadas SSH, secretos de claves de API, claves privadas de pares de claves, claves privadas de claves de acceso, secretos de tarjetas (planned), material de recuperación criptográfica (planned) | Texto cifrado en disco; texto plano solo en un búfer borrable mientras se revela |
| Metadatos de la bóveda | Nombres de categoría, títulos de entrada, notas, nombres de usuario, hosts de destino, endpoints de API, claves públicas, recuentos | Confidenciales, almacenados como metadatos; sellados dentro de un contenedor de respaldo |
| Clave de bóveda | Una clave de 32 bytes abre todo | Nunca en reposo desenvuelta; liberada solo tras presencia del usuario |
| Credencial del dispositivo | Desbloquea la app; puede sellar una copia del PIN | Nunca transmitida, nunca usada como credencial de transferencia |
| Frase de contraseña de respaldo | La única clave de un contenedor que ha salido del dispositivo | Conocida solo por el usuario; sin escrow, sin recuperación |
| Token de emparejamiento | Lleva la entropía de una sesión de transferencia | Mostrado localmente, nunca transmitido |
| Claves privadas de claves de acceso | Autenticación ante partes confiables | Texto cifrado en reposo; texto plano solo al firmar |
| Concesiones del agente SSH | Aprobaciones recordadas durante la vida de un proceso | Solo en memoria; se descartan cuando la bóveda se bloquea o el agente se desactiva |
| Copia local de Autollenado (Apple) | Campos de inicio de sesión que la extensión de Autollenado del sistema puede ofrecer | Sellada bajo una clave derivada por propósito en el dispositivo; se borra cuando la bóveda se bloquea o el Autollenado se desactiva |
| Estado de titularidad | Si las superficies pagas están desbloqueadas | Tienda de plataforma o, para la compilación de máquina única, el servicio de pagos del vendedor; nunca datos de la bóveda |

**`THR-01`** La confidencialidad de un secreto cubre sus metadatos. Un nombre de categoría o un título
de entrada se trata con la misma confidencialidad que la contraseña que aparece a su lado.

---

## 2. Límites de confianza

```
┌──────────────────────────────────────────────────────────┐
│ Dispositivo                                              │
│  ┌──────────────────────────┐   ┌─────────────────────┐  │
│  │ Proceso de la app        │   │ Límite de seguridad │  │
│  │  clave de bóveda (en memoria)│──►│  no exportable   │  │
│  │  búferes de secretos borrables│  │  clave de envoltura│ │
│  └──────────────────────────┘   └─────────────────────┘  │
│  ┌──────────────────────────┐                            │
│  │ Almacenamiento local     │                            │
│  │  texto cifrado · registro de envoltura│                │
│  └──────────────────────────┘                            │
└──────────────────────────────────────────────────────────┘
            │                                   │
            │ red no confiable                  │ tienda / servicio de pagos
            ▼                                   ▼
   par de emparejamiento / observador LAN   titularidad de compra
```

| Límite | Cruzarlo requiere | Qué fallo expone |
|----------|----------------------|-----------------------|
| Usuario → app | Datos biométricos del SO, credencial del dispositivo o PIN de aplicación | Bóveda desbloqueada para esa sesión |
| App → límite de seguridad | Una operación de clave que realiza el límite, nunca una exportación de clave | Nada: la clave de envoltura no se puede leer |
| App → almacenamiento local | Nada; cualquier cosa que se ejecute como el usuario puede leer archivos | Solo texto cifrado y registro de envoltura |
| App → red | Una transferencia explícita iniciada por el usuario, o la llamada de actualización, pedido o titularidad de la compilación de máquina única | Una carga útil sellada de una sola entrega; una consulta de versión o titularidad, o metadatos de pedido |
| App → tienda de plataforma o servicio de pagos | Una compra o restauración | Estado de titularidad; sin datos de bóveda |

---

## 3. Adversarios y cobertura

| # | Adversario | Capacidad | ¿Cubierto? | Cómo |
|---|-----------|-----------|----------|-----|
| **`THR-02`** | Ladrón oportunista | Tiene el dispositivo o una copia de la carpeta de datos de la app; sin credenciales | Sí, en niveles A–C | El registro de envoltura no se puede desenvolver sin presencia |
| **`THR-03`** | Malware como usuario que inició sesión | Lee cualquier archivo que el usuario pueda leer; nunca abre la interfaz | Sí, en niveles A–C | Liberar la clave requiere un gesto que el malware no puede falsificar |
| **`THR-04`** | Atacante sin conexión con el nivel de PIN de aplicación | Copia el perfil y aplica fuerza bruta al PIN | **Parcialmente** | Solo envoltura con memoria dura; un PIN corto es débil. Indicado en la configuración |
| **`THR-05`** | Observador de LAN durante el emparejamiento o la transferencia | Ve cada paquete | Sí | Handshake post-cuántico; todo el cuerpo sellado; token nunca transmitido |
| **`THR-06`** | Receptor malicioso de una compartición | Tiene un código de emparejamiento y PIN válidos | Sí | Unidireccionalidad aplicada por el emisor; ruta de escritura rechazada para la sesión |
| **`THR-07`** | Titular de un archivo de copia de seguridad robado | Tiene el contenedor, no la frase de contraseña | Sí, sujeto a la entropía de la frase de contraseña | Documento completo sellado; sin metadatos claros; KDF limitado |
| **`THR-08`** | Par que fuerza un intercambio más débil | Versión antigua de protocolo, mensajes rejugados | Sí | Puerta de versión explícita, sin respaldo; repetición rechazada |
| **`THR-09`** | Proceso del mismo usuario durante una operación criptográfica | Inyecta o engancha mientras la bóveda está abierta | **No** | Riesgo residual declarado; véase §5 |
| **`THR-10`** | Espía de hombro | Fotografía la pantalla | En parte | Visualización enmascarada, revelación a demanda, captura de pantalla bloqueada cuando el SO lo permite |
| **`THR-11`** | Observador del portapapeles y del historial | Lee los gestores del portapapeles y el historial del SO | En parte | Ruta de copia única, borrado acotado por tipo, borrado al volver a la app, interruptor para desactivar el portapapeles; historial de plataforma eliminado cuando está permitido, y la entrega armada de Windows teclea el secreto sin escribir en el portapapeles |
| **`THR-12`** | SO o hipervisor comprometido | Control total de memoria y E/S | **No** | Fuera del alcance de cualquier diseño a nivel de aplicación |
| **`THR-14`** | Proceso local que solicita una firma SSH | Se ejecuta como el usuario que inició sesión; pide al agente SSH que firme | Sí, sujeto al estado de la bóveda | La bóveda debe estar desbloqueada; cada solicitud pide aprobación en la app y confirma la identidad con autenticación del SO/dispositivo cuando está disponible; la aprobación recordada solo existe en memoria hasta el bloqueo; los hosts opcionales de la entrada limitan qué servidores reciben la clave; la clave se usa solo para firmar y se borra después |
| **`THR-15`** | App o sitio web malicioso que solicita el Autollenado de contraseñas | Presenta una identidad de sitio o app al proveedor de Autollenado del sistema | En parte | Solo se ofrecen entradas de inicio de sesión con un sitio coincidente o una app vinculada; el proveedor del sistema entrega el relleno; se requiere presencia del usuario; sin portapapeles; bloquear la bóveda detiene los rellenos; los dominios web falsificados no se confían sobre la lista de permitidos del navegador, y los sufijos públicos de varias etiquetas coinciden solo de forma exacta |

---

## 4. Resumen STRIDE

| Categoría | Ejemplo contra este producto | Control |
|----------|------------------------------|---------|
| Suplantación de identidad | Un par falso que responde a una solicitud de emparejamiento | Token de emparejamiento más PIN de sesión; cada rechazo parece idéntico ante el par |
| Manipulación | Modificar una cabecera de respaldo o un cuerpo de transferencia | Cabecera totalmente autenticada; cada dirección sellada; cualquier cambio rechazado |
| Repudio | — | No aplicable: no hay acción del lado del servidor que toque la bóveda que repudiar |
| Divulgación de información | Metadatos en una copia de seguridad; secretos en registros o volcados de memoria | Metadatos sellados con el contenido; búferes de solo bytes; el registro excluye contenidos |
| Denegación de servicio | Agotar memoria con una cabecera KDF diseñada; ocupar una ventana de emparejamiento | Límites de parámetros verificados antes de su uso; ocupación aceptada como molestia de disponibilidad |
| Elevación de privilegios | Leer el registro de envoltura para obtener la clave; firma silenciosa de claves de acceso | Clave de envoltura no exportable; puerta de presencia; sin ruta de afirmación silenciosa |

---

## 5. Riesgo residual

Aceptado, documentado y no tratado como defecto. Cada uno se indica en el producto donde un usuario
asumiría lo contrario.

| Riesgo | Alcance | Por qué se acepta |
|------|-------|--------------|
| Un proceso activo comprometido puede interferir durante una operación criptográfica | Cada plataforma | El envoltorio por hardware refuerza las copias sin conexión y la memoria en reposo, no se observa el tiempo de ejecución desde dentro; las versiones de lanzamiento se niegan a iniciar bajo un depurador adjunto, lo que reduce pero no cierra esta vía |
| El nivel E (solo PIN) resiste ataques sin conexión solo por el coste del KDF | Dispositivos sin hardware de seguridad | La pantalla de configuración lo dice y recomienda un gesto del SO |
| Sin nivel respaldado por chip en Linux (planned) | Linux | Brecha conocida para la plataforma planned; la afirmación de sellado por hardware tiene el alcance correspondiente |
| La entropía de la frase de contraseña de respaldo es responsabilidad del usuario | Copias de seguridad de archivos | Solo se aplica una longitud mínima; no hay medidor de fuerza |
| La frase de contraseña de respaldo perdida es irrecuperable | Copias de seguridad de archivos | Por diseño: sin escrow, sin servicio de recuperación, sin puerta trasera |
| Perder una clave vinculada al hardware (Windows Hello quitado, TPM borrado o perfil movido) puede impedir abrir la bóveda en ese PC | Plataformas vinculadas al hardware | Restaure desde una copia de seguridad exportada o sincronice desde otro dispositivo; sin recuperación por el vendedor |
| Un host de la misma red puede ocupar una ventana de emparejamiento | Transferencia LAN | Molestia de disponibilidad; sin impacto en la confidencialidad |
| Los metadatos son texto plano en reposo en el dispositivo | Almacenamiento local | Mismo modelo que los títulos de entrada; los secretos son lo que se cifra y el límite del dispositivo es el límite |
| Un sistema operativo comprometido vence todo lo anterior | Cada plataforma | Ningún control a nivel de aplicación sobrevive |

**`THR-13`** Cada afirmación de este documento cubre datos en reposo y transporte de red. Ninguna afirmación
aquí sobrevive a un sistema operativo comprometido ni a un proceso inyectado en vivo.

---

## 6. Cobertura por hito

| Hito | Amenaza cerrada o reducida |
|-----------|----------------------|
| M0 | Línea base: bóveda local, cifrado por secreto, bloqueo por PIN |
| M1 | Vidas de secretos en memoria, exposición al portapapeles, exposición a volcados de memoria |
| M2 | Robo de claves a nivel de archivo y malware del mismo usuario sin presencia (`THR-02`, `THR-03`) |
| M3 | Corrupción de todo el documento y escrituras parciales; integridad transaccional |
| M4 | Confidencialidad de la copia de seguridad, confidencialidad de la transferencia, degradación y repetición (`THR-05`–`THR-08`) |
| 2.3.4 (shipped) | Autollenado de contraseñas: ciclo de vida de la copia local, puerta de bloqueo, coincidencia de sitio y app |
| 2.3.8 (shipped) | Aislamiento de campos de los tipos de entrada de la bóveda; almacenamiento de claves privadas SSH y aprobación de firma por solicitud (`THR-14`) |
| M7 (2.4.0) | Almacenamiento de claves de acceso, claves privadas cifradas, aserción con puerta de presencia |
| M5–M6 (planned) | Aislamiento de registros de cartera; secretos de tarjetas bancarias y recuperación cripto |

---

## 7. Cómo leer una afirmación

- Una afirmación nombra la propiedad, no el mecanismo. Si necesita el mecanismo para llegar a una decisión,
  esa es una pregunta para un acuerdo escrito; consulte [assurance](assurance.md#6-evidencia-bajo-nda).
- Si una plataforma no se menciona en una afirmación, la afirmación no la cubre.
- «Sellado por hardware» siempre significa el alcance de cuatro plataformas en
  [criptografía §3](cryptography.md#3-niveles-de-custodia-de-clave).
- La documentación que parezca afirmar más de lo que permite esta sección debe reportarse, no
  asumirse como la lectura más fuerte.

---

## 8. Provenance

Consolida el material sobre amenazas publicado por hito: [M2 §2](milestones/m2-hardware-root-of-trust.md#2-problema),
[M4 §1](milestones/m4-zero-trust-transfer.md#1-objetivo), [M7](milestones/m7-passkeys.md),
[preguntas abiertas §4](open-questions.md#4-cómo-leer-una-afirmación-de-seguridad-aquí)
y los invariantes transversales en [00-overview §3](milestones/00-overview.md#3-invariantes-transversales).
No se cita ni reproduce ningún artefacto del modelo de amenazas interno.
