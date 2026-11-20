# M2 — Raíz de confianza de hardware

| | |
|---|---|
| **Lanzamiento** | 2.2.7 |
| **Status** | Shipped en Windows, macOS, iOS, visionOS y Android; Linux está planned y la web no está soportada |
| **Depende de** | M0, M1 |
| **Desbloquea** | M4 (derivación de clave de base de datos), M7 (presencia de plataforma) |
| **Tema** | La clave de bóveda no puede ser usada por un proceso del mismo usuario sin presencia del usuario |

---

## 1. Objetivo

Antes de M2, la clave de bóveda descansaba en un almacenamiento seguro de la plataforma. Eso protege contra otro usuario u otra máquina, pero no contra un proceso que ya se ejecuta como el usuario que inició sesión. M2 cambia dónde descansa la clave y qué se necesita para liberarla:

- La clave de bóveda está envuelta por una clave que **no se puede exportar** desde el hardware de seguridad o el llavero del SO del dispositivo.
- Su liberación requiere **presencia del usuario** una vez por inicio de la app.
- Una carpeta de datos de la app copiada es inútil en una plataforma respaldada por hardware.

El texto cifrado de la bóveda no cambia. La clave de bóveda sigue siendo de 32 bytes y su formato de cifrado por secreto no se modifica.

---

## 2. Problema

El almacenamiento seguro solo protege el archivo, no la clave:

| Situación | Antes de M2 |
|-----------|-----------|
| Otro usuario en la misma máquina | Protegido |
| La carpeta de datos de la app copiada a otra máquina | Protegida |
| Malware ejecutándose como usuario conectado | **La clave se puede leer sin ningún aviso** |
| Una pantalla de bloqueo o un interruptor biométrico | **Sin efecto: el atacante nunca abre la interfaz** |

Las dos últimas filas son la razón por la que existe M2. Un bloqueo de cara al usuario no es un límite de clave: cualquier cosa que pueda leer la entrada de almacenamiento seguro como el usuario que inició sesión puede descifrar la bóveda sin siquiera mostrar un aviso.

**Requisito:** un proceso que se ejecuta cuando el usuario ha iniciado sesión no debe poder obtener la clave de bóveda del disco sin la presencia del usuario.

---

## 3. Diseño

### 3.1 Principio

La clave está envuelta, no almacenada. La clave de desenvolvimiento se encuentra dentro de un límite de seguridad que la app no puede leer, y la operación de desenvolvimiento se controla mediante un gesto del usuario o una credencial del dispositivo.

Siguen tres propiedades:

1. **Envoltura no exportable.** La clave de envoltura nunca existe en un formato que pueda copiarse del dispositivo.
2. **Liberación controlada por presencia.** Desenvolver requiere aprobación biométrica, de credencial del dispositivo o PIN del dispositivo, no solo la lectura de un archivo.
3. **Texto cifrado estable.** Cambiar la forma en que se envuelve la clave nunca reescribe el contenido de la bóveda.

### 3.2 Niveles de capacidad

En lugar de una implementación por plataforma, el producto apunta a un nivel de capacidad y elige el mejor que admite el dispositivo. Los niveles están ordenados; un dispositivo siempre usa el nivel más alto que puede satisfacer.

| Nivel | Custodia | Presencia | Carpeta de datos de la app copiada |
|------|---------|----------|---------------|
| A | Chip de seguridad del dispositivo | Credencial biométrica o de dispositivo del SO | No se puede desenvolver |
| B | Chip de seguridad del dispositivo | Solicitud de credencial del dispositivo | No se puede desenvolver |
| C | Chip de seguridad del dispositivo | PIN de aplicación, verificado dentro del chip | No se puede desenvolver; límite de reintentos aplicado por el chip |
| D | Llavero del SO, sin chip | Gesto del SO | No se puede desenvolver en silencio; más débil si se copia todo el perfil de usuario |
| E | Ajuste con memoria dura desde el PIN de aplicación | Solicitud de PIN | Puede ser atacado sin conexión; se usa solo cuando nada de lo anterior está disponible |

**Cobertura de plataforma**

| Plataforma | Custodia disponible |
|----------|-------------|
| Windows | Chip de seguridad del dispositivo, cuando esté presente, con o sin gesto del SO; en caso contrario, llavero del SO; envoltura por PIN de aplicación como base |
| macOS, iOS, visionOS | Chip de seguridad del dispositivo, liberado tras una solicitud de credencial del dispositivo |
| Android | Almacenamiento de claves respaldado por hardware, cuando esté presente; ajuste de PIN de aplicación en emuladores y dispositivos sin él |
| Linux (planned) | Llavero del SO, con ajuste de PIN de aplicación como base. Está planned un nivel respaldado por chip |

La detección de capacidad ocurre en tiempo de ejecución y nunca se toma de un indicador que establece el usuario. Un dispositivo que informa un chip pero no puede completar la operación se considera como si no lo tuviera.

### 3.3 Qué se almacena

Solo un **registro de envoltura** permanece en disco:

- la clave de bóveda envuelta,
- qué nivel se seleccionó y una referencia no secreta que usa la plataforma para localizar la clave de envoltura,
- cuando el nivel lo permita, una segunda copia de la clave de bóveda envuelta bajo el PIN de aplicación para poder restablecer un PIN olvidado.

El registro nunca contiene la clave de bóveda desenvuelta y nunca contiene el PIN en formato legible. El registro final es la única copia duradera; no hay copia del lado del servidor ni escrow.

### 3.4 Presencia y comportamiento de sesión

- **Una vez por inicio de la app.** El gesto se solicita cuando se inicia la app, no cada vez que se desbloquea la interfaz.
- **El bloqueo de la interfaz mantiene la sesión.** Bloquear la ventana o reanudar desde la bandeja del sistema no descarta la clave ni vuelve a solicitarla.
- **Nuevo proceso, nuevo aviso.** Un nuevo proceso siempre requiere presencia.
- **Sin degradación silenciosa.** Cancelar el aviso deja la bóveda bloqueada. La app no cae a un nivel más débil en el mismo intento.

Una vez liberada, la clave no permanece en el tiempo de ejecución de la app como un búfer de texto plano de larga duración. En Windows, macOS, iOS, visionOS y Android, se mantiene dentro de una sesión nativa protegida y se usa para cada operación; un volcado de memoria no contiene una clave de almacén legible. En Linux, una vez que se envíe, se mantiene en la memoria de proceso hasta que exista un backend nativo.

### 3.5 Reglas de PIN

| Regla | Comportamiento |
|------|-----------|
| Formato | Un PIN de dígitos acotados, con una longitud mínima obligatoria |
| Cuándo se solicita | Una vez por inicio de la app; no en el bloqueo de la interfaz ni en la reanudación de la bandeja |
| Entradas incorrectas | Tras un número acotado de fallos consecutivos, se rechazan más intentos durante un breve tiempo de reutilización; un éxito reinicia el contador |
| Límite aplicado por chip | Cuando el nivel usa un chip, los fallos repetidos también alcanzan el límite de reintentos del hardware; la app no lo restablece |
| Cambiar el PIN | Vuelve a envolver la misma clave de bóveda; el contenido de la bóveda queda intacto |
| PIN olvidado | Restablecible cuando el dispositivo admite un gesto del SO más una copia de PIN sellada por chip. Cuando no, la app indica que la recuperación no está disponible en lugar de fingir lo contrario |
| PIN almacenado | Nunca recuperable en forma legible. Donde un chip puede sellarlo, existe una copia sellada; donde no puede, no existe ninguna copia legible en ninguna parte |

La longitud exacta del PIN, el recuento de errores y el tiempo de reutilización son valores de ajuste y se retienen. Lo que
observa un usuario es el comportamiento descrito arriba, y cada afirmación al respecto se limita a eso.

### 3.6 Ruta de actualización

Un almacén creado antes de M2 se migra en el primer inicio tras la actualización:

- la clave existente se envuelve en el mejor nivel disponible **antes** de eliminar nada;
- la nueva envoltura se verifica desenvolviéndola y comparándola con la clave existente;
- solo entonces se elimina la antigua entrada de almacenamiento;
- si el ajuste o la verificación fallan, la entrada anterior se conserva y la bóveda permanece bloqueada.

Nunca se vuelve a introducir la clave de una bóveda para recuperarse de un error de ajuste. Un registro de envoltura corrupto o ilegible deja la app bloqueada con una explicación explícita; nunca genera una nueva clave de bóveda sobre datos existentes.

---

## 4. Decisiones y alternativas rechazadas

| Rechazado | Por qué |
|----------|-----|
| Sellar la clave del chip sin autorización | Cualquier proceso en ese arranque podría desenvolverla, lo que no cumple el requisito |
| Un almacén de credenciales del SO legible por cualquier proceso del mismo usuario | Es exactamente la amenaza a la que apunta M2 |
| Una bandera biométrica «aprobada» como puerta | Un booleano no vincula la clave; se puede reportar sin que se libere la clave |
| Una primitiva de plataforma que solo puede firmar, no descifrar | No puede desenvolver una clave envuelta |
| Una clave de bóveda en texto plano de larga duración en el tiempo de ejecución de la app | Expuesta a volcados de memoria e inspección de memoria |
| Cifrar la clave en memoria con otro secreto de aplicación | El texto cifrado y los medios para desenvolverlo viajan juntos; sin protección contra un volcado |
| Recurrir al PIN tras un gesto cancelado | Permitiría a un atacante local ignorar el aviso y adivinar el PIN |
| Almacenar el PIN en una entrada de bóveda | Combina una credencial de dispositivo con datos de bóveda |

---

## 5. Componentes

Publicado a nivel de responsabilidad, no de estructura de código:

| Responsabilidad | Rol |
|----------------|------|
| Detección de capacidad | Determinar qué nivel puede satisfacer el dispositivo, en tiempo de ejecución |
| Envoltura de claves | Envolver y desenvolver la clave de bóveda dentro del límite de seguridad de la plataforma |
| Sesión protegida | Mantener la clave liberada durante la vida del proceso sin una copia legible restante |
| Custodia del PIN | Establecer, cambiar, verificar y, cuando sea posible, restablecer el PIN sin almacenarlo de forma legible |
| Ciclo de vida | Arranque en frío, migración, estados de fallo y bloqueo |
| Servicio de bloqueo | Estado de bloqueo, límites de reintento y mensajes de recuperación de cara al usuario |

La estructura interna de la implementación de cada plataforma no está publicada.

---

## 6. Security properties

Estas son las garantías que se espera que proporcione M2, expuestas para que puedan comprobarse desde fuera de la implementación:

- [x] Un disco robado o la carpeta de datos de la app copiada a otra máquina no proporciona la clave de bóveda en una plataforma respaldada por hardware.
- [x] Un proceso que se ejecuta cuando el usuario ha iniciado sesión no puede obtener la clave de bóveda sin que el usuario apruebe el aviso.
- [x] Cancelar el aviso de presencia deja la bóveda bloqueada, sin un respaldo más débil en ese intento.
- [x] Tras un inicio exitoso, bloquear la interfaz o reanudar desde la bandeja no solicita de nuevo ni descarta la clave.
- [x] La clave no permanece en el tiempo de ejecución de la app como texto plano legible en ninguna plataforma respaldada por hardware.
- [x] Un chip de seguridad defectuoso o ausente degrada a un nivel inferior documentado en lugar de romper la app o debilitar silenciosamente la bóveda.
- [x] Un registro de envoltura corrupto mantiene la bóveda bloqueada y nunca crea una clave de reemplazo.
- [x] Cambiar el PIN conserva la bóveda y no puede bloquearla durante el cambio.
- [x] Cada versión se verifica en dispositivos reales para cada nivel, incluida una máquina sin chip de seguridad.

---

## 7. Riesgos y partidas abiertas

| Riesgo/brecha | Estado |
|------------|--------|
| Un proceso vivo ya comprometido podría interferir durante una operación | **Aceptado y fuera de alcance.** La envoltura por hardware refuerza las copias sin conexión y la memoria en reposo; no vence la inyección de código |
| El nivel de solo PIN se puede atacar sin conexión | Aceptado donde no existe hardware de seguridad; la pantalla de configuración lo dice y recomienda un gesto del SO |
| Sin nivel respaldado por chip en Linux (planned) | Brecha conocida para la plataforma planned; está documentado que la afirmación «sellado por hardware» se aplica únicamente a Windows, macOS, iOS, visionOS y Android |
| Presencia eliminada tras la inscripción (gesto o chip no disponible) | La app vuelve a lo que el dispositivo admite ahora y lo dice |
| PIN olvidado sin gesto del SO y sin copia sellada | No recuperable; la app lo indica en lugar de ofrecer una ruta de recuperación inalcanzable |
| Un sistema operativo comprometido | Fuera de alcance; ningún control a nivel de aplicación sobrevive |

---

## 8. Provenance

Derivado del comportamiento shipped de la versión 2.2.7 y del historial de versiones públicas. Las opciones de API por plataforma, la estructura interna de módulos, los nombres de los elementos del llavero y las secuencias de llamadas nativas se retienen según el modelo de divulgación del [índice](../documentation-set.md).
