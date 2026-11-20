# M2 — Raíz de confianza del hardware

| | |
|---|---|
| **Lanzamiento** | 2.2.7 |
| **Status** | Shipped en Windows, macOS, iOS y Android; Linux está planned y web no está soportada |
| **Depende de** | M0, M1 |
| **Desbloquea** | M4 (derivación de clave de base de datos), M7 (presencia de plataforma) |
| **Tema** | La clave de la bóveda no se puede utilizar para un proceso del mismo usuario sin la presencia del usuario |

---

## 1. Objetivo

Antes de M2, la clave de la bóveda descansaba en un almacenamiento seguro de la plataforma. Eso protege contra otro usuario u otra máquina, pero no contra un proceso que ya se está ejecutando como el usuario que inició sesión. M2 cambia dónde descansa la llave y qué se necesita para liberarla:

- La clave de la bóveda está envuelta en una clave que **no se puede exportar** desde el hardware de seguridad o el almacén de claves del sistema operativo del dispositivo.
- Su liberación requiere **presencia del usuario** una vez por inicio de la aplicación.
- Una carpeta de datos de aplicación copiada es inútil en una plataforma respaldada por hardware.

El texto cifrado de la bóveda no cambia. La clave de la bóveda sigue siendo de 32 bytes y su formato de cifrado por secreto no se modifica.

---

## 2. Problema

El almacenamiento seguro solo protege el archivo, no la clave:

| Situación | Antes de M2 ​​|
|-----------|-----------|
| Otro usuario en la misma máquina | Protegido |
| La carpeta de datos de la aplicación copiada a otra máquina | Protegido |
| Malware ejecutándose como usuario conectado | **La clave se puede leer sin ningún aviso** |
| Una pantalla de bloqueo o un interruptor biométrico | **Sin efecto: el atacante nunca abre la interfaz de usuario** |

Las dos últimas filas son la razón por la que existe M2. Un bloqueo de cara al usuario no es un límite de clave: cualquier cosa que pueda leer la entrada de almacenamiento seguro, ya que el usuario que inició sesión puede descifrar la bóveda sin siquiera mostrar un mensaje.

**Requisito:** un proceso que se ejecuta cuando el usuario ha iniciado sesión no debe poder obtener la clave de la bóveda del disco sin que el usuario esté presente.

---

## 3. Diseño

### 3.1 Principio

La clave está envuelta, no almacenada. La clave de desenvolvimiento se encuentra dentro de un límite de seguridad que la aplicación no puede leer, y la operación que se desenvuelve se controla mediante un gesto del usuario o una credencial del dispositivo.

Siguen tres propiedades:

1. **Envoltura no exportable.** La clave de envoltura nunca existe en un formato que pueda copiarse del dispositivo.
2. **Liberación controlada por presencia.** El desenvolvimiento requiere aprobación biométrica, de credencial del dispositivo o PIN del dispositivo, no solo la lectura de un archivo.
3. **Texto cifrado estable.** Cambiar la forma en que se empaqueta la clave nunca reescribe el contenido de la bóveda.

### 3.2 Niveles de capacidad

En lugar de una implementación por plataforma, el producto apunta a un nivel de capacidad y elige el mejor que admite el dispositivo. Los niveles están ordenados; un dispositivo siempre utiliza el nivel más alto que puede satisfacer.

| Nivel | Custodia | Presencia | Carpeta de datos de la aplicación copiada |
|------|---------|----------|---------------|
| Un | Chip de seguridad del dispositivo | Credencial biométrica o de dispositivo del sistema operativo | No se puede desenvolver |
| B | Chip de seguridad del dispositivo | Solicitud de credenciales del dispositivo | No se puede desenvolver |
| C | Chip de seguridad del dispositivo | PIN de aplicación, verificado dentro del chip | No se puede desenvolver; límite de reintentos aplicado por chip |
| D | Almacén de claves del sistema operativo, sin chip | Gesto del sistema operativo | No se puede desenvolver en silencio; más débil si se copia todo el perfil de usuario |
| mi | Ajuste de memoria dura desde el PIN de la aplicación | PIN de solicitud | Puede ser atacado sin conexión; se utiliza sólo cuando no hay nada de lo anterior disponible |

**Cobertura de plataforma**

| Plataforma | Custodia disponible |
|----------|-------------|
| Ventanas | Chip de seguridad del dispositivo, cuando esté presente, con o sin gesto del sistema operativo; De lo contrario, almacén de claves del sistema operativo; aplicación-PIN envoltura como el suelo |
| macOS, iOS | Chip de seguridad del dispositivo, lanzado después de una solicitud de credencial del dispositivo |
| Androide | Almacenamiento de claves respaldado por hardware, cuando esté presente; ajuste de PIN de aplicación en emuladores y dispositivos sin él |
| Linux (planificado) | Almacén de claves del sistema operativo, con ajuste de PIN de aplicación como base. Está previsto un nivel respaldado por chips |

La detección de capacidad ocurre en tiempo de ejecución y nunca se toma de un indicador que establece el usuario. Un dispositivo que informa un chip pero no puede completar la operación se considera como si no lo tuviera.

### 3.3 Qué se almacena

Sólo un **registro ajustado** permanece en el disco:

- la llave de la bóveda envuelta,
- qué nivel se seleccionó y una referencia no secreta que utiliza la plataforma para localizar la clave de envoltorio,
- cuando el nivel lo permita, una segunda copia de la clave de la bóveda incluida bajo el PIN de la aplicación para que se pueda restablecer un PIN olvidado.

El registro nunca contiene la clave de la bóveda desenvuelta y nunca contiene el PIN en formato legible. El registro final es la única copia duradera; no hay copia del lado del servidor ni depósito en garantía.

### 3.4 Presencia y comportamiento de sesión- **Una vez por inicio de la aplicación.** El gesto se solicita cuando se inicia la aplicación, no cada vez que se desbloquea la interfaz de usuario.
- **El bloqueo de la interfaz de usuario mantiene la sesión.** Bloquear la ventana o reanudar desde la bandeja del sistema no descarta la clave y no vuelve a solicitarla.
- **Nuevo proceso, nuevo mensaje.** Un nuevo proceso siempre requiere presencia.
- **Sin degradación silenciosa.** Cancelar el mensaje deja la bóveda bloqueada. La aplicación no vuelve a caer a un nivel más débil en el mismo intento.

Una vez liberada, la clave no permanece en el tiempo de ejecución de la aplicación como un búfer de texto sin formato de larga duración. En Windows, macOS, iOS y Android, se mantiene dentro de una sesión nativa protegida y se utiliza para cada operación; un volcado de memoria no contiene una clave de almacén legible. En Linux, una vez que se envía, se mantiene en la memoria de proceso hasta que exista un backend nativo.

### 3.5 reglas de PIN

| Regla | Comportamiento |
|------|-----------|
| Formato | Un PIN de dígitos limitados, con una longitud mínima obligatoria |
| Cuando se le preguntó | Una vez por inicio de aplicación; no está en el bloqueo de la interfaz de usuario ni en la reanudación de la bandeja |
| Entradas incorrectas | Después de un número limitado de fallos consecutivos, se rechazan más intentos durante un breve tiempo de reutilización; un éxito reinicia el contador |
| Límite aplicado por chip | Cuando el nivel utiliza un chip, las fallas repetidas también alcanzan el límite de reintentos del hardware; la app no ​​la resetea |
| Cambiar el PIN | Vuelve a encapsular la misma clave de bóveda; el contenido de la bóveda está intacto |
| PIN olvidado | Reiniciable cuando el dispositivo admite un gesto del sistema operativo más una copia de PIN sellada con chip. Cuando no es así, la aplicación indica que la recuperación no está disponible en lugar de pretender lo contrario |
| PIN almacenado | Nunca recuperable en forma legible. Donde un chip puede sellarlo, existe una copia sellada; donde no puede, no existe ninguna copia legible en ninguna parte |

La longitud exacta del PIN, el recuento de errores y el tiempo de reutilización son valores de ajuste y se retienen. que
que un usuario observa es el comportamiento descrito anteriormente, y cada afirmación al respecto se limita a eso.

### 3.6 Ruta de actualización

Un almacén creado antes de M2 se migra en el primer inicio después de la actualización:

- la clave existente se incluye en el mejor nivel disponible **antes** de eliminar algo;
- la nueva envoltura se verifica desenvolviéndola y comparándola con la clave existente;
- sólo entonces se elimina la antigua entrada de almacenamiento;
- Si falla el ajuste o la verificación, la entrada anterior se conserva y la bóveda permanece bloqueada.

Nunca se vuelve a introducir la clave de una bóveda para recuperarse de un error de ajuste. Un registro de cierre corrupto o ilegible deja la aplicación bloqueada con una explicación explícita; nunca genera una nueva clave de bóveda sobre datos existentes.

---

## 4. Decisiones y alternativas rechazadas

| Rechazado | Por qué |
|----------|-----|
| Sellando la llave del chip sin autorización | Cualquier proceso en ese arranque podría desenvolverlo, lo que no cumple con el requisito |
| Un almacén de credenciales del sistema operativo legible por cualquier proceso del mismo usuario | Es exactamente la amenaza a la que apunta M2 |
| Una bandera biométrica "pasada" como puerta | Un booleano no vincula la clave; se puede reportar sin que se suelte la clave |
| Una plataforma primitiva que sólo puede firmar, no descifrar | No puede desenvolver una clave envuelta |
| Una clave de bóveda de texto sin formato de larga duración en el tiempo de ejecución de la aplicación | Expuesto a volcados de memoria e inspección de memoria |
| Cifrar la clave en la memoria con otro secreto de aplicación | El texto cifrado y los medios para desenvolverlo viajan juntos; sin protección contra un vertedero |
| Recurrir al PIN tras un gesto cancelado | Permitiría que un atacante local ignore el mensaje y adivine el PIN |
| Almacenamiento del PIN en una entrada de bóveda | Combina una credencial de dispositivo con datos de bóveda |

---

## 5. Componentes

Publicado en el nivel de responsabilidad, no en la estructura del código:

| Responsabilidad | Rol |
|----------------|------|
| Detección de capacidad | Determinar qué nivel puede satisfacer el dispositivo, en tiempo de ejecución |
| Envoltura de llaves | Envuelva y desenvuelva la clave de la bóveda dentro del límite de seguridad de la plataforma |
| Sesión protegida | Mantener la clave liberada durante la vida del proceso sin una copia restante legible |
| Custodia del PIN | Establecer, cambiar, verificar y, cuando sea posible, restablecer el PIN sin almacenarlo de forma legible |
| Ciclo de vida | Arranque en frío, migración, estados de falla y bloqueo |
| Servicio de cerradura | Estado de bloqueo, límites de reintento y mensajes de recuperación de cara al usuario |

La estructura interna de la implementación de cada plataforma no está publicada.

---

## 6. Security properties

Estas son las garantías que se espera que proporcione M2, expuestas para que puedan ser comprobadas desde fuera de la implantación:- [x] Un disco robado o la carpeta de datos de la aplicación copiada a otra máquina no proporciona la clave de la bóveda en una plataforma respaldada por hardware.
- [x] Un proceso que se ejecuta cuando el usuario ha iniciado sesión no puede obtener la clave de la bóveda sin que el usuario apruebe la solicitud.
- [x] Cancelar el aviso de presencia deja la bóveda bloqueada, sin un respaldo más débil en ese intento.
- [x] Después de un inicio exitoso, bloquear la interfaz de usuario o reanudar desde la bandeja no solicita nuevamente ni descarta la clave.
- [x] La clave no permanece en el tiempo de ejecución de la aplicación como texto sin formato legible en cualquier plataforma respaldada por hardware.
- [x] Un chip de seguridad defectuoso o ausente se degrada a un nivel inferior documentado en lugar de romper la aplicación o debilitar silenciosamente la bóveda.
- [x] Un registro de ajuste corrupto mantiene la bóveda bloqueada y nunca crea una clave de reemplazo.
- [x] Cambiar el PIN conserva la bóveda y no puede bloquearla durante el cambio.
- [x] Cada versión se verifica en dispositivos reales para cada nivel, incluida una máquina sin chip de seguridad.

---

## 7. Riesgos y partidas abiertas

| Riesgo/brecha | Estado |
|------------|--------|
| Un proceso vivo que ya está comprometido podría interferir durante una operación | **Aceptado y fuera de alcance.** El ajuste de hardware refuerza las copias fuera de línea y la memoria en reposo; no derrota la inyección de código |
| El nivel de solo PIN se puede atacar sin conexión | Aceptado donde no existe hardware de seguridad; la pantalla de configuración lo dice y recomienda un gesto del sistema operativo |
| Sin nivel respaldado por chip en Linux (planeado) | Brecha conocida para la plataforma planificada; está documentado que la afirmación "sellada por hardware" se aplica únicamente a Windows, macOS, iOS y Android |
| Presencia eliminada después de la inscripción (gesto o chip no disponible) | La aplicación vuelve a lo que admite el dispositivo ahora y lo dice |
| PIN olvidado sin gesto del sistema operativo y sin copia sellada | No recuperable; la aplicación indica esto en lugar de ofrecer una ruta de recuperación inalcanzable |
| Un sistema operativo comprometido | Fuera de alcance; ningún control a nivel de aplicación sobrevive |

---

## 8. Provenance

Derivado del comportamiento enviado de la versión 2.2.7 y del historial de versiones públicas. Las opciones de API por plataforma, la estructura del módulo interno, los nombres de los elementos del almacén de claves y las secuencias de llamadas nativas se retienen según el modelo de divulgación en el [índice](../documentation-set.md).
