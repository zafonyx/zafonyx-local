# Monitor de datos local

Un manual práctico para observar qué envía Zafonyx Local por la red, desde fuera de la app,
con una herramienta de captura de paquetes que usted mismo ejecuta. Es una receta de
verificación, no una descripción de las partes internas del producto.

| | |
|---|---|
| **Document status** | Public |
| **Se aplica a** | 2.0 a 2.4.1 (shipped); elementos planned marcados |
| **Plataforma** | macOS y Windows |
| **Léase con** | [protección de datos](data-protection.md) para las rutas de salida afirmadas, [assurance](assurance.md) para lo que está y no está verificado |

---

## 1. Lo que muestra este manual, y lo que no

La afirmación del producto es acotada y comprobable: no hay ningún servidor que almacene datos de la
bóveda, no hay analítica de producto y no hay sincronización en la nube. La sincronización en red local y la compartición unidireccional son solo
dispositivo a dispositivo. Los informes de fallos son opcionales y
se pueden desactivar en Ajustes.

Este manual le permite observar el tráfico de red atribuido al proceso de la app y comparar lo que
ve con esa afirmación, en macOS o en Windows.

Lo que **sí** muestra:

- Qué direcciones remotas contacta el proceso de la app mientras realiza una acción.
- El nombre de servidor (SNI) de una conexión HTTPS, cuando está presente.
- Contadores de bytes por conexión, de modo que puede distinguir un handshake de una transferencia.

Lo que **no** muestra:

- El contenido de las cargas útiles. TLS no se intercepta, así que esto es solo metadatos.
- Qué entrada de la bóveda, si la hay, está involucrada en una conexión.
- Si una conexión que usted no activó habría ocurrido con otro calendario.

---

## 2. Requisitos previos

| Requisito | macOS | Windows |
|-------------|-------|---------|
| Sistema operativo | Cualquier macOS actual | Cualquier Windows actual |
| `rustnet` | Un monitor de red de terminal de código abierto y de terceros. Instálelo desde su propio proyecto: [guía de instalación](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md), [中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | La misma herramienta y opciones de instalador; requiere Npcap para la captura (véase abajo) |
| Controlador de captura de paquetes | ninguno: se usa la interfaz de captura integrada | **Npcap**, instalado por separado desde su propio proyecto. Las versiones actuales admiten la configuración predeterminada de Npcap |
| `jq` | Homebrew | Scoop, Chocolatey o winget |
| Terminal elevada | `sudo` | Puede requerirse una terminal elevada, según las opciones elegidas al instalar Npcap |
| Zafonyx Local | En ejecución, al menos desbloqueado, para que el proceso exista | Igual |

`rustnet` no forma parte de Zafonyx Local, no se distribuye con él y no está respaldado por él. Su
salida es tan precisa como su propia atribución de procesos.

---

## 3. Encuentre la interfaz que transporta su tráfico

El nombre del dispositivo no siempre es el esperado, así que compruébelo en lugar de suponerlo.

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

Busque el bloque `Hardware Port: Wi-Fi` y lea el valor `Device:` contiguo — por ejemplo
`en1` en lugar de `en0`.

Contrástelo con la ruta predeterminada:

```bash
route -n get default
```

```text
 route to: default
destination: default
       mask: default
    gateway: 192.168.1.1
  interface: en1
      flags: <UP,GATEWAY,DONE,STATIC,PRCLONING,GLOBAL>
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0
```

El valor `interface:` de esa salida es el que debe pasar a la herramienta de captura.

### 3.2 Windows

Enumere los adaptadores y su estado:

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

La columna `Name` es el nombre descriptivo del adaptador, por ejemplo `Wi-Fi`. La herramienta de captura
acepta ese nombre descriptivo o el nombre de dispositivo con el que el controlador de captura registra el
adaptador, y resuelve el nombre descriptivo por usted.

Para ver las interfaces que la propia herramienta considera capturables y cómo las llama:

```powershell
rustnet --list-interfaces
```

Pase el nombre elegido a `-i`, entre comillas si contiene un espacio.

---

## 4. Capture solo las conexiones de la app

La expresión `--filter` conserva solo las conexiones atribuidas al proceso de la app; las opciones
restantes hacen que la salida sea legible por máquina y predecible.

Las opciones son las mismas en ambas plataformas. Solo difieren la sintaxis de continuación de shell y el
aviso de elevación.

### 4.1 macOS

Reemplace `en1` por su interfaz:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

Reemplace `Wi-Fi` por el nombre de su adaptador, e inicie la terminal como administrador si Npcap se instaló
para restringir la captura a administradores:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

El carácter de continuación de línea de PowerShell es una comilla invertida al final de la línea, no una barra invertida:

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 Qué hacen las opciones

- `--headless` — sin interfaz interactiva, adecuado para canalizar la salida.
- `--filter 'process:zafonyx'` — restringe al proceso de la app. La coincidencia es una subcadena
  insensible a mayúsculas sobre el nombre del proceso, así que coincide con el nombre del ejecutable de
  Windows y con el nombre del proceso de macOS.
- `--output jsonl-delta` — un objeto JSON por evento, que emite cambios en lugar de instantáneas completas.
- `--refresh-interval 5000` — una cadencia de informes de cinco segundos.
- `--no-resolve-dns` — las direcciones permanecen numéricas, de modo que el propio monitor no genera
  tráfico DNS adicional.

---

## 5. Reduzca el flujo a registros relevantes

El programa `jq` de abajo es idéntico en ambas plataformas; solo cambia el comando de captura que lo
precede. En macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

En Windows, lo mismo en una línea en PowerShell:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Se imprime un registro solo cuando se cumplen las tres condiciones:

1. `type` es `delta` o `snapshot`.
2. `connection_count` es mayor que cero.
3. El array `connections` no está vacío — una segunda guarda, para que un recuento y un array que no
   coinciden nunca produzcan una fila vacía.

Campos de cada registro emitido:

| Campo | Significado |
|-------|---------|
| `type` | `snapshot` o `delta` |
| `ts` | Marca de tiempo del evento |
| `connection_count` | Conexiones contadas en este evento |
| `pid`, `process` | Proceso al que se atribuye la conexión |
| `remote` | Dirección remota y puerto |
| `sni` | Nombre de servidor para HTTPS, cuando está presente |
| `proto` | Protocolo de transporte |
| `bytes_sent`, `bytes_recv` | Contadores de bytes de esta conexión |

---

## 6. Guarde un registro de la sesión

Añada los registros reducidos a un archivo temporal para poder revisar la sesión después.

macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' \
>> /tmp/zafonyx_only.jsonl
```

Windows:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' | Add-Content -Encoding utf8 "$env:TEMP\zafonyx_only.jsonl"
```

El archivo temporal no está cifrado y no contiene contenido de la bóveda, pero sí registra las direcciones
que contactó su dispositivo. Bórrelo cuando termine la revisión.

---

## 7. Reducir a conexiones HTTPS con un nombre de servidor

Si solo le interesan las conexiones que nombran un servidor, añada un término al `select`:

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

Espere que esto oculte las conexiones que no llevan nombre de servidor, incluidos DNS sin cifrar y algunas
conexiones fijadas o con IP literal. Un resultado vacío con este filtro no es prueba de que no hubo
tráfico: compruebe el archivo sin filtrar antes de sacar esa conclusión.

---

## 8. Los nombres de servidor esperados (lista de permitidos)

Un registro cuyo `sni` es uno de los nombres de abajo es tráfico esperado. Un registro con cualquier otro
nombre de servidor, atribuido al proceso de la app, no es esperado y conviene reportarlo a través del
canal de [SECURITY.md](SECURITY.md).

La lista depende de la versión que instalaste. La versión de tienda (cuenta) se conecta solo al servidor de
sentry.io, y solo mientras los informes de fallos están activados en Ajustes. La versión de máquina única se
conecta a los cuatro de abajo.

### 8.1 Versión de tienda (cuenta)

| Nombre de servidor (`sni`) | Propósito | Qué recibe |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Informes de fallos: activados de forma predeterminada, solo mientras los dejas activados | Detalles técnicos del fallo; nunca tu bóveda |

Ese es el único nombre de servidor que contacta la versión de tienda (cuenta).

### 8.2 Versión de máquina única

| Nombre de servidor (`sni`) | Propósito | Qué recibe |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Informes de fallos: activados de forma predeterminada, solo mientras los dejas activados | Detalles técnicos del fallo; nunca tu bóveda |
| `app.passwordsafevault.com` | Comprobación de actualizaciones: pregunta si hay una versión más nueva | Sin datos de la bóveda |
| `api.circlecoin.me` | Pedidos y pagos: los datos de tu compra | Sin datos de la bóveda |
| `app.circlecoin.me` | Comprobación de licencia: confirma que este dispositivo ha pagado | Sin datos de la bóveda |

La versión de tienda solo se conecta al servidor de sentry.io; la de máquina única, a los cuatro. Ninguno
recibe tu bóveda, los títulos de tus entradas ni tu clave de bóveda. Si aparece algo más con el nombre de la
app, dínoslo a través del canal de [SECURITY.md](SECURITY.md).

El servidor de informes de fallos se publica solo por su nombre. No se publica nada sobre la configuración de
la app para ese servicio — el modelo de divulgación de [documentation-set.md](documentation-set.md) retiene el
detalle de configuración y los valores por dispositivo. Una captura te muestra el servidor de todos modos.

### 8.3 Transferencia en red local (no es un servidor público)

La sincronización en red local y la compartición unidireccional son entre pares, entre dos dispositivos de la misma red local
(Ethernet o Wi-Fi). No contactan ningún servidor público, así que no aparece ningún nombre de servidor en
una captura de este tráfico: el par es una dirección de la subred local, no un `sni` público.

El dispositivo receptor escucha solo mientras hay una ventana de emparejamiento de sincronización o compartición
abierta, y solo en la interfaz de red local. No es un servidor abierto: no es alcanzable desde internet y
deja de escuchar cuando termina la ventana.

La transferencia usa un handshake de sesión post-cuántico y cifrado autenticado de cada cuerpo de
mensaje (véase [criptografía](cryptography.md)). No viajan en claro contenido de la bóveda, metadatos de
entradas ni la clave de bóveda, y no se envía nada a internet. Una versión de protocolo heredada
retirada se rechaza en lugar de aceptarse.

### 8.4 Resuma lo que la app contactó realmente

Recopile los nombres de servidor distintos vistos en una sesión:

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

En Windows, sobre el archivo temporal escrito por el comando de PowerShell de §6:

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

Compare el resultado con las tablas de arriba. Las entradas con una línea vacía son conexiones que no llevan
nombre de servidor — DNS sin cifrar, o una conexión hecha a una dirección en lugar de a un nombre — y no son
prueba sobre la app en ningún sentido.

---

## 9. Una sesión que puede comparar con la afirmación

1. Inicie la captura en una terminal, escribiendo en el archivo temporal.
2. Bloquee la app y déjela bloqueada un minuto. No debería enviarse nada mientras reposa.
3. Desbloquee, revele una entrada y deje que rote un código de un solo uso. Cada una de estas acciones
   no debería contactar nada; no hay ningún servidor que contactar.
4. Active una acción deliberadamente usuaria de la red — una comprobación de actualizaciones, una
   comprobación de titularidad o un informe de fallos habilitado — y confirme que el nombre de servidor es
   uno de los nombres esperados de §8, y que este es el único tipo de evento que produce un registro.
5. Detenga la captura y lea el archivo temporal.

---

## 10. Leer el resultado con honestidad

- **Nada capturado no es prueba de nada enviado.** Una sesión corta muestrea una ventana; un
  calendario que usted no activó queda fuera de ella.
- **Una conexión a una tienda de plataforma es esperada donde la plataforma la exige.** La titularidad
  se comprueba contra la tienda que la emitió, como se describe en
  [protección de datos](data-protection.md). La versión de máquina única comprueba además la
  titularidad y las actualizaciones contra sus propios endpoints, listados en §8.2.
- **Los informes de fallos los controla el usuario.** Si los habilitó, un fallo puede producir una conexión
  que una sesión limpia no produciría.
- **El monitor no es la app.** La atribución depende de que la herramienta de captura lea correctamente la
  tabla de procesos; una dirección etiquetada con el proceso de la app es una afirmación de esa herramienta.
- **La atribución de procesos difiere por plataforma.** En macOS la herramienta usa la interfaz de captura que
  lleva metadatos de procesos. En Windows prefiere Event Tracing for Windows y recurre a las tablas de
  conexiones del sistema cuando el trazado no está disponible — en ese recurso, un proceso de muy corta
  duración puede perderse entre instantáneas de la tabla, y pueden aparecer filas sin propietario de socket
  sin nombre de proceso. Un registro sin nombre de proceso no es prueba sobre la app en ningún sentido.
- **Esto no sustituye al modelo de amenazas.** Véase el [modelo de amenazas](threat-model.md) para aquello
  contra lo que el producto defiende y contra lo que no.
