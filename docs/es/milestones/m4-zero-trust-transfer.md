# M4 — Transferencia de confianza cero

| | |
|---|---|
| **Lanzamiento** | 2.3.0 |
| **Status** | Shipped |
| **Depende de** | M2 (clave envuelta por hardware), M3 (destino de fusión transaccional) |
| **Desbloquea** | M5 / M6 (extensión de clave de respaldo), M7 (patrones de sesión) |
| **Tema** | Un contenedor de respaldo sellado y una sesión de transferencia post-cuántica autenticada |

---

## 1. Objetivo

- Un archivo de copia de seguridad robado no revela contraseñas, metadatos ni la clave de bóveda.
- La copia de seguridad de archivos, la compartición unidireccional y la transferencia LAN usan un contenedor sellado.
- Cada solicitud y respuesta de transferencia está autenticada y cifrada; un observador pasivo solo aprende el tamaño y el momento de los mensajes.
- El PIN de bloqueo del dispositivo nunca sale del dispositivo.
- Se rechaza a un par antiguo en lugar de darle un protocolo más débil.

M4 consolida tres rutas más antiguas (copia de seguridad de archivos, compartición unidireccional y transferencia LAN) en un solo diseño. Anteriormente cada una funcionaba con su propia maquinaria y una barra inferior; las tres ahora comparten el mismo contenedor y la misma sesión.

---

## 2. Problema

Antes de la versión 2.3.0, las tres rutas no compartían un diseño y no cumplían el estándar anterior. Cuatro lagunas motivaron la reescritura:

| Brecha | Por qué era inaceptable |
|-----|----------------|
| Los metadatos quedaban fuera del texto cifrado | Cualquiera con un archivo de copia de seguridad podía leer los nombres de categoría y los títulos de entrada |
| La clave del contenedor se basaba en un secreto que no puede transportar la entropía necesaria | Un archivo que sale del dispositivo debe resistir el ataque sin conexión de su titular |
| El plano de control no estaba completamente sellado | Un observador de LAN podía aprender más que el tamaño y el momento de los mensajes |
| Se reutilizaba una credencial de dispositivo como credencial de transferencia | Un flujo de compartición no debe solicitar el PIN de bloqueo del dispositivo |

Las rutas anteriores están retiradas. Sus detalles internos no se publican y los pares antiguos se rechazan en lugar de soportarse.

---

## 3. Diseño

### 3.1 Contenedor de respaldo sellado

Un formato de contenedor sirve para copias de seguridad de archivos y transferencia LAN.

Un contenedor es una cabecera versionada seguida de un texto cifrado autenticado sobre todo el documento. La cabecera contiene solo lo que un lector necesita para abrir el cuerpo (la versión del formato, los parámetros de derivación de clave y la clave de contenido envuelta) y nada sobre la carga útil. El orden de los campos y la codificación son detalles de implementación.

Contenido del documento:

- Cuentas: nombres de categoría, títulos de entrada, descripciones, marcas de tiempo y referencias de autenticador.
- Registros de autenticador: etiqueta, emisor y secreto.
- Listas de registros opcionales añadidas por hitos posteriores.

Cada secreto dentro del documento está además sellado bajo una **clave de contenido** aleatoria por copia de seguridad, de modo que el texto cifrado por registro mantiene su forma existente en lugar de aparecer como texto plano en el documento. La clave de contenido es aleatoria, se usa una vez y se borra después de su uso.

**Jerarquía de claves**

```
frase de contraseña  --KDF con memoria dura-->  clave de envoltura
                                                  │
                                                  ▼
                              desenvolver clave de contenido  ──►  descifrar documento
```

- La clave de envoltura nunca sale de la memoria y nunca se escribe en ninguna parte.
- La frase de contraseña de una copia de seguridad de archivo la elige el usuario y se le aplica una longitud mínima; no hay ruta de recuperación.
- Para la transferencia LAN, el material de la frase de contraseña es el token de emparejamiento más el PIN de sesión, de modo que una carga útil capturada no se puede abrir solo con el PIN.
- La cabecera está completamente autenticada: cambiar cualquier campo de la cabecera invalida el texto cifrado.
- Los parámetros del KDF declarados se verifican en sus límites **antes** de ejecutar el KDF, de modo que un archivo manipulado no puede agotar la memoria al importar.
- El cifrado no puede distinguir una frase de contraseña incorrecta de un archivo dañado, de modo que ambos aparecen como un solo mensaje.
- Los formatos de contenedor anteriores se rechazan en lugar de conservarse como compatibilidad de solo lectura: no cumplían este requisito y mantener un lector mantendría accesible el diseño más débil.

### 3.2 Disciplina de búferes

- Un secreto pasa del texto cifrado almacenado a un búfer borrable, se vuelve a sellar directamente desde ese búfer y se borra inmediatamente.
- Ninguna contraseña en texto plano se convierte en texto inmutable durante la copia de seguridad o la restauración.
- El generador de copias de seguridad toma prestada la clave de contenido; el código que abrió el contenedor la posee y la borra.
- Los únicos valores de texto en el flujo son el texto cifrado y los metadatos, que no necesitan borrarse.

### 3.3 Compartición unidireccional

- El emisor elige categorías y recibe un código de emparejamiento por tiempo limitado más un PIN de sesión recién generado.
- El PIN se muestra en la pantalla del emisor, no se codifica en el código de emparejamiento.
- El receptor prueba el PIN, recupera el contenedor, lo fusiona localmente y nunca devuelve datos.
- La carga útil contiene solo las categorías seleccionadas y solo los registros de autenticador vinculados a las entradas dentro de ellas.
- El emisor aplica la garantía unidireccional: la ruta de escritura se rechaza durante toda la sesión de compartición, de modo que un receptor que ignora la sugerencia de enrutamiento no puede escribir en la bóveda del emisor.
- La entrega es única: la primera recuperación exitosa entrega la carga útil y deja de anunciarla. Servirla repetidamente durante toda la ventana mantendría accesible una carga útil descifrable.
- Los intentos repetidos de PIN incorrectos cierran la ventana; la cuenta regresiva del emisor termina y se requiere un nuevo código.
- El PIN de bloqueo del dispositivo nunca se usa ni se compara.

### 3.4 Sesión de transferencia autenticada

Ambos modos de transferencia usan el mismo establecimiento de sesión.

**Roles:** el anfitrión anuncia un código de emparejamiento; el dispositivo que escanea lo lee.

**Flujo, a nivel de diseño:** el anfitrión ofrece una clave pública post-cuántica efímera. El dispositivo que escanea demuestra el conocimiento del token de emparejamiento y del PIN de sesión en un intercambio de mensajes y luego encapsula un secreto compartido para el anfitrión. El anfitrión valida la solicitud antes de desencapsularla y cada dirección de la sesión deriva su propia clave. Cada cuerpo de solicitud y respuesta posterior queda sellado bajo su clave de dirección.

**Propiedades de seguridad:**

- El token son datos aleatorios de alta entropía. Nunca se transmite y autentica el emparejamiento en lugar de cifrarlo con un valor que pudiera adivinarse sin conexión.
- El PIN es de baja entropía y nunca contribuye a las claves de sesión. Por lo tanto, la sesión mantiene toda la fuerza del intercambio de claves y no hay nada que un atacante sin conexión pueda probar.
- El material de intercambio de claves es efímero y se usa una vez; una repetición se rechaza.
- Una sesión dura poco y se derriba con sus claves.
- Cada rechazo le parece igual al interlocutor, de modo que un atacante no puede distinguir un token incorrecto de un PIN incorrecto y un extraño no puede hacer que el dispositivo receptor muestre un cuadro de diálogo.
- El dispositivo receptor rechaza una sesión a menos que esté configurada su propia credencial de bloqueo.

**Sin degradación:** el código de emparejamiento incluye una versión de protocolo explícita. Un par que no la anuncia se rechaza antes de conectarse y el emisor rechaza el endpoint retirado. Deliberadamente no hay vuelta atrás.

### 3.5 Interfaz de usuario

- Transferencia ofrece dos modos, sincronizar y compartir, detrás de la puerta de pago.
- Ambos muestran el PIN de sesión generado debajo del código de emparejamiento.
- Un código de emparejamiento deja de anunciarse una vez establecida la sesión, cuando el usuario abandona la
  página o cuando se cambia de modo.
- Compartir requiere al menos una categoría seleccionada y muestra una cuenta regresiva mientras se anuncia.
- El resultado informa lo que llevó la transferencia, nunca el tamaño de la bóveda local.
- Una acción de escaneo de sincronización también acepta un código compartido y toma la ruta de solo recepción.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|
| Un contenedor para copia de seguridad de archivos y transferencia | Una implementación en lugar de dos; un formato que auditar |
| KDF con memoria dura sobre una frase de contraseña de usuario para archivos | Un secreto numérico no puede contener la entropía que necesita un archivo resistente sin conexión |
| Token más PIN de sesión para la transferencia | Sin frase de contraseña escrita por el usuario; el token lleva la entropía |
| Clave de contenido aleatoria por copia de seguridad | Mantiene el formato de texto cifrado por registro y se desenvuelve una vez |
| ML-KEM-768 | Post-cuántico y disponible en las bibliotecas de las plataformas objetivo |
| PIN probado durante el emparejamiento, nunca usado como material de clave | Un PIN de baja entropía no debe debilitar la sesión |
| PIN por sesión mostrado en el dispositivo emisor | Reemplaza el PIN de bloqueo del dispositivo reutilizable; la autorización se convierte en «puede ver la pantalla de envío» |
| Emparejamiento de una sola vez y entrega de una sola vez | Limita la ventana de exposición de un código fotografiado |
| Ruta de escritura rechazada durante toda la sesión de compartición | Aplica la unidireccionalidad en el emisor, no en el receptor |
| Sin ruta de degradación | Un respaldo más débil permitiría a un atacante forzar el intercambio retirado |
| Formatos de contenedor retirados rechazados | No cumplían el requisito de confidencialidad; un lector mantendría viva esa ruta |

Rechazado: derivar la clave del contenedor de las claves de sesión de transferencia. Eliminaría el coste del KDF pero necesita su propio diseño de contenedor.

---

## 5. Componentes

| Responsabilidad | Rol |
|----------------|------|
| Servicio de contenedores | Sellar, abrir, validar parámetros declarados, autenticar la cabecera |
| Generador de carga útil | Volver a sellar los secretos de registro de la clave del almacén a la clave de contenido y viceversa |
| Diálogos de frase de contraseña | Entrada de copia de seguridad y restauración, con confirmación de exportación |
| Servicio de transferencia | Anuncio, duración de la sesión, aplicación de la unidireccionalidad |
| Capa de sesión | Intercambio de claves efímero, prueba de emparejamiento, sellado por dirección |
| Servicio de fusión | Abrir el contenedor, recifrarlo en la bóveda local, informar un resumen |
| Interfaz de usuario de transferencia | Segmentos de sincronizar y compartir, escaneo, progreso y estados de resultado |

---

## 6. Security properties

**Contenedor**

- [x] Un contenedor sellado en un dispositivo se abre en otro con la misma frase de contraseña y solo con la frase de contraseña correcta.
- [x] La cabecera no contiene metadatos de carga útil: los nombres y títulos de categoría no aparecen en ningún lugar fuera del texto cifrado.
- [x] Los secretos de registro dentro del documento siguen siendo texto cifrado, no texto plano.
- [x] Cualquier modificación del texto cifrado o de la cabecera se detecta y rechaza.
- [x] Los parámetros de coste declarados se verifican antes de que comience cualquier trabajo costoso, de modo que un archivo elaborado no puede agotar la memoria.
- [x] Los formatos retirados y las entradas malformadas se rechazan en lugar de leerse a medias.

**Restaurar y transferir**

- [x] Una carga útil de transferencia se abre solo con el token de emparejamiento y el PIN de sesión.
- [x] Un token incorrecto y un PIN incorrecto producen el mismo error observable.
- [x] Los nombres de categoría, títulos y secretos no aparecen en ningún cuerpo de solicitud o respuesta.
- [x] Los secretos restaurados se recifran con la clave del dispositivo de destino.
- [x] Un par que no anuncia la versión actual del protocolo se rechaza antes de conectarse.
- [x] Se rechaza el endpoint retirado.

**Compartir**

- [x] El PIN de sesión se genera por compartición y no se acepta el PIN de bloqueo del dispositivo.
- [x] Los PIN incorrectos repetidos cierran la ventana.
- [x] Un receptor no puede escribir en la bóveda del emisor, incluso si ignora la señal unidireccional.
- [x] La carga útil contiene exactamente las categorías seleccionadas y los registros de autenticador vinculados a ellas.
- [x] La entrega es única; la carga útil no se vuelve a ofrecer tras una recuperación exitosa.

---

## 7. Riesgos y lagunas residuales

| Riesgo | Estado |
|------|--------|
| Un host en la misma red puede ocupar una ventana de emparejamiento con solicitudes falsas | Molestia de disponibilidad aceptada; sin impacto en la confidencialidad |
| La entropía de la frase de contraseña es el límite real de las copias de seguridad de archivos | Solo se aplica una longitud mínima; no hay medidor de fuerza |
| No hay recuperación para una contraseña de respaldo perdida | A propósito; indicado en el diálogo |
| El texto plano existe brevemente en memoria durante la copia de seguridad | Inevitable con cifrado por registro; un registro a la vez, búfer borrado |
| Un contenedor significa un radio de explosión | Aceptado; las propiedades de manipulación e ida y vuelta anteriores son la salvaguarda |
| Coste del KDF con memoria dura en teléfonos antiguos | Los parámetros viajan con el contenedor y se dimensionaron para hardware antiguo de gama media |
| Compartir y sincronizar comparten un diseño de sesión | Aceptado; un defecto afecta a ambos, por lo que las propiedades anteriores cubren ambos |

---

## 8. Provenance

Derivado del comportamiento shipped de la versión 2.3.0 y del historial de versiones públicas. Las disposiciones de cable, nombres de campos, rutas de endpoint, cadenas de datos asociados, códigos de estado y ubicaciones de código se retienen según el modelo de divulgación del [índice](../documentation-set.md).
