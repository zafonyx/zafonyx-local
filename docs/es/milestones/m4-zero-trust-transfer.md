# M4 – Transferencia de confianza cero

| | |
|---|---|
| **Lanzamiento** | 2.3.0 |
| **Status** | Shipped |
| **Depende de** | M2 (clave empaquetada en hardware), M3 (destino de fusión transaccional) |
| **Desbloquea** | M5 / M6 (extensión de clave de respaldo), M7 (patrones de sesión) |
| **Tema** | Un contenedor de respaldo sellado y una sesión de transferencia post-cuántica autenticada |

---

## 1. Objetivo

- Un archivo de copia de seguridad robado no revela contraseñas, metadatos ni clave de bóveda.
- La copia de seguridad de archivos, el uso compartido unidireccional y la transferencia LAN utilizan un contenedor sellado.
- Cada solicitud y respuesta de transferencia está autenticada y cifrada; un observador pasivo sólo aprende el tamaño y el momento de los mensajes.
- El PIN de bloqueo del dispositivo nunca sale del dispositivo.
- Se rechaza a un antiguo compañero en lugar de recibir un protocolo más débil.

M4 consolida tres caminos más antiguos (copia de seguridad de archivos, uso compartido unidireccional y transferencia LAN) en un solo diseño. Anteriormente cada uno funcionaba con su propia maquinaria y una barra inferior; los tres ahora comparten el mismo contenedor y la misma sesión.

---

## 2. Problema

Antes de la versión 2.3.0, las tres rutas no compartían un diseño y no cumplían con el estándar anterior. Cuatro lagunas motivaron la reescritura:

| Brecha | Por qué era inaceptable |
|-----|----------------|
| Los metadatos se encontraban fuera del texto cifrado | Cualquiera que tenga un archivo de copia de seguridad podría leer los nombres de las categorías y los títulos de las entradas |
| La clave del contenedor se basaba en un secreto que no puede transportar la entropía necesaria | Un archivo que sale del dispositivo debe resistir el ataque offline de su titular |
| El avión de control no estaba completamente sellado | Un observador de LAN podría aprender más que el tamaño y el tiempo de los mensajes |
| Se reutilizó una credencial de dispositivo como credencial de transferencia | Un flujo compartido no debe solicitar el PIN de bloqueo del dispositivo |

Los caminos anteriores están retirados. Sus detalles internos no se publican y los antiguos compañeros son rechazados en lugar de apoyados.

---

## 3. Diseño

### 3.1 Contenedor de respaldo sellado

Un formato de contenedor sirve para realizar copias de seguridad de archivos y transferir LAN.

Un contenedor es un encabezado versionado seguido de un texto cifrado autenticado en todo el documento. El encabezado contiene solo lo que un lector necesita para abrir el cuerpo (la versión del formato, los parámetros de derivación de clave y la clave de contenido empaquetado) y nada sobre la carga útil. El orden de los campos y la codificación son detalles de implementación.

Contenido del documento:

- Cuentas: nombres de categorías, títulos de entradas, descripciones, marcas de tiempo y referencias de autenticadores.
- Registros del autenticador: etiqueta, emisor y secreto.
- Listas de registros opcionales agregadas por hitos posteriores.

Cada secreto dentro del documento está además sellado bajo una **clave de contenido** aleatoria por copia de seguridad, por lo que el texto cifrado por registro mantiene su forma existente en lugar de aparecer como texto sin formato en el documento. La clave de contenido es aleatoria, se usa una vez y se borra después de su uso.

**Jerarquía de claves**```
passphrase  --memory-hard KDF-->  wrapping key
                                   │
                                   ▼
                            unwrap content key  ──►  decrypt document
```- La clave de envoltorio nunca sale de la memoria y nunca se escribe en ninguna parte.
- La frase de contraseña para una copia de seguridad de un archivo la elige el usuario y se aplica a una longitud mínima; no hay camino de recuperación.
- Para la transferencia LAN, el material de la frase de contraseña es el token de emparejamiento más el PIN de la sesión, por lo que una carga útil capturada no se puede abrir solo con el PIN.
- El encabezado está completamente autenticado: cambiar cualquier campo del encabezado invalida el texto cifrado.
- Los parámetros de KDF declarados se verifican en los límites **antes** de ejecutar KDF, por lo que un archivo manipulado no puede agotar la memoria al importar.
- El cifrado no puede distinguir una frase de contraseña incorrecta de un archivo dañado, por lo que ambos aparecen como un solo mensaje.
- Los formatos de contenedor anteriores se rechazan en lugar de conservarse como compatibilidad de solo lectura: no cumplían con este requisito y mantener un lector mantendría accesible el diseño más débil.

### 3.2 Disciplina de amortiguación

- Un secreto pasa del texto cifrado almacenado a un búfer que se puede borrar, se vuelve a sellar directamente desde ese búfer y se borra inmediatamente.
- Ninguna contraseña de texto sin formato se convierte en texto inmutable durante la copia de seguridad o la restauración.
- El generador de copias de seguridad toma prestada la clave de contenido; el código que abrió el contenedor lo posee y lo borra.
- Los únicos valores de texto en el flujo son el texto cifrado y los metadatos, que no necesitan borrarse.

### 3.3 Compartir unidireccionalmente

- El remitente elige categorías y recibe un código de emparejamiento por tiempo limitado más un PIN de sesión recién generado.
- El PIN se muestra en la pantalla del remitente, no codificado en el código de emparejamiento.
- El receptor prueba el PIN, recupera el contenedor, lo fusiona localmente y nunca devuelve datos.
- La carga útil contiene solo las categorías seleccionadas y solo los registros de autenticación vinculados a las entradas dentro de ellas.
- El remitente aplica la garantía unidireccional: la ruta de escritura se rechaza durante toda la sesión compartida, por lo que un receptor que ignora la sugerencia de enrutamiento aún no puede escribir en la bóveda del remitente.
- La entrega es única: la primera recuperación exitosa entrega la carga útil y detiene la publicidad. Servir repetidamente durante toda la ventana mantendría accesible una carga útil descifrable.
- Los repetidos intentos de PIN incorrectos cierran la ventana; La cuenta regresiva del remitente finaliza y se requiere un nuevo código.
- El PIN de bloqueo del dispositivo nunca se utiliza ni se compara.

### 3.4 Sesión de transferencia autenticada

Ambos modos de transferencia utilizan el mismo establecimiento de sesión.

**Roles:** el anfitrión anuncia un código de emparejamiento; el dispositivo de escaneo lo lee. Ambos modos de transferencia utilizan el mismo establecimiento de sesión.

**Flujo, a nivel de diseño:** el host ofrece una clave pública post-cuántica efímera. El dispositivo de escaneo demuestra el conocimiento del token de emparejamiento y del PIN de sesión en un intercambio de mensajes y luego encapsula un secreto compartido para el host. El host valida la solicitud antes de desencapsularla y cada dirección de la sesión deriva su propia clave. Cada cuerpo de solicitud y respuesta posterior queda sellado bajo su clave de dirección.

**Propiedades de seguridad:**

- El token son datos aleatorios de alta entropía. Nunca se transmite y autentica el emparejamiento en lugar de cifrarlo con un valor que podría adivinarse sin conexión.
- El PIN es de baja entropía y nunca contribuye a las claves de sesión. Por lo tanto, la sesión mantiene toda la fuerza del intercambio de claves y no hay nada que un atacante fuera de línea pueda probar.
- El material de intercambio de claves es efímero y se utiliza una vez; se rechaza una repetición.
- Una sesión dura poco y se derriba con sus llaves.
- Cada rechazo le parece igual al interlocutor, por lo que un atacante no puede distinguir un token incorrecto de un PIN incorrecto y un extraño no puede hacer que el dispositivo receptor muestre un cuadro de diálogo.
- El dispositivo receptor rechaza una sesión a menos que esté configurada su propia credencial de bloqueo.

**Sin degradación:** el código de emparejamiento incluye una versión de protocolo explícita. Un par que no lo anuncia es rechazado antes de marcar y el remitente rechaza el punto final retirado. Deliberadamente no hay vuelta atrás.

### 3.5 Interfaz de usuario

- Transfer ofrece dos modos, sincronizar y compartir, detrás de la puerta paga.
- Ambos muestran el PIN de sesión generado debajo del código de emparejamiento.
- Un código de emparejamiento deja de anunciarse una vez establecida la sesión, cuando el usuario abandona la
  página o cuando se cambia el modo.
- Compartir requiere al menos una categoría seleccionada y muestra una cuenta regresiva mientras se anuncia.
- El resultado informa lo que llevó la transferencia, nunca el tamaño de la bóveda local.
- Una acción de escaneo de sincronización también acepta un código compartido y toma la ruta de solo recepción.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|| Un contenedor para copia de seguridad y transferencia de archivos | Una implementación en lugar de dos; un formato para auditar |
| KDF con memoria dura sobre una frase de contraseña de usuario para archivos | Un secreto numérico no puede contener la entropía que necesita un archivo resistente a la conexión sin conexión |
| Token más PIN de sesión para transferencia | Sin frase de contraseña escrita por el usuario; el token lleva la entropía |
| Clave de contenido aleatoria por copia de seguridad | Mantiene el formato de texto cifrado por registro y lo desenvuelve una vez |
| ML-KEM-768 | Post-cuántico y disponible en todas las bibliotecas de plataformas de destino |
| PIN probado durante el emparejamiento, nunca utilizado como material clave | Un PIN de baja entropía no debe debilitar la sesión |
| PIN por sesión mostrado en el dispositivo emisor | Reemplaza el PIN de bloqueo del dispositivo reutilizable; autorización se convierte en "puede ver la pantalla de envío" |
| Emparejamiento de un solo disparo y entrega de un solo disparo | Limita la ventana de exposición de un código fotografiado |
| Ruta de escritura rechazada durante toda la sesión compartida | Aplica un comportamiento unidireccional en el remitente, no en el receptor |
| No hay ruta de degradación | Un respaldo más débil permitiría a un atacante forzar el intercambio retirado |
| Formatos de contenedores retirados rechazados | No cumplieron con el requisito de confidencialidad; un lector mantendría vivo ese camino |

Rechazado: derivar la clave del contenedor a partir de las claves de la sesión de transferencia. Eliminaría el coste del KDF pero necesita su propio diseño de contenedor.

---

## 5. Componentes

| Responsabilidad | Rol |
|----------------|------|
| Servicio de contenedores | Sellar, abrir, validar parámetros declarados, autenticar el encabezado |
| Generador de carga útil | Volver a sellar los secretos de registro desde la clave del almacén a la clave de contenido y viceversa |
| Cuadros de diálogo de frase de contraseña | Entrada de copia de seguridad y restauración, con confirmación de exportación |
| Servicio de traslado | Publicidad, duración de la sesión, aplicación unidireccional |
| Capa de sesión | Intercambio de claves efímero, prueba de emparejamiento, sellado por dirección |
| Servicio de fusión | Abra el contenedor, vuelva a cifrarlo en la bóveda local, informe un resumen |
| Transferir interfaz de usuario | Sincroniza y comparte segmentos, escaneo, progreso y estados de resultados |

---

## 6. Security properties

**Contenedor**

- [x] Un contenedor sellado en un dispositivo se abre en otro con la misma frase de contraseña y solo con la frase de contraseña correcta.
- [x] El encabezado no contiene metadatos de carga útil: los nombres y títulos de las categorías no aparecen en ninguna parte fuera del texto cifrado.
- [x] Los secretos de registro dentro del documento siguen siendo texto cifrado, no texto sin formato.
- [x] Cualquier modificación del texto cifrado o del encabezado es detectada y rechazada.
- [x] Los parámetros de costo declarados se verifican antes de que comience cualquier trabajo costoso, por lo que un archivo elaborado no puede agotar la memoria.
- [x] Los formatos retirados y las entradas con formato incorrecto se rechazan en lugar de leerse a medias.

**Restaurar y transferir**

- [x] Se abre una carga útil de transferencia solo con el token de emparejamiento y el PIN de sesión.
- [x] Un token incorrecto y un PIN incorrecto producen el mismo error observable.
- [x] Los nombres de categorías, títulos y secretos no aparecen en ningún cuerpo de solicitud o respuesta.
- [x] Los secretos restaurados se vuelven a cifrar con la clave del dispositivo de destino.
- [x] Un par que no anuncia la versión actual del protocolo es rechazado antes de conectarse.
- [x] Se rechaza el punto final retirado.

**Compartir**

- [x] El PIN de sesión se genera por recurso compartido y no se acepta el PIN de bloqueo del dispositivo.
- [x] Los PIN incorrectos repetidos cierran la ventana.
- [x] Un receptor no puede escribir en la bóveda del remitente, incluso si ignora la señal unidireccional.
- [x] La carga útil contiene exactamente las categorías seleccionadas y los registros de autenticación vinculados a ellas.
- [x] La entrega es única; la carga útil no se vuelve a ofrecer después de una recuperación exitosa.

---

## 7. Riesgos y lagunas residuales

| Riesgo | Estado |
|------|--------|
| Un host en la misma red puede ocupar una ventana de emparejamiento con solicitudes falsas | Molestia de disponibilidad aceptada; sin impacto en la confidencialidad |
| La entropía de la frase de contraseña es el límite real para las copias de seguridad de archivos | Sólo se aplica una longitud mínima; no hay medidor de fuerza |
| No hay recuperación para una contraseña de respaldo perdida | A propósito; indicado en el diálogo |
| El texto sin formato existe brevemente en la memoria durante la copia de seguridad | Inevitable con cifrado por registro; un registro a la vez, buffer borrado |
| Un contenedor significa un radio de explosión | Aceptado; las propiedades de manipulación y ida y vuelta anteriores son la guardia |
| Costo de KDF con memoria dura en teléfonos más antiguos | Los parámetros viajan con el contenedor y fueron dimensionados para hardware antiguo de gama media |
| Compartir y sincronizar compartir un diseño de sesión | Aceptado; un defecto afecta a ambos, por lo que las propiedades anteriores cubren ambos |

---

## 8. Provenance

Derivado del comportamiento shipped de la release 2.3.0 y del historial de versiones públicas. Los diseños wire, nombres de campos, rutas de endpoint, cadenas de associated data, códigos de estado y ubicaciones de código se retienen según el modelo de divulgación del [índice](../documentation-set.md).
