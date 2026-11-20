# M5 — Billetera: tarjetas bancarias

| | |
|---|---|
| **Lanzamiento** | 2.4.0 |
| **Status** | Planned — diseño completo, implementación no iniciada |
| **Depende de** | M3 (almacenamiento por registro), M4 (patrón de clave de respaldo) |
| **Desbloquea** | M6 (registros criptográficos en la misma página) |
| **Tema** | Divida la bóveda por tipo de registro en lugar de agregar "tipos" a las cuentas |

---

## 1. Objetivo

Proporcione a las tarjetas bancarias su propia sección, tipo de registro, almacén y clave de respaldo, mientras mantiene el almacén de cuentas solo para la cuenta. Reemplace el generador de contraseñas y los destinos de seguridad separados con una página **Seguridades**.

Una tarjeta no es una cuenta. Tiene número, titular, caducidad, código de seguridad y PIN; colocarlos en una fila de cuenta hace que la carga, la búsqueda, la puntuación de seguridad y la combinación de la cuenta traten las que no son contraseñas como contraseñas.

---

## 2. Problema

La bóveda es un mapa de categorías de entradas de inicio de sesión. Agregar tarjetas forzaría un campo "tipo" y columnas de tarjetas en cada entrada de cuenta. Se consideraron tres enfoques:

| Enfoque | Veredicto |
|----------|---------|
| **A — tipos dentro de la tienda de cuentas** | Rechazar. La carga de cuentas, la búsqueda, la puntuación de seguridad, el recuento de perfiles y la fusión se vuelven conscientes; los números de las tarjetas se encuentran junto a las contraseñas |
| **B: una lista de billetera compartida con un campo de tipo** | Rechazar. Dos esquemas comparten una lista; un descifrado de tarjeta incorrecto y un descifrado de criptografía incorrecto fallan como una sola importación; cada versión debe tolerar filas que no puede editar |
| **C: una tienda por tipo de registro** | Elegir. Las cuentas, los elementos de autenticación, las tarjetas y los registros criptográficos mantienen cada uno un esquema y una clave de respaldo |

C sigue el patrón que el almacén de autenticación ya estableció, por lo que es la extensión de menor riesgo.

---

## 3. Diseño

### 3.1 Navegación y arquitectura de la información

Destinos en orden:

1. **Cuenta**: la página de la bóveda actual, solo cuentas. La etiqueta cambia de Bóveda a Cuenta. Las categorías, la edición en línea, el enlace del autenticador y la búsqueda se comportan como hoy.
2. **Monedero** — nueva página. 2.4.0 muestra tarjetas bancarias.
3. **Seguridades**: generador de contraseñas y estado de seguridad de la cuenta en una sola página. Generador y Seguridad se eliminan como destinos.
4. **Authenticator**: el escritorio mantiene el elemento de la barra lateral; El móvil lo abre desde Valores.
5. **Transferir**, **Configuración**: sin cambios.
6. **Perfil**: información de cuenta y uso.

Navegación inferior del móvil: Cuenta, Monedero, Valores, Transferencia, Configuración.

- El autenticador sigue siendo su propia tienda y no se fusiona con los Valores.

### 3.2 Tienda de cuentas sin cambios

El almacén de cuentas sigue siendo un mapa de categorías de entradas de inicio de sesión: un título, la contraseña como texto cifrado, un
descripción opcional, hora de la última actualización y referencia de autenticador opcional.

Ningún campo amable. No hay número de tarjeta, código de seguridad, PIN, clave privada ni palabras de recuperación en una cuenta. Los inicios de sesión en servicios de pago permanecen como cuentas.

El estado de seguridad y el recuento de contraseñas del perfil siguen leyendo solo el almacén de cuentas. Una tarjeta no debe cambiar la puntuación ni el total de la contraseña.

Un identificador de cuenta estable sigue fuera del alcance de esta versión.

### 3.3 Registros de tarjetas bancarias

Las tarjetas viven en su propia lista plana, sin categorías.

Un registro de tarjeta contiene su propio identificador, una etiqueta de visualización, un nombre de titular opcional, la marca, el
número de tarjeta, los últimos cuatro dígitos para mostrar, un vencimiento opcional, un código de seguridad opcional, un
PIN de tarjeta opcional, notas opcionales y hora de última actualización.

El **número de tarjeta, el código de seguridad y el PIN de la tarjeta son texto cifrado**. El identificador, etiqueta, titular.
El nombre, la marca, los últimos cuatro dígitos, la caducidad, las notas y las marcas de tiempo son metadatos confidenciales. el almacenado
El valor de los últimos cuatro se deriva al guardar y nunca contiene el número entero.

Validación:

- Número de tarjeta: sólo dígitos, delimitados por longitud. Un fallo en la suma de comprobación es una advertencia, no un bloqueo.
- Código de seguridad y PIN de la tarjeta, cuando estén presentes: cadenas de dígitos cortos, acotados en longitud.
- El valor de los últimos cuatro almacenados se vuelve a calcular cada vez que se guarda o se vuelve a cifrar el número. No se confía en un valor restaurado que no esté de acuerdo con el número descifrado.

La fila de la lista muestra la etiqueta, la marca, el número enmascarado y la caducidad. El número completo, el código de seguridad y el PIN permanecen ocultos hasta que se revelan. La copia pasa por el servicio del portapapeles: el número como acción principal, el código de seguridad solo cuando existe.

No hay enlace de autenticación en una tarjeta. Sin escaneo de tarjetas, búsqueda de emisores ni tokenización de red. Etiqueta sugerida cuando está vacía: marca más las últimas cuatro.

### 3.4 Cifrado

Reutilice la clave de la bóveda y el mismo servicio de cifrado autenticado como contraseñas y secretos del autenticador:

- Tarjeta: número, código de seguridad, PIN.- Cuenta: solo contraseña, sin cambios.

Reglas:

- La clave del almacén permanece en la capa de clave de hardware o del sistema operativo.
- Descifrar sólo para revelar, editar, copiar o volver a cifrar al restaurar.
- Borrar bytes descifrados después de su uso.
- Nunca registre un número de tarjeta, código de seguridad o PIN.
- Al restaurar, descifre cada secreto presente con la clave del contenedor y vuelva a cifrarlo con la clave local. Un secreto fallido falla en esa lista; nunca escriba una lista de tarjetas parcial.
- Al cargar, no reemplace un secreto fallido con un valor vacío; déjalo y muéstralo como ilegible.
- Los secretos opcionales vacíos se omiten y no se almacenan como texto cifrado vacío.

### 3.5 Copia de seguridad y transferencia

- La carga útil de respaldo mantiene el documento de la cuenta y la lista de autenticadores, y puede agregar una lista de tarjetas.
- Se omite una lista de tarjetas vacía.
- Restaurar orden: cuentas, luego elementos autenticadores, luego tarjetas.
- Fusionar coincidencias solo en el identificador: el mismo identificador mantiene la hora actualizada más reciente; se adjunta un identificador desconocido; las tarjetas nunca coinciden por etiqueta; Los campos desconocidos de una tarjeta se conservan.
- Una versión anterior que importa un archivo más nuevo combina cuentas y elementos de autenticación e ignora la lista de tarjetas. Las tarjetas se sincronizan solo entre versiones que las conocen, por lo que se recomienda a los usuarios actualizar cada dispositivo emparejado antes de depender de los elementos de Wallet.
- Una lista de registros desconocidos nunca se incorpora a los datos de la cuenta.

### 3.6 Página de billetera

Siga la página del autenticador, no la fila de la cuenta en línea:

- Título del encabezado Monedero.
- Agregar abre un editor de tarjetas en blanco.
- Lista, detalle y editor de un registro.
- Etiqueta de filtros de búsqueda, nombre del titular, marca, últimos cuatro y vencimiento; **no** descifra el número.
- Eliminar elimina solo la tarjeta; no toca cuentas ni registros de autenticador.

### 3.7 Página de valores

Un destino, dos bloques en un desplazamiento (o dos segmentos si un teléfono es demasiado corto):

1. **Generador** — el generador de contraseñas actual; mantenga el enlace del autenticador móvil.
2. **Seguridad**: el informe de salud actual (puntuación, débil, reutilizado, antiguo); todavía lee únicamente el almacén de cuentas; Profundizar en un problema abre esa entrada de cuenta.

Generador y Seguridad ya no existen como destinos; ambos aparecen sólo dentro de Valores. el
El autenticador mantiene su propia ruta, por lo que ninguna página muestra una de las dos sin la otra.

La búsqueda rápida de cuentas sigue siendo solo para cuentas. Las tarjetas se copian de Wallet.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|
| Tienda de tarjetas separada | Un esquema, un dominio de error, combinación independiente y clave de respaldo |
| La tienda de cuentas sigue siendo solo para cuentas | La puntuación, la búsqueda y la combinación de seguridad mantienen su significado actual |
| Exhibición enmascarada, revelación a pedido | Una lista de cartas en la pantalla es el principal riesgo de navegar por los hombros |
| Sólo los últimos cuatro dígitos de la lista | Suficiente para reconocer una tarjeta sin exponer el número |
| El error en la suma de comprobación es una advertencia | Un número válido pero inusual no debe poder guardarse |
| Conservar campos desconocidos en un registro | El campo de un cliente más nuevo no debe ser eliminado por un guardado anterior |

Rechazado: un campo tipo en cuentas, una lista de billetera compartida, almacenamiento de un número de tarjeta en texto sin formato y escaneo de tarjetas o tokenización de red en esta versión.

---

## 5. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Registros de tarjetas | Campos, validación, derivación de los últimos cuatro, preservación de campos desconocidos |
| Tienda de tarjetas | Cargar, guardar, exportar, volver a cifrar al restaurar, fusionar por identificador |
| Integración de respaldo | Lista de tarjetas opcionales en la carga útil, restaurar pedido |
| Navegación de aplicaciones | Cuenta / Monedero / Destinos de valores y mapeo de índices |
| Interfaz de usuario de billetera | Listar, detallar, editar, revelar y copiar |
| Interfaz de usuario de valores | Aloja el generador y el informe de seguridad |
| Localización | Nuevas cadenas en todos los idiomas admitidos |

---

## 6. Security properties

- [ ] El destino de la cuenta tiene la etiqueta Cuenta y solo edita registros de cuenta.
- [ ] Generador y Seguridad son un destino de Valores; el autenticador todavía es accesible.
- [ ] Las tarjetas viven en su propio conjunto de registros, no en la tienda de cuentas.
- [ ] El número, el código de seguridad y el PIN son texto cifrado; Las listas muestran sólo los últimos cuatro dígitos.
- [] La copia de seguridad y la transferencia llevan la lista de tarjetas y vuelven a cifrar los secretos de las tarjetas.
- [] El comportamiento de fusión de cuentas no cambia; la puntuación de seguridad y el recuento de contraseñas ignoran las tarjetas.
- [] Una versión anterior a Wallet aún puede importar cuentas y elementos de autenticación desde un archivo que también contiene tarjetas.
- [] La eliminación de una tarjeta no afecta las cuentas ni los registros del autenticador.
- [] La búsqueda nunca descifra un número de tarjeta.- [] Una versión anterior ignora la lista de tarjetas sin reescribirla.

---

## 7. Riesgos y partidas abiertas

| Riesgo | Mitigación |
|------|------------|
| Los metadatos de la tarjeta (etiqueta, titular, últimos cuatro, vencimiento) son texto sin formato en reposo | Aceptado, mismo modelo que los títulos de entrada; los secretos están cifrados |
| Un error de restauración podría eliminar campos futuros desconocidos | Preservar campos desconocidos; nunca reconstruir la lista a partir de un modelo parcial |
| Los clientes mayores ignoran silenciosamente la lista de tarjetas | Nota de la versión: actualice todos los dispositivos emparejados antes de confiar en Wallet |
| Reutilización del índice de navegación después de eliminar Generador/Seguridad | Mapear o restablecer el índice almacenado |
| Aún no hay un identificador de cuenta estable | Las tarjetas utilizan su propio identificador y no dependen de la identidad de la cuenta |

---

## 8. Provenance

Resume el alcance de 2.4.0 según lo previsto. Las claves de almacenamiento, las ubicaciones de origen y los identificadores internos se retienen según el modelo de divulgación en el [índice](../documentation-set.md).
